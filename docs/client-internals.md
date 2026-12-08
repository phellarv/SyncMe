# SyncMe-Client internals

This page is for developers who change the client. It maps the modules in `SyncMe-Client/client/`,
shows how they work together at runtime, and lists the files to touch for common changes. For the
sync model itself (reconcile, revisions, SSE, storage), see [How SyncMe works](./reference.md). For
the commands, see [usage](./usage.md).

## Module map

| File | Responsibility |
| :--- | :--- |
| `SyncMe-Client/client/__init__.py` | Package marker, nothing else. |
| `SyncMe-Client/client/cli.py` | Click command group `cli` (entry point `syncme-client = "client.cli:cli"`). Builds engines from the config, runs them, maps a rejected key to exit code 78. |
| `SyncMe-Client/client/config.py` | Pydantic models (`ServerConfig`, `DirectoryConfig`, `FileConfig`, `ClientConfig`), `load_config()` with environment overrides, server config checks, default config file, `targets` output. |
| `SyncMe-Client/client/base_engine.py` | `BaseEngine`: everything the two engines share (per-entry download/upload/delete logic, conflict handling, the SSE and poll loops; the watch loop is abstract). Also `get_file_sha256()` and `prepare_upload_payload()`. |
| `SyncMe-Client/client/engine.py` | `SyncEngine`: one `[[directories]]` workspace, a whole directory tree. |
| `SyncMe-Client/client/file_engine.py` | `FileGroupEngine`: one `[[files]]` workspace, a set of single files from anywhere on disk. |
| `SyncMe-Client/client/api.py` | `APIClient`: async `httpx` client for one workspace; REST calls and the SSE stream. |
| `SyncMe-Client/client/db.py` | `LocalDB`: the local SQLite state (files, metadata, conflicts). |
| `SyncMe-Client/client/watcher.py` | `Watcher` and `SyncEventHandler`: watchdog observer, turns filesystem events into debounced batches on the asyncio loop. |
| `SyncMe-Client/client/ignore.py` | `.smignore` and `exceptions` matching (`is_ignored()`, `IgnoreParser`, `DEFAULT_IGNORES`). |
| `SyncMe-Client/client/pathsafe.py` | `safe_join()` for server-supplied paths, `atomic_copy_file()` for symlink-safe atomic replacements, `UnsafePathError`, `sha256_matches()`. |
| `SyncMe-Client/client/conflicts.py` | `ConflictResolver` used by `conflicts resolve`, and `format_inline_diff()` for its diff. |
| `SyncMe-Client/client/notifications.py` | `handle_conflict_notification()`: `notify-send` with actions, Meld, `_safe()` for notification text. |
| `SyncMe-Client/client/archive.py` | Local archive copies: `archive_file()`, `list_archive()`, `restore_file()`. |
| `SyncMe-Client/client/errors.py` | `EXIT_AUTH` (78), `is_auth_error()`, `describe_stream_error()`. |

## Runtime flow

```
syncme-client <command>
  -> client.cli                      import runs settings = load_config() in client/config.py
  -> _require_server_config()        check_server_config(): api_key, url, client_id
  -> _get_engines(directory)         one (d_conf, engine) pair per workspace
       [[directories]] -> LocalDB(<local_path>/.syncme/local_state.db) + APIClient + SyncEngine
       [[files]]       -> LocalDB(~/.local/share/SyncMe/state/<workspace>.db) + APIClient + FileGroupEngine
  -> _run_guarded(coro)              asyncio.run(); a 401 ends with exit code 78
       run:  BaseEngine.run() for every engine, via gather_cancel_on_error()
       sync: engine.reconcile()
       init: engine.initial_sync(conflict_callback)
```

- The config is loaded once, at import time: `settings = load_config()` at the bottom of
  `SyncMe-Client/client/config.py`. `cli.py` imports `settings` and reads it everywhere, except `targets`, which
  calls `load_config()` again. Tests replace it with `monkeypatch.setattr(cli_module, "settings", cfg)`.
- Every engine gets its own `APIClient` (one workspace id each) and its own `LocalDB`.
- For a file group, `_get_engines()` builds a small `DummyConf` stand-in (name, `conflict_strategy`
  of the first file, `local_path` = the central state directory), so the commands can treat both
  kinds of pairs the same way.

`BaseEngine.run()` calls `reconcile()` once, then runs three coroutines with `gather_cancel_on_error()` (cancelling sibling tasks on failure and cancelling/awaiting `self._tasks` in `finally`):

