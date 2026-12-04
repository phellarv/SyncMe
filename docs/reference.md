# How SyncMe works

This page explains the moving parts: what the client and server do, how revisions and conflicts are
detected, where data lives, and the REST API. For setup and daily use, see [setup](./setup.md) and
[usage](./usage.md). For limits and server operations, see [operations](./operations.md).

## Architecture

```
  machine A                                   machine B
+---------------------------+               +---------------------------+
| syncme-client run         |               | syncme-client run         |
|  watchdog (debounced)     |               |  watchdog (debounced)     |
|  SyncEngine / FileGroup-  |               |  SyncEngine / FileGroup-  |
|  Engine per workspace     |               |  Engine per workspace     |
|  local SQLite state       |               |  local SQLite state       |
+-------------+-------------+               +-------------+-------------+
              |  HTTPS: REST + one SSE stream per workspace |
              +----------------------+----------------------+
                                     |
                        +------------+------------+
                        | SyncMe-Server (FastAPI) |
                        |  SQLite (WAL)           |
                        |  workspaces/  objects/  |
                        |  archive/               |
                        +-------------------------+
```

- **Server** (`SyncMe-Server/app/`): FastAPI app. Stores the current file tree per workspace on disk,
  every revision in a content-addressable store (CAS), and the metadata in one SQLite database in WAL
  mode. Authenticates every request with a per-client API key and pushes change events over
  Server-Sent Events (SSE).
- **Client** (`SyncMe-Client/client/`): Click CLI and daemon. For each workspace it runs three loops
  side by side:
  1. a watchdog filesystem watcher; changes are batched over `debounce_seconds` (default 1.0) and
     trigger a reconcile,
  2. an SSE listener; the stream opening and every event trigger a reconcile,
  3. a fallback poll every `poll_interval_seconds` (default 300; `0` turns it off).

  `syncme-client run` does one reconcile first, then starts the three loops.

A **reconcile** pass asks the server for everything newer than the last server revision the client
has seen (`GET .../sync/state?since_revision=N`), applies those changes locally, sends local
deletions, then walks the local tree and uploads files whose content changed. If any remote entry
failed for a retryable reason (network, HTTP error, hash mismatch, local I/O), the stored server
revision is not advanced, so the next pass fetches the same entries again.

Safety rails in the reconcile pass:

- Paths from the server are joined to the local directory with a check that they stay inside it;
  unsafe paths are skipped with a warning.
- Downloads go to a `.syncme-tmp-*` file, are checked against the expected SHA-256, and are then
  renamed into place.
- In a directory workspace, if 5 or more tracked files exist and more than half of them are missing
  locally, the local deletion pass is skipped instead of deleting them on the server.

## Workspaces

A workspace is the unit of sync on the server: its own revision counter, its own file tree, its own
CAS directory, its own event stream. The client config maps local paths to workspaces in two ways
(see [configuration](./configuration.md)):

| Config section | Engine | Workspace id | Local state database |
| :--- | :--- | :--- | :--- |
| `[[directories]]` | `SyncEngine` | `name` | `<local_path>/.syncme/local_state.db` |
| `[[files]]` | `FileGroupEngine` | `workspace` (all entries with the same value form one workspace) | `~/.local/share/SyncMe/state/<workspace>.db` |

- A directory workspace mirrors a whole directory tree, filtered by `.smignore`.
- A file group syncs single files from anywhere on disk; each file is stored on the server under its
  `remote_path` (default: the file name). Two entries in one group may not share a `remote_path`,
  and a file group may not use the same name as a directory workspace.
- Workspace ids on the server must match `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`; `objects` and
  `archive` are reserved.

## Revisions and optimistic concurrency

- Each workspace has one revision counter (SQLite `metadata` key `current_revision:<workspace>`).
  Every upload, delete or restore in the workspace takes the next number, so the revisions of a
  single file are increasing but not consecutive.
- A download returns the file's current revision in the `ETag` header (the bare number).
- An upload or delete may send `If-Match` with the revision the client last saw. The server accepts
  `"N"`, `W/"N"` or a bare `N`; the client sends the bare number. For an upload, a missing or
  deleted file counts as revision 0. A delete of a missing or deleted file gets `404`.
- If the expected revision does not match, the server answers `409 Conflict` without touching the
  file, with these headers:

  | Header | Meaning |
  | :--- | :--- |
  | `X-SyncMe-Conflict-Reason` | `revision_mismatch`, `missing` or `deleted` |
  | `X-SyncMe-Current-Revision` | Current revision (0 if missing or deleted) |
  | `X-SyncMe-Head-Revision` | Revision of the latest row for the path, including a delete |
  | `X-SyncMe-Current-SHA256` | SHA-256 of the current content (empty if missing or deleted) |

- Exception: an upload whose content (SHA-256) equals the current content, with an older expected
  revision, is treated as already applied and returns the current revision without a new one.
