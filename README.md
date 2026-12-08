# Middocs — realtime collaborative documents

**Live demo:** [middocs.vercel.app](https://middocs.vercel.app)

A mini Google Docs: several people edit the same document at the same time and see
each other's cursors and "typing…" status. The backend scales horizontally across
multiple instances.

## ✨ Features

### Flagship features

- 🔐 **Zero-knowledge encryption** — a document can be created so that the server
  never sees its content: the encryption key (AES-256-GCM) lives only in the
  `#key=…` part of the URL — the one part of a link that the browser never sends
  to any server. The server becomes a "blind" relay plus a log of opaque bytes: it
  relays and stores encrypted Yjs updates, but can neither read them nor merge them
  into a single state — all CRDT merge logic runs in the browser. Collaborative
  editing, history and even document branching keep working as usual, just with a
  blind server. Architecture details are in the comments of `crypto.ts` and
  `roomManager.ts`.
- 🌿 **Git-style branches for a live document** — "Fork" creates an independent
  copy of the document (edit it separately, even offline), and "Merge" shows an
  honest three-pane preview (branch / current document / result) and merges the
  branch into the document in one click. Technically this is not a separate merge
  algorithm: it relies on Yjs updates being commutative and idempotent by design —
  a merge is just `Y.applyUpdate` on the client's already-open document, and Yjs
  computes exactly the missing difference. Works the same for plain and encrypted
  documents.
- 🎬 **Writing timelapse with export to a self-contained HTML file** — not
  checkpoints every couple of minutes, but a step-by-step replay of *every* Yjs
  update: a slider, a player (▶ / speed ×0.5–×8), and an "Export" button that
  downloads a single HTML file with the frames embedded and its own JS player — it
  opens anywhere, with no server and without this app.
- 🔥 **Live authorship heatmap** — while someone types, their fresh text is
  highlighted in their color for a few seconds for every participant — you see not
  only *what* changed but *who* is typing *where* right now. It is a separate,
  explicit ephemeral event, not tied to undocumented internals of the Yjs/Quill
  cursors.
- 📝 **"What changed while you were away"** — when you open a document more than a
  minute after your last visit and the content really changed (checked properly
  via `Y.encodeStateVector`, not a hack), a banner at the top shows a line-by-line
  diff (+added / −removed) since your last visit.

### Other features

- **Realtime co-editing** — every participant's cursor, selection and "typing…"
  status, with conflict-free merging via the Yjs CRDT.
- **Version history with a time slider** — automatic document checkpoints; pick a
  point on the timeline, view the document at that moment in a read-only preview
  and restore it in one click — without losing edits other people made since
  (a restore is a normal CRDT transaction, not a document swap).
- **Comments anchored to text** — select a fragment and leave a comment; the anchor
  uses Yjs relative positions, so the comment does not drift or detach from its
  text even when others edit before or after the selection.
- **Live emoji reactions** — send a reaction and it flies across the screen for
  every participant in real time (ephemeral, not part of the document).
- **Offline mode** — edits are written locally to IndexedDB and sync on their own
  once the connection returns; nothing is lost when the page reloads without a
  network.
- **Personal undo/redo** — Ctrl+Z undoes only your own edits and leaves what
  others are typing in parallel untouched (`Y.UndoManager`, not the editor's
  default undo).
- **Command palette (Ctrl+K)** — quick access to any document, version history,
  timelapse, branches, undo/redo, comments, reactions and more.
- **Slash commands** (`/`) right in the editor — headings, lists, checklists,
  quotes, divider — Notion-style.
- **Emoji document icons** — each document gets its own icon on the dashboard,
  changeable in one click.

## Stack

| Layer | Technology | Why |
|---|---|---|
| Client | React + TypeScript + Vite | UI |
| Co-editing | [Yjs](https://docs.yjs.dev/) (CRDT) + Quill + `y-quill` + `quill-cursors` | conflict-free merging of edits, cursors, selections |
| Transport | Socket.io | WebSocket with auto-reconnect and a room per document |
| Cross-server consistency | Redis (`@socket.io/redis-adapter` + a custom pub/sub channel) | keeps Socket.io and Yjs state consistent across backend instances |
| Persistence | PostgreSQL | users, documents, full Yjs document state (bytea) |
| Auth | JWT (bcrypt for passwords) | REST + Socket.io handshake |
| Zero-knowledge encryption | Web Crypto API (AES-256-GCM), key in the URL fragment | the server stores and relays only ciphertext and cannot read it |
| Infrastructure | Docker Compose, Nginx (load balancer + static files) | two backend instances behind a load balancer, demonstrating horizontal scaling |

## Architecture in a nutshell

```
                        ┌────────────┐
 browser ──HTTP/WS──▶   │   nginx    │  (ip_hash LB, :8081)
                        └─────┬──────┘
                    ┌─────────┴─────────┐
              ┌─────▼─────┐       ┌─────▼─────┐
              │ backend-1 │       │ backend-2 │   each keeps its own
              │ (Node.js) │       │ (Node.js) │   in-memory Y.Doc per document
              └─────┬─────┘       └─────┬─────┘
                    │                   │
        ┌───────────┼───────────────────┼───────────┐
        │           ▼                   ▼           │
        │   ┌───────────────┐   Redis pub/sub       │
        │   │ Socket.io      │◀──(two buses)──▶     │
        │   │ redis-adapter  │  1) io.to(room) via  │
        │   └───────────────┘     redis-adapter —    │
        │                         delivers messages  │
        │                         to clients of ANY  │
        │                         instance           │
        │   ┌───────────────┐  2) custom "yjs-bus"  │
        │   │  Yjs bus       │    channel — replicates│
        │   └───────────────┘    CRDT updates and    │
        │                         awareness between  │
        │                         each instance's    │
        │                         in-memory Y.Doc    │
        └───────────────────────────────────────────────┘
                    │
                    ▼
              ┌───────────┐
              │ PostgreSQL │  users, documents, document_state (bytea),
              └───────────┘  document_access
```

The two uses of Redis are not duplication — they are two independent layers:

1. **`@socket.io/redis-adapter`** — makes `io.to(room).emit(...)` deliver a message
   to sockets connected to *any* instance, not only the one that called `emit`.
   This is the transport layer.
2. **A custom `yjs-bus` channel** (`backend/src/realtime/bus.ts`) — keeps the
   *server-side* state consistent: every instance holds a `Y.Doc` in memory for each
   open document, and without this channel `backend-2` would never learn about
   edits made by a client connected to `backend-1` (the Socket.io adapter delivers
   messages straight to browsers, bypassing `backend-2`'s server code). Details and
   code are in the comments of `bus.ts` and `roomManager.ts`.

## Zero-knowledge documents: how it works end to end

1. When an encrypted document is created, the browser generates an AES-256-GCM key
   itself (`crypto.subtle.generateKey`), encrypts the empty Yjs state with it and
   sends **only the ciphertext** to the server (`POST /api/documents` with
   `encrypted: true` and `initialState`). The server cannot even generate this
   baseline on its own — it has no key.
2. The key is encoded as URL-safe base64 and placed in the `#key=…` fragment of the
   document link. The fragment is the only part of a URL that browsers never send
   to the server (neither in headers nor in the Referer), so the link itself is the
   "ticket" that grants access — just like Firefox Send or Standard Notes'
   zero-knowledge sharing. For convenience the key is also cached in this
   browser's `localStorage` (`keyStore.ts`), so you don't have to carry the
   fragment around on every click from the dashboard.
3. On the server, the room of such a document (`roomManager.ts`) never builds a
   decoded `Y.Doc` from its content — it only relays the opaque bytes of each update
   from any client to the other connected clients and stores them in
   `document_pending_updates`. Every 45 seconds or after 25 edits, a client
   recomputes its fully merged state, encrypts it and sends it as a "checkpoint" —
   the server accepts it as the new baseline and clears the pending-update queue
   (compaction happens on the client, because the server physically cannot do it).
4. A joining client receives the baseline checkpoint plus all pending updates from
   the server, decrypts them and applies them one by one (`Y.applyUpdate`) — and
   ends up with exactly the state the server would have had if it could read it.
5. **A deliberate encryption boundary**: presence metadata (name, cursor color,
   "typing…") goes through regular, unencrypted Yjs awareness — the server must see
   it to broadcast live cursors and avatars. This is the same trade-off any
   end-to-end encrypted messenger makes for typing and read indicators.

## Document branching: why it is not a separate merge algorithm

"Fork" copies the current state bytes of the document (baseline + pending updates)
into a new document — the server copies them as-is without decoding, so it works
the same for plain and encrypted documents. "Merge branch" is more interesting:
both the target document and the branch are decoded in the browser, and their
states are fed one after another into a third, temporary `Y.Doc`
(`Y.applyUpdate` twice) — the result is shown in the three-pane preview. On
confirmation the browser applies the merged state **directly to the live document
that is already open** (`Y.applyUpdate(provider.doc, mergedStateBytes)`) — Yjs
computes exactly the difference that is not there yet, and it goes over the
network the same way as a normal keystroke (encrypt if needed → send → persist →
broadcast). There is intentionally no separate `/merge` REST endpoint — it is not
needed.

## Quick start

```bash
cp .env.example .env   # change the secrets if you want
docker compose up --build
```

Open `http://localhost:8080`, register a user and create a document. Open the same
document link in another browser or incognito window under a second account —
edits, cursors and "typing…" status sync live.

Services:

- `http://localhost:8080` — frontend (React SPA)
- `http://localhost:8081` — API/WebSocket via the nginx load balancer (two
  instances `backend-1`/`backend-2` behind it, `ip_hash`)
- `localhost:5432` — Postgres (`mgd`/`mgd_password` by default)
- `localhost:6379` — Redis

### Checking horizontal scaling

```bash
docker compose logs -f backend-1 backend-2
```

Open a document in two tabs. Because of `ip_hash` in nginx, different clients
(different IPs/sessions) can land on different instances — the logs show which
instance handles each socket's `join-document`, and edits still appear for all
participants instantly thanks to Redis.

## Local development without Docker

```bash
# Postgres + Redis are still easiest to run via Docker:
docker compose up -d postgres redis

cd backend
npm install
npm run migrate     # applies schema.sql to the database
npm run dev         # http://localhost:4000

# in another terminal
cd frontend
npm install
npm run dev         # http://localhost:5173 (no Vite proxy needed — just
                    # set VITE_API_URL=http://localhost:4000 in .env)
```

## Environment variables

See `.env.example`. The main ones:

- `JWT_SECRET` — secret for signing tokens (be sure to change it in production)
- `CORS_ORIGIN` — the frontend origin allowed for requests/WS
- `VITE_API_URL` — backend URL baked into the frontend at build time
- `PERSIST_DEBOUNCE_MS` — how often (after a pause in edits) the document state is
  saved to Postgres (2 s by default)

## Access model

Like Google Docs with "anyone with the link": any signed-in user who opens
`/doc/:id` gets read/write access and the document appears in their dashboard list.
Only the owner can delete a document.

## Known limitations (deliberate scope)

- **Permissions** — a binary "owner / anyone with the link" model, without
  read-only roles or explicit email invites.
- **History checkpoints** — a snapshot is written not on every keystroke but at
  most once per `SNAPSHOT_INTERVAL_MS` (2 minutes by default), plus one base
  snapshot when the document is created — enough to "rewind the document", but not
  a keystroke-level change history.
- **Reactions and the authorship heatmap are not persisted** — on purpose: they are
  ephemeral, like indicators in Zoom/Meet, and are not saved in the document or the
  database.
- **The timelapse update log is not compacted** — `document_updates` stores every
  Yjs update of a document with no time limit (with a safety read limit of
  `TIMELAPSE_MAX_OPS = 4000` per request). Fine for a portfolio project; in
  production it would be worth periodically trimming updates older than the
  earliest snapshot a user could realistically want to rewind to.
- **Zero-knowledge is honest but not absolute encryption**: the server cannot see
  the document's text, title or comments, but it *does* see presence metadata
  (participant name, cursor color, the fact that someone is typing) and the
  document's existence and size — a documented boundary, see the section above.
- **Don't lose the encryption key** — as with any real zero-knowledge service, the
  key lives only in the link and in the localStorage of browsers that opened the
  document; if nobody saved the link with `#key=…` and localStorage is cleared
  everywhere, the document cannot be recovered *by design* (otherwise the
  encryption would not be zero-knowledge).

## Testing

The deployed demo at [middocs.vercel.app](https://middocs.vercel.app) was checked
end to end with two accounts editing the same document at once: avatars, live
highlights and the text stayed in one `Y.Doc`. The code was also reviewed for two
race conditions in `roomManager.ts` (concurrent first connection to a document
that is not yet loaded, and room eviction at the moment of a new join), for the
risk of reusing one Socket.io connection across documents on the client, and for
consistency of the REST endpoints (`/state`, `/branches`, `/branch`, `/timelapse`,
`/timelapse/updates`) between `routes.ts`, `service.ts`, `roomManager.ts` and the
client's `api/client.ts`. To run the full two-instance setup locally, use
`docker compose up --build`.

## Deployment

The frontend deploys to Vercel from `frontend/` on every push to `master`.
