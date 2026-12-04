# Glossary

Terms used in the SyncMe code, CLI output and these pages, in alphabetical order. Each entry is short
and links to the page that explains it in depth. Where the docs and the code use different words for
the same thing, the entry names both.

**Archive (client)**: Local copies the client takes before it deletes or replaces a file, in `<local_path>/.syncme/archive/`
(directory workspace) or `.syncme/archive/` next to the file (`[[files]]` entry). Names are the
relative path with `/` turned into `__` (for a `[[files]]` entry, the file name), then `_<unix time>`
and `-<n>` if taken
(`SyncMe-Client/client/archive.py`). `syncme-client archive list|restore` works on these copies only.
See [Usage: Archive](./usage.md#archive).

**Archive (server)**: Where the server moves a file when it is deleted: `<workspace>/<path>_<unix time>[-<n>]`
under `ARCHIVE_DIR` (default `<STORAGE_DIR>/archive`) (`archive_file` in `SyncMe-Server/app/storage.py`).
Restored through `POST .../archive/restore`; the client CLI has no command for it. `prune
--archive-days` removes old copies. See [Reference: Storage layout](./reference.md#storage-layout).

**Base revision / expected revision**: The revision a client last saw for a file, sent so the server can detect a concurrent change. The
code never says "base revision": the client stores it as `server_revision` in its `files` table and
sends it in `If-Match`; the server parses it with `parse_if_match` and checks it as
`expected_revision` in `db.upsert_file` and `db.delete_file`. See
[Reference: Revisions and optimistic concurrency](./reference.md#revisions-and-optimistic-concurrency).

**`baseline` / `index`**: Values of `client_name` in `file_versions` for rows that startup indexing created, not a client:
`baseline` for an existing file that had no history row yet, `index` for a file added or changed
directly on disk. See [Reference: Server startup](./reference.md#server-startup).

**CAS (content-addressable storage)**: The server's per-workspace store of every distinct file content, at
`objects/<workspace>/<sha256[:2]>/<sha256[2:]>`. The code calls an entry an *object*
(`store_cas_object`, `get_cas_object`), not a blob; `cas.*` files in it are temp files being written.
The same content in two workspaces is stored twice. See
[Reference: Storage layout](./reference.md#storage-layout) and [Design decisions](./design-decisions.md).

**Client key**: A random key that identifies one client machine, created with `keys add <name>` and stored in plain
text in `keys.toml` on the server. The server learns who a request comes from only through this key.
See [Operations: Client keys](./operations.md#client-keys).

**Client name**: The name of a client key: the `[clients.<name>]` table in `keys.toml`, 1-32 characters from
`a-z 0-9 -`, not starting with `-`. `verify_token` returns it, and it is what the server records as
`client_name` and sends as `origin_client_id` in events. Not the same as `client_id`.

**`client_id`**: A config value (`[server] client_id`, default `default_client`) sent as the `X-Client-ID` header.
It only tells apart several processes that use the same key, for echo suppression; it never decides
who made a change. See [Configuration: `[server]`](./configuration.md#server).

**Conflict**: The server has a newer version of a file and the local copy also changed since the last sync (or is
an untracked local file with different content). The client keeps both: the server version under the
original name and the local one as a conflict copy, and records a pending conflict. See
[Reference: Conflicts on the client](./reference.md#conflicts-on-the-client) and
[Usage: Conflicts](./usage.md#conflicts).

**Conflict copy**: The renamed local file, `<stem>.conflict.<unix time>[_<n>]<suffix>`. Never synced: `*.conflict.*` is
a built-in ignore pattern, and the server's `normalize_path` rejects such names with `400`
(`_CONFLICT_ARTIFACT_RE` in `SyncMe-Server/app/validation.py`). A conflict is pending only while its
copy exists.

**Conflict status**: The `status` column of the client `conflicts` table: `pending`, `resolved` or `dismissed`. Only one
pending row per path. See [Reference: SQLite schema](./reference.md#sqlite-schema).

**Conflict strategy**: `ask`, `server`, `local` or `both`, set by `conflict_strategy` in the config or
`init --conflict-strategy`. It only preselects the answer at the conflict prompt of `init`; `run` and
`sync` do not use it. See [Usage: init](./usage.md#init).

**Debounce**: The watcher collects local file events for `debounce_seconds` (default 1.0) before it triggers one
reconcile. See [Configuration: `[server]`](./configuration.md#server).

**Directory workspace**: A workspace defined by a `[[directories]]` block: a whole directory tree, filtered by `.smignore`
and `exceptions`, run by `SyncEngine` (`SyncMe-Client/client/engine.py`), with its state in
`<local_path>/.syncme/local_state.db`. See [Configuration: `[[directories]]`](./configuration.md#directories).

**Echo suppression**: The server does not send a change event back to the stream that made the change. Streams are matched
on the client name plus `X-Client-ID`; if either side has no `X-Client-ID`, all streams of that key
are skipped (`Broadcaster.broadcast` in `SyncMe-Server/app/events.py`). See
[Reference: Server-Sent Events](./reference.md#server-sent-events).

**exceptions**: Extra ignore patterns in one `[[directories]]` block, with the `.smignore` pattern rules but no
comment handling; a string is split on commas. Meant for machine-specific exclusions. See
[Configuration: exceptions](./configuration.md#exceptions).

**Exit code 78**: `EXIT_AUTH` in `SyncMe-Client/client/errors.py` (`EX_CONFIG` from sysexits): the server answered
`401`, so the key was rejected. The systemd unit does not restart on it. See
[Usage: Exit codes](./usage.md#exit-codes).

**Fallback poll**: A full reconcile every `poll_interval_seconds` (default 300, `0` turns it off), in case the event
stream missed something. See [Reference: Architecture](./reference.md#architecture).

**File group / file workspace**: A workspace made of `[[files]]` blocks with the same `workspace` value: single files from anywhere on
disk, each stored on the server under its `remote_path`. Run by `FileGroupEngine`
(`SyncMe-Client/client/file_engine.py`), with its state in `~/.local/share/SyncMe/state/<workspace>.db`.
`.smignore` and `exceptions` do not apply. See [Configuration: `[[files]]`](./configuration.md#files).

**HEAD revision**: The revision of the newest row for a path, including a delete. Sent as `X-SyncMe-Head-Revision` on a
`409`, next to `X-SyncMe-Current-Revision`, which is 0 when the file is deleted. See
[Reference: Revisions and optimistic concurrency](./reference.md#revisions-and-optimistic-concurrency).

**init**: The command `syncme-client init` runs the initial sync: it compares the whole
local tree with the whole server state and asks about each difference. It then sets the `initialized`
flag in the local `metadata` table, which `run` and `sync` require. On an initialized workspace `init`
asks `Re-run initial sync?` first. See [Usage: init](./usage.md#init).

**Key file**: `keys.toml` on the server, path from `SYNCME_KEYS_FILE` (default `<DATA_DIR>/keys.toml`;
`/keys/keys.toml` in Docker Compose). Must not be accessible by group or others (`chmod 600`); the server refuses to start without a
valid one and reloads it when it changes (`KeyStore` in `SyncMe-Server/app/keys.py`). See
[Operations: Client keys](./operations.md#client-keys).

**Mass deletion guard**: In a directory workspace, if 5 or more tracked files exist and more than half of them are missing
locally, the reconcile skips sending deletions to the server and prints `mass deletion threshold
exceeded`. See [Reference: Architecture](./reference.md#architecture).

**Optimistic concurrency (OCC)**: Writes are not locked in advance. A client sends the revision it last saw (`If-Match`), and the
server refuses the write with `409 Conflict` if the file has moved on. See
[Reference: Revisions and optimistic concurrency](./reference.md#revisions-and-optimistic-concurrency).

**`origin_client_id`**: Field of an SSE event: the client name of the key that made the change, not the `client_id` from the
config. See [Reference: Server-Sent Events](./reference.md#server-sent-events).

**Prune**: The server command `prune` (`prune_storage` in `SyncMe-Server/app/storage.py`): removes old
`file_versions` rows (`--keep-versions` or `--keep-days`), then CAS objects no row refers to, and with
`--archive-days` old server archive files. The server never prunes on its own; the example
`SyncMe-Server/systemd/syncme-backup.service` runs `prune --keep-days 14 --archive-days 14` before each
backup. See
[Operations: Pruning history](./operations.md#pruning-history).

**Reconcile**: One sync pass for a workspace: fetch everything newer than the last seen server revision, apply it
locally, send local deletions, upload changed local files. Triggered by the watcher, by every SSE
event, by the fallback poll and by `syncme-client sync`. See
[Reference: Architecture](./reference.md#architecture).

**Reserved names**: Workspace ids `objects` and `archive` (they are directories of the server storage), and path
components starting with `.syncme-upload-` (`RESERVED_PREFIX`, the server's upload temp files). Both
get `400`. The client's own temp files start with `.syncme-tmp-` and are always ignored. See
[Reference: Workspaces](./reference.md#workspaces).

**Revision**: A number from the per-workspace counter (`current_revision:<workspace>` in the server `metadata`
table). Every upload, delete and restore in a workspace takes the next one, so the revisions of one
file increase but have gaps. A restore never reuses an old number: it is a new revision with old
content. See [Reference: Revisions and optimistic concurrency](./reference.md#revisions-and-optimistic-concurrency).

**`.smignore`**: A file in the root of a directory workspace with `.gitignore`-style patterns for files that are not
synced. It is not synced itself, so create it on every machine. See
[Configuration: .smignore](./configuration.md#smignore).

**SSE event**: A message on the Server-Sent Events stream `GET .../events`, one stream per workspace. The server
sends `file_updated` and `file_deleted`. The client's `listen_events` (`SyncMe-Client/client/api.py`)
also yields a `connected` event when the stream opens; the server never sends that one. See
[Reference: Server-Sent Events](./reference.md#server-sent-events).

**Sync lag**: How far a client is behind a workspace, shown by the server commands `python -m app.cli status` (`Client Lag`) and
`python -m app.cli client status <name>` (`Lag`): the current revision minus the client's `last_synced_revision`,
printed as `-<n>` or `synced`. `last_synced_revision` is the highest of the `since_revision`
values the client sent to `sync/state` and the revisions of its own uploads and deletes. See [Operations: Status and telemetry](./operations.md#status-and-telemetry).

**`SYNCME_API_KEY`**: Same name, two effects. On the client it overrides `[server] api_key`. On the server it is no longer
supported: if it is set, `KeyStore.load` refuses to start the server. See
[Configuration: Client environment variables](./configuration.md#client-environment-variables) and
[Operations: From a shared key to per-client keys](./operations.md#from-a-shared-key-to-per-client-keys).

**Target**: A configured `[[directories]]` or `[[files]]` entry. `syncme-client targets` lists them; `history`
and `restore` exit with code 1 for a file that is in no target. See
[Usage: status and targets](./usage.md#status-and-targets).

**Tombstone**: The record of a delete. The code has no such name: it is a `file_versions` row with `is_deleted = 1`,
`sha256 = NULL` and `size = 0`, and the `files` row is set to `is_deleted = 1` with the new revision. A
write whose `If-Match` names an older revision gets `409` with `X-SyncMe-Conflict-Reason: deleted`. See
[Reference: SQLite schema](./reference.md#sqlite-schema).

**Workspace**: The unit of sync on the server: its own revision counter, file tree, CAS directory and event stream.
The id must match `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`. Machines that use the same workspace id share its
files. See [Reference: Workspaces](./reference.md#workspaces).