- Writes are atomic: the body is streamed to a `.syncme-upload-*` temp file in the workspace root,
  fsynced, copied into the CAS, and renamed into place inside the same SQLite transaction
  (`BEGIN IMMEDIATE`) that records the revision. If the rename fails, the row is rolled back.
  Known limit: if the SQLite commit itself fails after the rename, the new file stays on disk
  without its row; startup indexing records it as a new revision at the next start.

### Conflicts on the client

When the local file and the server file both changed, the client downloads and verifies the server
version first, renames the local file to `<stem>.conflict.<unix-ts><suffix>` (a `_<n>` is added
after the timestamp if that name exists), puts the server version in place, records the conflict in
the local `conflicts` table, and sends a desktop notification. Conflict copies are never synced:
the client ignores `*.conflict.*`, and the server rejects any request for a path whose name looks
like a conflict copy. Resolving conflicts is covered in [usage](./usage.md).

## Server-Sent Events

`GET /api/v1/workspaces/{workspace_id}/events` is a long-lived SSE stream.

- Each event is `event: message` with JSON data:

  ```json
  {"event": "file_updated", "path": "notes/todo.md", "revision": 42, "origin_client_id": "laptop"}
  ```

  `event` is `file_updated` (upload, archive restore, history restore) or `file_deleted`.
  `origin_client_id` is the name of the client key that made the change.
