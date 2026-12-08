# SyncMe-Server internals

This page is for a developer about to change the server. It walks through the code in
`SyncMe-Server/app/`: what each module does, how a request flows through it, and where to make common
changes. For the REST API table, the storage layout and the SQLite schema, see
[Reference](./reference.md#rest-api), [Storage layout](./reference.md#storage-layout) and
[SQLite schema](./reference.md#sqlite-schema). For running the server, see [operations](./operations.md).

## Module map

| Module | Responsibility |
| :--- | :--- |
| `SyncMe-Server/app/main.py` | The FastAPI `app`: the `lifespan` startup/shutdown hook and every route handler. |
| `SyncMe-Server/app/auth.py` | The `verify_token` dependency (bearer key to client name) and `_source_ip`. |
| `SyncMe-Server/app/keys.py` | The key file: parsing and validation (`read_clients`), the in-memory `KeyStore`, and the `python -m app.keys` CLI. |
| `SyncMe-Server/app/config.py` | `Settings` (pydantic-settings) and the module-level `settings` instance. |
| `SyncMe-Server/app/validation.py` | Input checks: `validate_workspace_id`, `normalize_path`, `parse_if_match`, the `valid_workspace` dependency, and the length limits. |
| `SyncMe-Server/app/db.py` | SQLite: thread-local connections, `init_db`, revision counters, file and version rows, client telemetry, SSE connection rows, prune queries, startup indexing, the state lock. |
| `SyncMe-Server/app/storage.py` | The file tree on disk: workspace, CAS and archive directories, `store_cas_object`, `archive_file`, the two restore paths, `sweep_stale_temp_files`, `prune_storage`. |
| `SyncMe-Server/app/events.py` | The in-process `Broadcaster` that fans change events out to SSE subscriber queues. |
| `SyncMe-Server/app/logging_config.py` | Loads `log_config.json`, `configure_logging`, and the access-log filter that redacts credentials in query strings. |
| `SyncMe-Server/app/cli.py` | The `python -m app.cli` admin CLI: `clients`, `status`, `client status`, `prune`, `backup`, `verify-backup`, `restore`. |
| `SyncMe-Server/app/backup.py` | Backup archives: `create_backup`, `verify_backup`, `restore_backup`. No CLI of its own; called from `app.cli`. |

Dependencies between modules run one way, with a few local imports to break cycles: `main` imports
`db`, `storage`, `events`, `auth`, `keys`, `validation` and `logging_config`; `storage` imports `db`;
`db` imports `storage` inside the functions that need it (`upsert_file`, `delete_file`,
`index_existing_files`).

## Startup and shutdown

`lifespan` in `SyncMe-Server/app/main.py` runs these steps in order (the user-facing description is in
[Server startup](./reference.md#server-startup)):

1. `configure_logging()`.
2. `keystore.load()`. A `KeyFileError` stops the server.
3. `db.lock_server_state(exclusive=False)` takes a shared `flock` on `<db>.lock`. If `cli restore` holds
   it exclusively, `BlockingIOError` is turned into a `RuntimeError` and startup fails. The descriptor
   is closed in the `finally` at shutdown.
4. `storage.sweep_stale_temp_files()` deletes `.syncme-upload-*` files older than
   `STALE_TEMP_SECONDS` (3600).
5. `db.prune_stale_sse_connections()` deletes `sse_connections` rows older than 60 seconds.
6. `db.index_existing_files(storage.get_files_dir())` starts in a thread
   (`asyncio.create_task(asyncio.to_thread(...))`). A done callback logs a failure on `syncme.index`.
   The app serves requests at once; at shutdown the lifespan awaits the indexing task.

The app is created with `docs_url=None, redoc_url=None, openapi_url=None`, so no schema is served.

## Request lifecycle

Every workspace route is declared with
`dependencies=[Depends(auth.verify_token), Depends(valid_workspace)]`. FastAPI runs them in that order,
so an unauthenticated request gets `401` before the workspace id is looked at
(`test_bad_workspace_is_checked_after_auth` in `SyncMe-Server/tests/test_path_security.py`). Handlers that need the client name declare
`client_name: Annotated[str, Depends(auth.verify_token)]` as well.

Async handlers (`async def`) run the database work and file commits through `asyncio.to_thread`
(`put_file` calls the path helpers `storage.get_file_path` and `storage.get_workspace_dir` directly);
plain `def` handlers call everything directly.

### Upload: `PUT /api/v1/workspaces/{workspace_id}/files/{path}`

Handler: `put_file` in `SyncMe-Server/app/main.py`.

1. **Auth and workspace:** `auth.verify_token` returns the client name; `valid_workspace` calls
   `validate_workspace_id` (400 on a bad id).
2. **Validation:** `normalize_path(path)` (400 on a bad path) and `parse_if_match(if_match)` (400 on a
   malformed header, `None` when absent).
3. **Size check before reading:** `_declared_length(request)` parses `Content-Length`; a value over
   `settings.MAX_UPLOAD_BYTES` gives `413` before a temp file is created.
4. **Target path:** `storage.get_file_path(workspace_id, path)` resolves the path and raises `400` if it
   escapes the workspace directory or is the workspace root.
5. **Stream to a temp file:** a `NamedTemporaryFile` with prefix `RESERVED_PREFIX`
   (`.syncme-upload-`) in the workspace root. The body is read with `request.stream()`, hashed with
   SHA-256, and counted; going over the limit mid-stream gives `413`. The file is fsynced.
6. **Database and disk, one transaction:** `_persist_upload` calls `db.upsert_file(...)` with
   `before_commit=commit_file`. Inside `BEGIN IMMEDIATE`, `upsert_file` checks `expected_revision`
   (409 with the conflict headers, see
   [Revisions and optimistic concurrency](./reference.md#revisions-and-optimistic-concurrency)), takes
   the next revision with `_increment_revision`, writes the `files` and `file_versions` rows, then calls
   `commit_file`. `commit_file` copies the temp file into the CAS (`storage.store_cas_object`), creates
   the parent directories and `os.replace`s the temp file onto the target. If that raises, the
   transaction is rolled back.
7. The call is wrapped in `asyncio.shield(asyncio.to_thread(...))`, so a client that disconnects cannot
   cancel the handler halfway through the commit.
8. `IsADirectoryError`, `NotADirectoryError` and `FileExistsError` become `409` ("Path conflicts with
   an existing file or directory"). The `finally` unlinks the temp file if it is still there.
9. **Event:** `events.broadcaster.broadcast(workspace_id, "file_updated", path, new_rev, client_name,
   origin_instance_id=x_client_id)`.
10. **Telemetry:** `db.record_client_activity(...)` with the new revision and `auth._source_ip(request)`.
    It catches and logs its own errors, so it never fails a request.

A delete (`delete_file`) follows the same shape without a body: `db.delete_file` checks the revision,
writes the tombstone rows and calls `storage.archive_file` inside the same transaction (returning `409`
if an existing file blocks the archive parent directory), then the handler broadcasts `file_deleted`.

The two restore routes (`restore_archive`, `restore_history`) read their JSON body with
`_read_bounded_json` and go through `storage.restore_file` / `storage.restore_cas_file`, which both end
in `_commit_restored_file`. That function copies the source to a temp file in the workspace root, then
calls `db.upsert_file(..., before_commit=commit_file, on_noop=...)`, where `commit_file` creates the
parent directories, stores the CAS object for archive restores (so a `409` leaves no orphan CAS object),
and renames the temp file into place. Both record the temp file's `st_mtime` in the database and
broadcast `file_updated` unless the restore was a no-op.

### Download: `GET /api/v1/workspaces/{workspace_id}/files/{path}`

Handler: `get_file` (sync).

1. **Auth and workspace:** the route dependencies, as above.
2. **Validation:** `normalize_path(path)`.
3. **Database:** `db.get_file(workspace_id, path)`. No row or `is_deleted` gives `404`.
4. **Storage:** `storage.get_file_path(...)`; a missing file on disk gives `404`.
5. **Response:** `FileResponse(file_path, headers={"ETag": str(file_record["revision"])})`.

A download publishes no event and records no client activity. `get_history_revision` is the same
shape, but reads the row with `db.get_file_version` and serves the CAS object from
`storage.get_cas_object`.

### Sync state: `GET .../sync/state`

`get_state` calls `db.get_state(workspace_id, since_revision)`, which returns `dict(row)` for every
`files` row with `revision > since_revision`, and records client activity with
`revision=min(since_revision, latest_revision)` so an out-of-range `since_revision` cannot inflate
`last_synced_revision`. Together with the upload and delete handlers, which record the new revision,
that is where `last_synced_revision` in `client_state` comes from (`record_client_activity` keeps the
maximum).

## Auth and the key store

`SyncMe-Server/app/auth.py`:

- `security = HTTPBearer(auto_error=False)`: a missing or non-bearer `Authorization` header gives
  `credentials = None` instead of FastAPI's own error.
- `verify_token` calls `keystore.authenticate(credentials.credentials)`. On `None` it logs
  `authentication failed from <ip>` on `syncme.auth` (never the token) and raises `401`
  ("Invalid or missing API key"). Otherwise it returns the client name.
- `_source_ip` returns the first `X-Forwarded-For` entry when `settings.TRUST_PROXY_HEADERS` is true
  and the value parses as a valid IP address (`ipaddress.ip_address`), otherwise the peer address;
  truncated to 64 characters.

`SyncMe-Server/app/keys.py`:

- `keys_path()` is `settings.SYNCME_KEYS_FILE` or `settings.DATA_DIR / "keys.toml"`.
- `read_clients(path)` validates the file and raises `KeyFileError` with a message that never contains
  a key. It rejects: a missing or unreadable file, mode bits in `0o077`, invalid TOML or UTF-8, no
  `[clients]` table or an empty one, a name that does not match `NAME_RE` (`[a-z0-9][a-z0-9-]{0,31}`), a key that
  does not match `KEY_RE` (at least `MIN_KEY_LEN` = 32 printable ASCII characters, no whitespace), and
  two clients with the same key.
- `KeyStore` holds `name -> key` in memory, guarded by a `threading.Lock`:
  - `load()` refuses to run while `settings.SYNCME_API_KEY` is set, records a stamp
    `(st_mtime_ns, st_ino, st_size)` of the file before reading it, then reads it with
    `read_clients`. Errors propagate (fail closed at startup).
  - `authenticate(token)` first calls `_reload_if_changed()`, then compares the token against every key
    with `secrets.compare_digest`, without an early exit. It returns the matching name or `None`.
  - `_reload_if_changed()` re-stats the file on every call. When the stamp changed it re-reads the file;
    if the new file is invalid it logs an error once and keeps the previous keys.
  - `set_keys()` installs keys without a file; the tests use it.
- `keystore` is the module-level instance shared by `auth`, `main` and the SSE handler.

The SSE handler keeps the raw token and calls `keystore.authenticate(token)` again on every wake-up; if
the result is no longer the same client name, the stream ends.

Key file writes (the CLI side) go through `_locked(path, create_dir)`, an exclusive `flock` on
`.keys.lock` in the key directory, and `_write`, which writes a `0600` temp file, fsyncs it and
`os.replace`s it onto the key file. `_render` writes the file back sorted by name; comments are not
preserved.

## Events and SSE fan-out

`SyncMe-Server/app/events.py` has one module-level `broadcaster = Broadcaster()`. It lives in the
server process only; the Docker image runs a single uvicorn process.

- `Broadcaster.workspaces` maps `workspace_id` to a list of
  `(client_id, queue, owner, instance_id)` tuples. `client_id` is a fresh UUID per stream, `owner` is
  the client name from the key, `instance_id` is the `X-Client-ID` header.
- `subscribe()` raises `TooManySubscribers` when `count_for(owner)` (streams of that owner across all
  workspaces) is already `MAX_SUBSCRIBERS_PER_CLIENT` (10). It returns a `SubscriberQueue`, an
  `asyncio.Queue` with `maxsize=QUEUE_MAXSIZE` (100) and a `dropped` flag.
- Both limits are module-level names, set once at import from `settings` (`app/config.py`), so they
  come from `.env` or the environment; the numbers above are the defaults. Tests change them with
  `monkeypatch.setattr(events, ...)`, and `tests/conftest.py` resets them to the defaults per test.
- `broadcast()` builds `{"event", "path", "revision", "origin_client_id"}` and calls `put_nowait` on
  every queue in the workspace, skipping the originator (echo suppression rules in
  [Server-Sent Events](./reference.md#server-sent-events)). A full queue raises `QueueFull`, which sets
  `queue.dropped = True`; the broadcaster never waits for a slow subscriber.
- `unsubscribe()` removes the stream and drops the workspace key when its list is empty.

`sse_events` in `SyncMe-Server/app/main.py`:

1. records client activity, subscribes (`429` on `TooManySubscribers`), and inserts a row with
   `db.register_sse_connection`;
2. `event_generator` loops: it ends the stream when `queue.dropped` is set, stops when the request is
   disconnected, and waits for the next message with a timeout of `SSE_REVALIDATE_INTERVAL` (15
   seconds);
3. on every wake-up it re-authenticates the token, refreshes the row with `db.touch_sse_connection`
   at most once per interval, and yields either a `keepalive` comment (timeout) or
   `{"event": "message", "data": json.dumps(msg)}`;
4. the `finally` unsubscribes and deletes the row with `db.unregister_sse_connection`.

The `sse_connections` table exists so that another process (the `cli` container) can tell whether a
client is online: `cli.is_client_active` checks `broadcaster.count_for(name)` first, then
`db.is_client_sse_active(name)` (a row seen in the last 60 seconds).

## CLI entry points

There are two: `python -m app.keys` and `python -m app.cli`. `app.backup` is a library used by
`app.cli`; it has no `__main__`. Which Compose service runs which command is in
[Where the commands run](./operations.md#where-the-commands-run).

| Command | Function | What it does |
| :--- | :--- | :--- |
| `python -m app.keys add <name>` | `keys._cmd_add` | Under the key lock: loads the file (or starts empty), refuses an existing name, adds `secrets.token_urlsafe(32)` with today's date, writes the file, prints the key to stdout. |
| `python -m app.keys list` | `keys._cmd_list` | Prints `name<TAB>created` per client, never keys. |
| `python -m app.keys revoke <name>` | `keys._cmd_revoke` | Under the key lock: removes the client; refuses to remove the last one. |
| `python -m app.cli clients` | `cli.cmd_clients` | Merges names from the key file with `client_state` rows; prints status, last seen, last IP and workspaces. |
| `python -m app.cli status` | `cli.cmd_status` | `db.get_workspaces_summary()` plus per-client lag from `client_state`. |
| `python -m app.cli client status <name>` | `cli.cmd_client_status` | One client: sync state per workspace and the last 10 rows from `db.get_client_recent_files`. |
| `python -m app.cli prune` | `cli.cmd_prune` -> `storage.prune_storage` | Deletes old `file_versions` rows (`db.prune_old_versions` or, with `--keep-days`, `db.prune_versions_older_than`), then unreferenced CAS objects, then (with `--archive-days`) old archive files. |
| `python -m app.cli backup` | `cli.cmd_backup` -> `backup.create_backup` | Snapshots the database with SQLite's online backup API, writes a `.tar.gz` with the CAS objects, workspace files, archive and a manifest, verifies it, renames it into place, applies retention. |
| `python -m app.cli verify-backup <archive>` | `cli.cmd_verify_backup` -> `backup.verify_backup` | Checks the layout, every CAS checksum, the manifest and that every referenced object is present. |
| `python -m app.cli restore <archive>` | `cli.cmd_restore` -> `backup.restore_backup` | Takes the exclusive state lock (fails while the server runs), verifies, extracts to a staging directory, seeds revision counters, repairs workspace files from the CAS, moves old data aside and swaps the new data in. |

Two details in `prune_storage` that matter when you change it: it skips CAS deletion entirely when both
`files` and `file_versions` are empty (an empty database must not wipe the CAS), and it collects the
candidate objects before it reads the referenced set with `db.get_referenced_cas_hashes()`, so an
object written meanwhile is not deleted.

In `restore_backup`, a workspace without a live revision counter is seeded at the backup revision plus
`REVISION_GAP` (1,000,000), so the server does not reissue a revision number a client has already
seen. Options and procedures: [Pruning history](./operations.md#pruning-history),
[Backup](./operations.md#backup), [Restore](./operations.md#restore).

## Logging

- `SyncMe-Server/log_config.json` is a `logging.config.dictConfig` dictionary. The `default` handler
  writes to stderr with uvicorn's `DefaultFormatter`; the `access` handler writes to stdout with
  uvicorn's `AccessFormatter` and the `redact_query_tokens` filter. Both formats start with a
  timestamp (`%Y-%m-%d %H:%M:%S`). The root logger, `uvicorn` and `uvicorn.error` use `default`;
  `uvicorn.access` uses `access`. All at `INFO`.
- The config is applied twice: by uvicorn (`--log-config log_config.json` in the Dockerfile `CMD`) and
  by `configure_logging()` in `lifespan`. `LOG_CONFIG_PATH` points at the file in the project root, so
  the file must ship next to `app/`; the Dockerfile copies it to `/app`.
- `RedactQueryTokensFilter` runs `redact_query` over the access log record's string arguments and
  replaces the values of `token`, `access_token`, `api_key` and `key` (`SENSITIVE_QUERY_PARAMS`) with
  `***`. It never drops a record.
- Application loggers: `syncme.auth`, `syncme.keys`, `syncme.storage`, `syncme.db`, `syncme.index`,
  `syncme.backup`, `syncme.health`. They propagate to the root logger (`index_existing_files` logs its
  per-file skip warnings on `syncme.index`).

## Container layout

`SyncMe-Server/Dockerfile` has two stages, both `python:3.12-slim`:

| Stage | What it does |
| :--- | :--- |
| `build` | Installs `uv==0.12.22`, copies `pyproject.toml` and `uv.lock`, runs `uv sync --frozen --no-dev --no-install-project` into `/app/.venv`. |
| final | Creates user and group `app` (uid/gid 1000, no home, `nologin` shell), copies `/app/.venv`, `app/` and `log_config.json`, puts the venv on `PATH`, sets `PORT=8000`, runs as `USER app`. `CMD` runs `sh -c "uvicorn app.main:app --host 0.0.0.0 --port ${PORT} --log-config log_config.json"`. |

`SyncMe-Server/docker-compose.yml` defines four services, all built from the same image and all with
`read_only: true`, a tmpfs on `/tmp`, `cap_drop: ["ALL"]` and `no-new-privileges:true`. `server` runs
the image `CMD` as `SERVER_UID:SERVER_GID`, mounts `/data` and `/storage` read-write and `/keys`
read-only, and reads `.env` through `env_file`. The `keys`, `cli` and `backup` tool services are
described in [Where the commands run](./operations.md#where-the-commands-run); of those, only `backup`
reads `.env`.

`server` publishes `${HOST}:${PORT}:${PORT}` and has a healthcheck that fetches `/health` from inside the
container every 30 seconds. Compose sets `DATA_DIR`, `STORAGE_DIR` and `SYNCME_KEYS_FILE` to the
container paths; the variables themselves are in
[Docker Compose variables](./configuration.md#docker-compose-variables).

`Settings.HOST` and `Settings.PORT` exist in `SyncMe-Server/app/config.py`, but no code in `app/` reads
them. The listen address comes from the uvicorn command line.

## Where to make common changes

### A new endpoint

1. Add the handler to `SyncMe-Server/app/main.py`. For a workspace route, copy the decorator pattern:
   `dependencies=[Depends(auth.verify_token), Depends(valid_workspace)]`, plus
   `client_name: Annotated[str, Depends(auth.verify_token)]` if you need the name.
2. Run every client-supplied path through `normalize_path` and build disk paths only with
   `storage.get_file_path` (or the other `storage.get_*` helpers), which enforce the workspace boundary.
3. Do not declare a request body as a pydantic parameter. FastAPI would read and validate it before the
   auth dependency runs. Read it with `_read_bounded_json(request, Model)` instead, as the restore
   routes do (`RESTORE_MAX_BODY_BYTES`, 64 KiB).
4. Put blocking `db` or `storage` calls in `asyncio.to_thread` from an `async def`, or write a plain
   `def` handler.
5. If the endpoint changes files, write through `db.upsert_file` / `db.delete_file` (they own the
   revision counter and the transaction), then call `events.broadcaster.broadcast(...)`.
6. Add the route to `WORKSPACE_ROUTE_REQUESTS` in `SyncMe-Server/tests/test_auth.py` and
   `WORKSPACE_ROUTES` in `SyncMe-Server/tests/test_path_security.py`. Both files assert mechanically
   against `app.routes` that every workspace route is covered.
7. Update the table in [REST API](./reference.md#rest-api).

### A new environment setting

1. Add a field with a default to `Settings` in `SyncMe-Server/app/config.py`. It is read from the
   environment and from `.env` in the project root and the current directory; an empty value counts as
   unset (`env_ignore_empty=True`); unknown keys are ignored.
2. Read it as `settings.NAME` at call time (the tests monkeypatch `settings`).
3. Document it in `SyncMe-Server/.env.example` and in
   [Server environment variables](./configuration.md#server-environment-variables).
4. If a container needs it: `server` and `backup` read `.env` through `env_file`; `cli` and `keys` do not.
   A path setting needs a container path or an `environment:` entry in `SyncMe-Server/docker-compose.yml`.
5. Test it in `SyncMe-Server/tests/test_config.py`. If you change `docker-compose.yml`, check
   `SyncMe-Server/tests/test_deploy_files.py`, which parses it.

### A new database column or table

There is no migration framework. `db.init_db` runs `CREATE TABLE IF NOT EXISTS` and
`CREATE INDEX IF NOT EXISTS` on the first `get_conn()` of every thread. It contains no `ALTER TABLE`
and does not use `PRAGMA user_version`.

- A new table or index: add it to `init_db`; it is created in existing databases on the next start.
- A new column on an existing table: changing the `CREATE TABLE` statement only affects new databases.
  Existing ones need an explicit upgrade step in `init_db`, and it must be safe to run on every new
  connection (for example, check the columns first).

Other places a schema change reaches:

- `db.get_state` and `db.get_file_history` return `dict(row)` from `SELECT *`, so a new `files` or
  `file_versions` column appears in the `sync/state` and history responses.
- `db.upsert_file`, `db.delete_file` and `db.index_existing_files` write `files` and `file_versions`
  with explicit column lists.
- `db.REFERENCED_CAS_SQL` decides which CAS objects survive prune and must be in a backup;
  `backup._read_db` runs it against the snapshot. `backup._repair_workspaces` reads `files` and
  `backup._seed_revisions` writes `metadata` directly.
- [SQLite schema](./reference.md#sqlite-schema) documents the tables.

## Tests

The suite is in `SyncMe-Server/tests/`; how to run it is in
[Running the tests](./development.md#running-the-tests).

`SyncMe-Server/tests/conftest.py` has two autouse fixtures: `_install_test_keys` clears
`settings.SYNCME_API_KEY` and installs one key for `testclient` with `keystore.set_keys`;
`_isolated_storage` sets the storage settings to `None` and points `DATA_DIR` at a fresh temp directory.
The `raw_asgi` fixture calls the app with a hand-built ASGI scope, for requests an HTTP client would
refuse to send.

| Area | Test files |
| :--- | :--- |
| Auth and the key store | `test_auth.py`, `test_keystore.py`, `test_keys_cli.py` |
| Input validation and path safety | `test_validation.py`, `test_path_security.py`, `test_hardening_inputs.py` |
| Uploads, limits and request bodies | `test_uploads.py`, `test_restore_body.py` |
| Revisions, conflicts and races | `test_collision_sync.py`, `test_sync_race_conditions.py`, `test_server_fixes.py`, `test_server.py` |
| History, CAS and versioning | `test_versioning_db.py`, `test_versioning_storage.py`, `test_api_history.py`, `test_e2e_history.py` |
| Prune | `test_prune_keep_days.py`, `test_versioning_storage.py` |
| Events and SSE | `test_events_bounds.py`, `test_server_fixes.py`, `test_workspaces.py` |
| Workspaces | `test_workspaces.py` |
| Admin CLI and telemetry | `test_cli.py`, `test_client_state_db.py` |
| Backup and restore | `test_backup.py` |
| Startup (sweep, key directory errors) | `test_startup_checks.py` |
| Settings, Dockerfile and Compose | `test_config.py`, `test_deploy_files.py` |
| Logging | `test_logging.py` |
| Test isolation itself | `test_isolation.py` |
| Server/client API contract | `test_api_integration.py` (imports the client from `SyncMe-Client`) |