| Loop | Trigger | Code |
| :--- | :--- | :--- |
| `_watch_loop()` | A batch of filesystem events from `Watcher.get_batches()` | Engine-specific |
| `_sse_loop()` | The synthetic `{"event": "connected"}` item from `APIClient.listen_events()`, then every event | `BaseEngine` |
| `_poll_loop()` | Every `poll_interval_seconds`; returns at once if the interval is `0` or less | `BaseEngine` |

All three call `_reconcile_safely()`, which calls `reconcile()` and logs any exception except an
auth error. `reconcile()`, `initial_sync()` and the conflict callback (for `local` and `meld`, the
choices that upload) all take the engine's
`asyncio.Lock` (`self._lock`), so passes never overlap within one workspace. The loop timings are
described in [How SyncMe works](./reference.md#architecture).

### Watcher

watchdog calls `SyncEventHandler` on its own thread. The handler drops ignored paths and (unless
`replace_symlinks`) symlinks, splits a move into `deleted` + `modified`, and for a moved directory
emits `modified` for every file inside it. `Watcher._on_event()` stores the event in a set under a
`threading.Lock` and hands it to the asyncio loop with `call_soon_threadsafe()`. Events that arrive
before the loop is attached stay in the set and are flushed by `get_batches()`.

`get_batches()` waits for the first event, then keeps collecting until no new event arrives for
`debounce_seconds`, with a cap of `max(debounce_seconds * 5, 2.0)` seconds per batch. `SyncEngine`
only uses the batch as a trigger: `reconcile()` rescans, so the event contents do not matter.
`FileGroupEngine` only looks at the batch to decide whether it touches a configured file.

### Directory engine and file group engine

Both subclass `BaseEngine` and implement `reconcile()`, `initial_sync()`, `_watch_loop()` and
`archive_local_file()`.

| | `SyncEngine` (`SyncMe-Client/client/engine.py`) | `FileGroupEngine` (`SyncMe-Client/client/file_engine.py`) |
| :--- | :--- | :--- |
| Config | One `DirectoryConfig` | All `FileConfig` entries with the same `workspace` |
| Server path to local path | `safe_join(self.sync_dir, path)` | Looked up by `remote_path` in the config (`_get_f_conf()`); other server paths are skipped |
| Ignore rules | `.smignore`, `exceptions`, built-in list | Not applied to the reconcile pass |
| Local changes | `os.walk()` of `sync_dir` (skips `.syncme` and ignored directories); paths NFC-normalized | Each configured `local_path` |
| Local deletions | Mass-deletion guard, see [How SyncMe works](./reference.md#architecture) | Per file, no guard |
| Watching | One recursive `Watcher` on `sync_dir` | One non-recursive `Watcher` per parent directory; a batch only triggers a reconcile if it touches a configured file |
| Archive location | `archive_file(self.sync_dir, rel_path)` | `archive_file(full_path.parent, full_path.name)` |
| Log label | `sync_dir.name` | `workspace_id` |

`FileGroupEngine.__init__` raises `ConfigError` for a duplicate `remote_path`, the same check that
`ClientConfig.validate_no_collisions` does at load time.

### What `BaseEngine` shares

| Method | Does |
| :--- | :--- |
| `_reconcile_remote_entry()` | Apply one server entry: skip if the local row is as new, fast-forward if content already matches, otherwise download; decides whether the local file is a conflict. Returns `True` for a retryable skip. |
| `apply_server_deletion()` | Delete locally only if the file is a tracked, unchanged regular file (skips symlinks, directories and FIFOs with a warning); archive it first. |
| `_upload_local_file_if_changed()` | Compare mtime/size with the row, hash, upload with `If-Match`; handles `409` (see below). |
| `_delete_remote_file()` | Send a local deletion; `404` drops the row, `409` is left alone. |
| `_initial_sync_entry()` | One path of `init`: upload, download, unchanged, or the user's conflict choice (`s`, `l`, `b`). |
| `write_downloaded_file()`, `_stream_downloaded_file()`, `_finalize_downloaded_tmp()` | Atomic write via a `.syncme-tmp-*` file, keep the file mode (or apply the umask), re-check for a local change just before the rename. |
| `finalize_server_revision()` | Store `latest_revision` only if there were no retryable skips. |
| `record_and_spawn_conflict()` | Record the conflict and start the notification task. |
| `_sse_loop()`, `_poll_loop()`, `_reconcile_safely()`, `run()` | The loops. |

Files larger than `STREAM_THRESHOLD` (64 KiB, `SyncMe-Client/client/api.py`) — as well as downloads
without a known `size` (such as `409 revision_mismatch` responses) when using a real `APIClient` — are
streamed via `download_file_to_path()`; uploads larger than `STREAM_THRESHOLD` are passed as a `Path`
and streamed in 64 KiB chunks. Smaller known-size files go through memory.

## Local state

`LocalDB` (`SyncMe-Client/client/db.py`) opens one SQLite file per workspace with `journal_mode=WAL` and
`busy_timeout=5000`, and creates its tables on open. The file locations and the table layout are in
[How SyncMe works](./reference.md#sqlite-schema). Points that matter when you change it:

- There is no migration code: `_init_db()` only runs `CREATE TABLE IF NOT EXISTS` and
  `CREATE INDEX IF NOT EXISTS`. A new column on an existing table needs its own migration step.
- `metadata` holds `last_server_revision` (the `since_revision` for the next `GET .../sync/state`)
  and `initialized` (set by `initial_sync()`; `reconcile()` raises `RuntimeError` without it).
- `idx_conflicts_pending_uniq` allows one pending conflict per `(workspace, rel_path)`.
  `record_conflict()` updates that row instead of adding one, and archives the previous `.conflict`
  file if it is a different file.
- `get_pending_conflicts()` only returns rows whose `conflict_file` still exists;
  `prune_missing_conflicts()` (called at the start of every reconcile) marks the others `dismissed`.

## Path safety and ignore rules

`safe_join(root, rel)` in `SyncMe-Client/client/pathsafe.py` is the only way a server path becomes a local path in
`SyncEngine` and in `archive.restore_file()`. It raises `UnsafePathError` for an empty path, a NUL
byte, Unicode control (`Cc`) or format/bidi (`Cf`) characters, a backslash, a leading `/`, an empty, `.` or `..` component, or a path whose real parent
directory is outside the real root (which also rejects symlinked parents). `SyncEngine.reconcile()`
and `initial_sync()` log and skip such entries. `sha256_matches()` treats a missing expected hash as
a match.

`SyncMe-Client/client/ignore.py`:

- `DEFAULT_IGNORES` is compiled once into `DEFAULT_SPEC`, which `IgnoreParser.is_ignored()` checks
  before any user pattern, so a user pattern cannot un-ignore it.
- `IgnoreParser` builds `pathspec` `PathSpec`s (`gitignore` style) from `<sync_dir>/.smignore` and
  the directory's `exceptions` in `_process_line()`: one for normal patterns, and a separate
  `case_spec` for `(?i)` patterns, which are lowercased and matched against the lowercased path.
- `is_ignored()` caches one parser per `(sync_dir, extra_patterns)` and rebuilds it when the
  `.smignore` signature (`st_mtime_ns`, `st_size`, `st_ino`) changes. It is called for every
  directory and file in every pass, so keep it cheap.

The user-facing syntax is in [Configuration](./configuration.md#ignoring-files-smignore-and-exceptions).

## Conflicts, archive and notifications

### Detection

1. `_reconcile_remote_entry()` sets `is_conflict` when the tracked local file changed since the last
   sync (mtime or size differ and the hash differs), or when an untracked local file has different
   content. If the local content already equals the server's SHA-256, the row is fast-forwarded
   instead.
2. The download goes to a temp file. `_finalize_downloaded_tmp()` checks once more whether the local
   file changed (newer mtime or different hash) and, if so, also treats it as a conflict.
3. `rename_to_conflict()` moves the local file to the name from `generate_conflict_path()`, and the
   download is renamed into place.
4. `record_and_spawn_conflict()` calls `db.record_conflict()` and starts
   `handle_conflict_notification()` as an `asyncio` task kept in `self._tasks`.

An upload can also find a conflict. `_upload_local_file_if_changed()` handles `409` by the
`X-SyncMe-Conflict-Reason` header: `deleted` or `missing` retries the upload once with
`expected_revision=0` (only if the first attempt sent a non-zero revision); `revision_mismatch`
calls `_reconcile_remote_entry()` at once with the revision and SHA-256 from the response headers
(if `X-SyncMe-Current-Revision` is a number above 0), which downloads the server version and makes the
local copy a conflict (unless the local content already matches the server's). The headers are described in
[How SyncMe works](./reference.md#revisions-and-optimistic-concurrency).

During `init`, choice `b` renames and records the conflict but does not send a notification.

### Resolution: two code paths

| Path | Where | Upload |
| :--- | :--- | :--- |
| Desktop notification | `SyncMe-Client/client/notifications.py` runs `notify-send -A ...` and Meld; on a choice it calls the `_on_conflict_resolved` callback built in `BaseEngine.record_and_spawn_conflict()` | The callback, under the engine lock, with `expected_revision` from the local row |
| `syncme-client conflicts resolve` | `ConflictResolver.resolve_conflict()` in `SyncMe-Client/client/conflicts.py` | `ConflictResolver._upload_with_expected_rev()` |

A change to how conflicts are resolved has to be made in both. In the notification path the callback
runs before the `.conflict` file is deleted; if it raises, the error is printed and the `.conflict`
file stays. `_safe()` cleans the file name, workspace and path before they go into the notification
title and body (each run of control, format and separator characters becomes one space, then a
120-character limit, then markup escaped).

### Archive

`archive_file(sync_dir, rel_path)` copies a file to `<sync_dir>/.syncme/archive/` before the client
removes or replaces it. It is called from:

- `apply_server_deletion()` (via `archive_local_file()`), before a server deletion removes an
  unchanged local file,
- `_initial_sync_entry()` (via `archive_local_file()`), when `init` resolves a conflict with "server wins",
- `LocalDB.record_conflict()`, for the previous `.conflict` file of a path.

Naming, listing and restoring are covered in [usage](./usage.md#archive).

## Errors and exit codes

`SyncMe-Client/client/errors.py` defines no exception classes. The pieces that decide how the client fails:

| Item | Where | Effect |
| :--- | :--- | :--- |
| `ConfigError` | `SyncMe-Client/client/config.py` | Raised by `ClientConfig.validate_no_collisions`, `check_server_config()` and `FileGroupEngine.__init__`. The field validators on `DirectoryConfig` raise `ValueError`, which pydantic turns into a `ValidationError`. `_require_server_config()` and `targets` print a `ConfigError` and exit 1. |
| `UnsafePathError` (a `ValueError`) | `SyncMe-Client/client/pathsafe.py` | Logged and skipped during reconcile. `archive restore` does not catch it, so there it ends the command. |
| `is_auth_error(exc)` | `SyncMe-Client/client/errors.py` | `True` only for an `httpx.HTTPStatusError` with status 401. Every catch-all in the engines re-raises it, so it reaches `_run_guarded()`, which exits with `EXIT_AUTH` (78). A 403 is an ordinary HTTP error. |
| `describe_stream_error(exc)` | `SyncMe-Client/client/errors.py` | Short, log-safe text for a broken event stream: type, plus status and URL path for an HTTP error. |
| Not initialized | `check_initialized()` in `cli.py` | Exit 1. |

`init`, `run`, `sync`, `conflicts resolve`, `history` and `restore` all run through `_run_guarded()`,
so an HTTP 401 exits with `78` (`EXIT_AUTH`). `sync` checks that every matched workspace is
initialized before syncing any of them. `status`, `targets`, `archive` and `conflicts list`/`count`
do not call `_require_server_config()`. The full table is in [usage](./usage.md#exit-codes).

When you add an `except Exception` anywhere on a path that talks to the server, keep the
`if is_auth_error(e): raise` line in it.

## Retry and reconnect

Three levels:

1. **Per request** (`APIClient`): `get_state()`, `download_file()`, `download_file_to_path()`,
   `upload_file()` and `delete_file()` try 3 times, sleeping 1 s and then 2 s, but only on
   `httpx.TimeoutException`, `TransportError` or `NetworkError`. An HTTP status error is raised at
   once. `get_history()`, `get_history_revision()`, `restore_history()` and `listen_events()` do not
   retry. Timeouts: connect and pool 15 s, read and write `request_timeout` (default 300 s); the
   event stream uses a 60 s read timeout.
2. **Per entry** (`BaseEngine`): a server entry that failed for a retryable reason (network or HTTP
   error, hash mismatch, any other exception except an auth error) counts as a retryable skip, and
   `finalize_server_revision()` then keeps the old `last_server_revision`, so the next pass fetches
   it again. Unsafe or malformed entries are not counted. `initial_sync()` only stores the revision
   if `summary["failed"] == 0`.
3. **Per loop**: `_reconcile_safely()` keeps the watch, SSE and poll loops alive after a failed pass.
   `_sse_loop()` reconnects with exponential backoff; the knobs are the `BaseEngine` attributes
   `sse_initial_delay` (1.0), `sse_max_delay` (60.0), `sse_healthy_seconds` (30.0) and `sse_clock`
   (`time.monotonic`, replaced in tests). The behaviour is described in
   [How SyncMe works](./reference.md#server-sent-events).

## Where to make common changes

### Add a CLI command

- `SyncMe-Client/client/cli.py`: add a function with `@cli.command()` (or under the `archive` or
  `conflicts` group). Follow the existing commands:
  - call `_require_server_config()` first if the command talks to the server,
  - get the engines with `_get_engines(directory)` and print
    `Directory '<name>' not found in config.` when the list is empty,
  - run async code through `_run_guarded()` so a 401 exits with 78,
  - close `engine.api` (and `engine.db` if you opened it) in a `finally`.
- No change to `pyproject.toml` is needed: the entry point is the `cli` group.
- Docs: `docs/usage.md` (the command and, if it can exit non-zero, the exit code table).
- Tests: a `SyncMe-Client/tests/test_cli_*.py` file using Click's `CliRunner`. Either patch
  `client.cli._get_engines` and `client.cli._require_server_config` (as in
  `SyncMe-Client/tests/test_cli_history.py`) or replace `settings` in `client.cli` (as in
  `SyncMe-Client/tests/test_server_config.py`).

### Add a config key

- `SyncMe-Client/client/config.py`:
  - the field on `ServerConfig`, `DirectoryConfig` or `FileConfig` (with a pydantic validator if it
    needs checking),
  - for `[server]`: a property on `ClientConfig` if the CLI reads it that way (`REQUEST_TIMEOUT`
    and friends), and the template in `save_default_config()` if new configs should show it,
  - for a target key: `targets_to_toml()`, so `targets --toml` round-trips it,
  - an environment override in `load_config()`, only if one is wanted.
- `SyncMe-Client/client/cli.py`: pass the value to the engine or `APIClient` in `_get_engines()`;
  for file groups also look at `DummyConf`; add it to the plain `targets` output.
- The engine constructor in `SyncMe-Client/client/engine.py` or `SyncMe-Client/client/file_engine.py` (file groups receive the
  `ServerConfig` and the `FileConfig` list directly).
- Docs: `docs/configuration.md`.
- Tests: `SyncMe-Client/tests/test_config.py`, `SyncMe-Client/tests/test_cli_targets.py`.

### Add an API call

- Server: the route in `SyncMe-Server/app/main.py` (all workspace routes are under
  `/api/v1/workspaces/{workspace_id}/` with `auth.verify_token` and `valid_workspace`).
- Client: a method on `APIClient` in `SyncMe-Client/client/api.py`, using `self.client` (it already
  carries `Authorization` and `X-Client-ID`) and calling `raise_for_status()`. Copy the 3-attempt
  loop only if the call is safe to repeat.
- Callers must let a 401 through (`is_auth_error`), see [Errors and exit codes](#errors-and-exit-codes).
- Docs: the endpoint table in [How SyncMe works](./reference.md#rest-api).
- Tests: patch `api.client.<method>` with `AsyncMock`, as in `SyncMe-Client/tests/test_api_client_history.py`.

## Tests

All files are in `SyncMe-Client/tests/`. How to run them is in
[Development](./development.md#running-the-tests).

| Area | Test files |
| :--- | :--- |
| Directory engine reconcile | `test_engine.py`, `test_engine_retry.py`, `test_engine_untracked_files.py`, `test_engine_download_safety.py`, `test_engine_path_security.py`, `test_sync_race_conditions.py`, `test_collision_sync.py`, `test_client_fixes.py` |
| Shared engine logic | `test_base_engine.py`, `test_stream_transfers.py`, `test_symlinks.py` |
| File group engine | `test_single_file_sync.py`, `test_file_engine_download_safety.py`, `test_file_watch_scope.py` |
| `init` and initial sync | `test_init.py`, `test_init_apply_all.py` |
| Loops, SSE, retries | `test_sse_reconnect.py`, `test_loop_resilience.py`, `test_retry_and_timeout.py`, `test_auth_errors.py` |
| API client | `test_api_client_history.py` |
| CLI | `test_cli_history.py`, `test_cli_targets.py`, `test_e2e_multidir.py` |
| Config | `test_config.py`, `test_server_config.py`, `test_hardening_misc.py` (also notification escaping) |
| Local state | `test_db.py` |
| Watcher and ignore | `test_watcher.py`, `test_ignore.py`, `test_ignore_cache.py` |
| Conflicts, notifications, archive | `test_conflicts.py`, `test_notifications.py`, `test_notifications_safe.py`, `test_no_real_notifications.py`, `test_archive.py` |
| Path safety | `test_pathsafe.py` |

`SyncMe-Client/tests/conftest.py` has an autouse fixture that replaces `handle_conflict_notification` in
`client.engine` and `client.file_engine`, so no test starts a real `notify-send`.
`record_and_spawn_conflict()` looks the function up in the engine's own module
(`sys.modules[self.__module__]`), so a new engine module needs the same patch there.