- Echo suppression: a change is not sent back to the stream that made it. Streams are matched on the
  key name plus the `X-Client-ID` header (the client's `client_id`). If either side has no
  `X-Client-ID`, all streams of the same key are skipped.
- Every 15 seconds without an event the server sends a keepalive comment, and on every wake-up it
  checks the key again; a revoked or changed key ends the stream.
- One key may hold at most 10 open streams (`MAX_SUBSCRIBERS_PER_CLIENT`); more get `429`. Each
  stream has a queue of 100 events (`QUEUE_MAXSIZE`); if it overflows, the server ends the stream.
  Both numbers are defaults that the server operator can change.
- Events missed while disconnected are not replayed. The client reconciles each time a stream
  opens, so nothing is lost.
- The client treats 60 seconds of silence as a dead connection. It reconnects with exponential
  backoff from 1 s up to 60 s; the backoff resets only after a stream stayed open for 30 s.
- A `401` on any request stops the client with exit code 78 (see [usage](./usage.md)).

## Storage layout

Server, under `STORAGE_DIR` (default `<DATA_DIR>/files`, `DATA_DIR` default `./data`; see
[configuration](./configuration.md) for all server variables):

```
<STORAGE_DIR>/
├── workspaces/<workspace>/<path>                    current files
├── objects/<workspace>/<sha256[:2]>/<sha256[2:]>    CAS: one object per distinct content
└── archive/<workspace>/<path>_<unix-ts>[-<n>]       files removed by a delete
<DATA_DIR>/server_state.db                           SQLite database (DB_PATH)
<DATA_DIR>/server_state.db.lock                      lock shared by the server, exclusive during restore
```

- Every path from a request is normalized (no `..`, no leading `/`, no backslash) and must resolve
  inside its workspace directory; anything else gets `400`.
- The CAS is per workspace: the same content in two workspaces is stored twice, the same content in
  many revisions of one workspace once. Objects are written via a `cas.*` temp file, fsynced and
  renamed.
- A delete moves the current file into `archive/` (or `ARCHIVE_DIR` if set) and records a tombstone
  revision. Overwrites are not archived on disk; old content stays reachable through the CAS.
- `prune` (see [operations](./operations.md)) removes old `file_versions` rows, then deletes CAS
  objects that neither `files` nor `file_versions` reference, and optionally expired archive files.

Client:

```
<local_path>/.syncme/local_state.db              directory workspace state
<local_path>/.syncme/archive/<path>_<unix-ts>    local copies taken before the client deletes or
                                                 replaces a file
                                                 ("/" in <path> becomes "__")
~/.local/share/SyncMe/state/<workspace>.db       file group state
<parent of file>/.syncme/archive/<name>_<unix-ts> local copies for a file group entry
```

## SQLite schema

Server (`server_state.db`):

| Table | Key | Columns | Purpose |
| :--- | :--- | :--- | :--- |
| `files` | `(workspace_id, path)` | `sha256`, `size`, `mtime`, `revision`, `is_deleted` | Current state of every path |
| `file_versions` | `(workspace_id, path, revision)` | `sha256`, `size`, `mtime`, `client_name`, `created_at`, `is_deleted` | Every revision; a delete is a row with `is_deleted = 1`, `sha256 = NULL`, `size = 0` |
| `metadata` | `key` | `value` | `current_revision:<workspace>` counters |
| `client_state` | `(client_name, workspace_id)` | `last_seen`, `last_synced_revision`, `last_ip` | Telemetry for `cli clients` / `cli status` |
| `sse_connections` | `conn_id` | `client_name`, `workspace_id`, `last_seen` | Open event streams, used to show clients as online |

Indexes: `idx_file_versions_path (workspace_id, path, revision DESC)` and
`idx_sse_connections_client_seen (client_name, last_seen)`.

`client_name` in `file_versions` is the key name that made the change, or `baseline` / `index` for
rows created by startup indexing.

Client (`local_state.db` and `state/<workspace>.db`):

| Table | Columns | Purpose |
| :--- | :--- | :--- |
| `files` | `path` (key), `sha256`, `size`, `mtime`, `server_revision`, `is_deleted` | Last synced state per file |
| `metadata` | `key`, `value` | `last_server_revision`, `initialized` |
| `conflicts` | `id`, `workspace`, `rel_path`, `server_file`, `conflict_file`, `detected_at`, `status` (`pending`/`resolved`/`dismissed`), `resolved`, `resolution`, `resolved_at` | Conflict records; one pending row per path |

A pending conflict whose `.conflict.` file no longer exists is dismissed on the next reconcile.

## Server startup

On start the server:

1. loads the key file and refuses to start if it is missing or invalid,
2. takes the shared lock on `<db>.lock`; if a `cli restore` holds it, startup fails,
3. deletes `.syncme-upload-*` temp files older than 1 hour left by a crash,
4. deletes `sse_connections` rows older than 60 seconds,
5. starts indexing in a background thread and begins serving requests at once.

Indexing walks `workspaces/` and brings the database in line with files that were changed on disk
directly:

- a file whose size and mtime match its row but has no `file_versions` row gets one, with
  `client_name = baseline`, and its content is copied to the CAS;
- a new or changed file is hashed; if the content is unchanged only the metadata is updated,
  otherwise it gets a new revision with `client_name = index`;
- directories with an invalid workspace id and files with invalid paths are skipped with a warning.

Clients pick up indexed changes on their next reconcile; indexing does not send SSE events.

## REST API

All endpoints except the health checks need `Authorization: Bearer <api_key>`. A wrong or missing
key gives `401`. Only the header is read: a key in the query string is ignored. The presented key is
compared in constant time against every key in the key file, and failed attempts are logged with the
source IP, never with the key. An invalid workspace id or path gives `400`; an invalid query parameter or JSON
body gives `422`. The interactive API docs
(`/docs`, `/redoc`, `/openapi.json`) are switched off.

| Method | Path | Request | Response | Status codes |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/health`, `/api/v1/health` | none, no auth | `{"status": "ok"}` | 200, 503 |
| `GET` | `/api/v1/workspaces/{ws}/sync/state` (alias `/api/v1/workspaces/{ws}/files`) | query `since_revision` (default 0) | `files` changed after that revision, `latest_revision` | 200, 401 |
| `GET` | `/api/v1/workspaces/{ws}/files/{path}` | | file content, `ETag: <revision>` | 200, 401, 404 |
| `PUT` | `/api/v1/workspaces/{ws}/files/{path}` | body: raw bytes; optional `If-Match` | `{"revision": N}` | 200, 401, 409, 413 |
| `DELETE` | `/api/v1/workspaces/{ws}/files/{path}` | optional `If-Match` | `{"revision": N}` | 200, 401, 404, 409 |
| `GET` | `/api/v1/workspaces/{ws}/events` | | SSE stream | 200, 401, 429 |
| `GET` | `/api/v1/workspaces/{ws}/history/{path}` | query `limit` 1-1000 (default 50) | `{"path", "history": [...]}`, newest first | 200, 401 |
| `GET` | `/api/v1/workspaces/{ws}/revisions/{revision}/{path}` | | content of that revision from the CAS, `ETag: "<sha256>"` | 200, 401, 404 |
| `POST` | `/api/v1/workspaces/{ws}/history/{path}/restore` | JSON `{"restore_revision": N}` (or `"revision"`), optional `"expected_revision"` | `{"path", "revision", "new_revision", "sha256"}` | 200, 401, 404, 409, 413 |
| `GET` | `/api/v1/workspaces/{ws}/archive` | | `{"files": [{"archive_filename", "size", "mtime"}]}` | 200, 401 |
| `POST` | `/api/v1/workspaces/{ws}/archive/restore` | JSON `{"archive_filename", "target_path"}`, optional `"expected_revision"` | `{"revision": N}` | 200, 401, 404, 409, 413 |

Notes:

- Every request may carry `X-Client-ID`; it is used only for echo suppression (see above). The
  name recorded with a change always comes from the API key.
- A restore (from history or from the archive) is a new revision with the old content; it is
  broadcast as `file_updated`.
- The two `POST` bodies are limited to 64 KiB (`413`). Uploads are limited by `MAX_UPLOAD_BYTES`
  (see [operations](./operations.md)).
- A `409` on `PUT` or a restore also covers a path that clashes with an existing file or directory
  (for example, uploading `a/b` when `a` is a file).
