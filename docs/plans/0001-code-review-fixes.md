---
id: "0001"
title: "Fix verified code review and security findings across client, server, and scripts"
status: done
created: 2026-12-07
---

# Plan 0001: Fix verified code review and security findings across client, server, and scripts

## Goal

Fix all verified Critical, High, and concrete Medium bugs, security issues, resource leaks, and test-suite gaps identified in a full code and security review of `SyncMe-Client`, `SyncMe-Server`, and root `scripts/`. This resolves a critical data-corruption bug in CLI conflict resolution, eliminates CAS durability and backup-restore failure modes, hardens symlink/terminal/input handling, and closes missing auth/security test coverage.

## Context

SyncMe consists of the root repository (`SyncMe`) and two git submodules (`SyncMe-Client` and `SyncMe-Server`); see [docs/architecture/overview.md](../architecture/overview.md) (Components, Data flow, Commands, Testing, Risks).

- **Client (`SyncMe-Client/client/`):** `conflicts.py`, `api.py`, `base_engine.py`, `engine.py`, `file_engine.py`, `notifications.py`, `cli.py`, `archive.py`, `pathsafe.py`, `config.py`, `watcher.py`, plus `systemd/syncme-client.service` and `tests/`.
- **Server (`SyncMe-Server/app/`):** `storage.py`, `backup.py`, `main.py`, `auth.py`, `cli.py`, `validation.py`, `db.py`, plus `tests/`.
- **Root (`SyncMe/`):** `scripts/sync_to_github.sh`, `scripts/publish_wiki.sh`, `.github/workflows/verify-submodules.yml`.
- **Multi-repo constraint:** Changes inside `SyncMe-Client` and `SyncMe-Server` live in their own git submodules. Implementer should make changes inside each submodule (and run each submodule's `pytest` suite) as well as root script tests.

## Non-goals

- Adding per-client workspace authorization (ACLs) in `keys.toml` — this is a new feature/schema change and belongs in a separate plan.
- Adding a SQLite schema migration framework (`PRAGMA user_version`) or moving `store_cas_object` outside `BEGIN IMMEDIATE` in `put_file`.
- Removing import-time `settings = load_config()` in `SyncMe-Client/client/config.py` (touches many CLI/test fixtures; separate refactor).
- Changing `KeyStore._reload_if_changed()` to fail closed on invalid `keys.toml` edits (documented intentional availability behavior in `docs/server-internals.md`).
- Adding new CI pytest/lint jobs, pinning `Dockerfile` base-image digests, or modifying `docs/` (documentation updates happen in `hybrid doc 0001`).

## Approach

Address findings in three clean, independently testable batches:

1. **Client correctness & safety (`SyncMe-Client`):**
   - Fix `ConflictResolver.resolve_conflict` to pass `Path(...)` (instead of `str`) to `APIClient.upload_file`, which checks `isinstance(content, Path)` to stream file bytes instead of sending the path string as the body.
   - Replace direct `shutil.copy2(..., dest)` overwrites in conflict resolution and archive restore with symlink-checked atomic writes (`temp file + os.replace`).
   - Guard `BaseEngine.apply_server_deletion` against local directories, FIFOs, and symlinks; remove the duplicate unlocked `shutil.copy2` in `notifications.py` when `on_resolve` is provided; ensure structured task cancellation and `APIClient` cleanup on failure; fix `initial_sync` 409/OSError handling, unknown-size streaming on 409 `revision_mismatch`, and `[b]oth` permission preservation.
   - Sanitize terminal output via `sanitize_terminal_text()`, enforce `Cc`/`Cf` rejection in `pathsafe.safe_join`, re-check `sync_dir.is_dir()` before deletions, and NFC-normalize watcher/`_find_file_in_engines` paths.
2. **Server durability, backup & security (`SyncMe-Server`):**
   - Flush before `os.fsync()` and wrap the entire temp-file write/replace in `try...except` inside `storage.store_cas_object`.
   - Harden `backup.py`: guard `_repair_workspaces` against regular-file ancestors before `mkdir`, stage `_verify` DB copies outside the 64 MiB `/tmp` tmpfs (e.g. `archive.parent` when writable) and bound `manifest.json` reads, use `parents=True` for `--include-keys` restore, and run `apply_retention` while holding `maint_lock`.
   - Fix `lifespan` `state_lock` fd leak on startup error, avoid concurrent worker-thread access to `tmp` on cancelled uploads in `put_file`, align DB `mtime` with on-disk `st_mtime`, move `store_cas_object` inside `commit_file` and pass `on_noop` for `restore_archive`/`restore_history`, and guard `archive_file` against directory/collision errors.
   - Harden input/telemetry/DB: clamp `since_revision` in `get_state`, validate `X-Forwarded-For` with `ipaddress.ip_address()`, escape `cmd_client_status` output, warn on `KeyFileError` in `cli.load_all_clients`, reject `Cc`/`Cf` chars in `validation.normalize_path`, use `lstat()` in `_prune_storage_locked`, and fix `db.py` tombstone `NULL`, symlink skipping, `LIKE` escaping, and read-only `get_referenced_cas_hashes`.
   - Fix broken/stale server tests (`test_path_security.py`, `test_auth.py`, `test_api_history.py`, `test_e2e_history.py`, `test_api_integration.py`, `conftest.py`).
3. **Root scripts & workflow hardening (`SyncMe`):**
   - Remove silent `|| true` in `scripts/sync_to_github.sh`, use a safe single-quoted `trap` in `scripts/publish_wiki.sh`, and pin `actions/checkout` by SHA in `.github/workflows/verify-submodules.yml`.

## Steps

### SyncMe-Client

- [x] 1. **Fix Critical `ConflictResolver` upload corruption & symlink-safe copy** in `SyncMe-Client/client/conflicts.py`:
  - In `ConflictResolver.resolve_conflict` (`action == 'local'` and `action == 'meld'`), pass `Path(conflict_file)` and `Path(server_file)` to `_upload_with_expected_rev` (and update type annotations).
  - Replace `shutil.copy2(conflict_file, server_file)` with a helper that refuses symlink targets (unless allowed) and writes atomically via a temp file + `os.replace`.
  - Update `SyncMe-Client/tests/test_conflicts.py` assertions and add an integration test using real `APIClient` + `httpx.MockTransport` proving the PUT request body contains file bytes, not the path string.

- [x] 2. **Fix `BaseEngine.apply_server_deletion` directory/symlink handling** in `SyncMe-Client/client/base_engine.py`:
  - If `not full_path.exists() and not full_path.is_symlink()`, delete the DB row and return.
  - If `full_path.is_symlink()` or `not full_path.is_file()` (e.g. directory or FIFO), log a warning and return without hashing, archiving, or unlinking.
  - Add unit tests in `SyncMe-Client/tests/test_base_engine.py` covering a local directory and a local symlink at a server-deleted path.

- [x] 3. **Fix duplicate unlocked copy in desktop conflict notifications** in `SyncMe-Client/client/notifications.py` and `SyncMe-Client/client/base_engine.py`:
  - In `handle_conflict_notification` (`action == "local"`), only copy `conflict_file` to `server_file` when `on_resolve is None`; when `on_resolve` is provided, `_on_conflict_resolved` owns the copy under `self._lock`.
  - In `BaseEngine.record_and_spawn_conflict` (`_on_conflict_resolved`), replace `shutil.copy2(upload_source, target_path)` with symlink-safe atomic replacement before `stat()` and `db.upsert_file()`.
  - Add a test in `SyncMe-Client/tests/test_notifications.py` verifying `server_file` is not overwritten a second time after `on_resolve` completes.

- [x] 4. **Fix task cancellation, `self._tasks` cleanup, and `APIClient` leaks** in `SyncMe-Client/client/base_engine.py`, `SyncMe-Client/client/file_engine.py`, and `SyncMe-Client/client/cli.py`:
  - In `BaseEngine.run()`, `FileGroupEngine._watch_loop()`, and `cli.py` `_run_all()`, cancel and await sibling tasks when any task fails, and cancel/await `self._tasks` in `BaseEngine.run()`'s `finally` block.
  - In `cli.py` `sync`, run `check_initialized` for all matched engines up front (like `run`); in `init` and `sync`, ensure remaining `APIClient` instances (not just `LocalDB`) are closed if an earlier engine exits or fails.
  - Add regression tests in `SyncMe-Client/tests/test_loop_resilience.py` and `SyncMe-Client/tests/test_cli_exit_codes_and_leaks.py`.

- [x] 5. **Fix `initial_sync` 409 handling, `FileGroupEngine` unreadable-file crash, 409 streaming, and `[b]oth` mode preservation** in `SyncMe-Client/client/base_engine.py` and `SyncMe-Client/client/file_engine.py`:
  - In `BaseEngine._initial_sync_entry`, log a warning and increment `summary["failed"] += 1` on HTTP `409` (and on unrecognized conflict choices) instead of silently ignoring them.
  - In `FileGroupEngine.initial_sync`, move `get_file_sha256(full_path)` inside the `try...except (FileNotFoundError, OSError)` block.
  - In `BaseEngine._upload_local_file_if_changed`, log a warning on unhandled `409` responses.
  - In `BaseEngine._should_stream_download`, also return `True` when `isinstance(self.api, APIClient)` and `size is None` so `409 revision_mismatch` downloads stream instead of buffering up to 256 MiB in RAM.
  - In `BaseEngine._download_for_initial_sync`, capture `old_mode` before `before_replace()` and apply it in `_atomic_write_bytes`.
  - Add unit tests covering each case in `SyncMe-Client/tests/test_init.py`, `SyncMe-Client/tests/test_single_file_sync.py`, and `SyncMe-Client/tests/test_base_engine.py`.

- [x] 6. **Harden client archive restore, path safety, terminal output, config validation, watcher, and systemd unit**:
  - `SyncMe-Client/client/archive.py` (`restore_file`): reject leading `/` or `\` with `UnsafePathError`, require `archive_path.is_file()` and `not archive_path.is_symlink()`, refuse `target_path.is_symlink()`, and restore atomically via temp file + `os.replace`.
  - `SyncMe-Client/client/pathsafe.py` (`safe_join`): reject Unicode control (`Cc`) and format/bidi (`Cf`) characters.
  - `SyncMe-Client/client/cli.py`: pass displayed paths/workspaces through `sanitize_terminal_text()` in `init`, `archive list`/`restore`, and `conflicts list`/`resolve`; in `_find_file_in_engines` step 2, NFC-normalize `resolved_path` and reject `"."`.
  - `SyncMe-Client/client/engine.py`: re-check `self.sync_dir.is_dir()` after `_scan_local_tree()` before running deletions, and wrap `self.watcher.start()` in `try...finally: self.watcher.stop()`.
  - `SyncMe-Client/client/config.py`: validate `FileConfig.remote_path` (reject empty, `..`, `\`, `\x00`) and finite positive `debounce_seconds` / `request_timeout` and non-negative `poll_interval_seconds`.
  - `SyncMe-Client/client/watcher.py` & `file_engine.py`: NFC-normalize paths and `os.sep` in `SyncEventHandler._get_rel_path` and `FileGroupEngine._watch_loop`.
  - `SyncMe-Client/systemd/syncme-client.service`: add `NoNewPrivileges=yes` and `PrivateTmp=yes`.
  - Add/update tests in `test_archive.py`, `test_pathsafe.py`, `test_config.py`, `test_watcher.py`, `test_engine.py`, and `test_conflicts.py`.

### SyncMe-Server

- [x] 7. **Fix CAS durability and temp-file leak** in `SyncMe-Server/app/storage.py`:
  - In `store_cas_object`, call `tmp.flush()` before `os.fsync(tmp.fileno())` inside the `with` block, and wrap the write/fsync/replace sequence in a single `try...except` that unlinks `tmp_target` on any error.
  - Add a unit test in `SyncMe-Server/tests/test_versioning_storage.py` verifying no `cas.*` temp file remains when copying from a missing/failing source.

- [x] 8. **Fix backup verification, restore ancestor clash, `--include-keys` parent dir, and retention lock** in `SyncMe-Server/app/backup.py`:
  - In `_repair_workspaces`, check ancestor components under `workspaces / ws` before `target.parent.mkdir(...)`; if an ancestor is a regular file or symlink, log a warning and skip.
  - In `_verify`, stage the temporary `server_state.db` copy in a writable directory next to the archive when available (falling back to default temp dir) so DBs > 64 MiB do not fail on Docker Compose's 64 MiB `/tmp` tmpfs, and bound `manifest.json` reads (e.g. 1 MiB max).
  - In `_restore_locked`, use `root.mkdir(mode=0o700, parents=True)`.
  - In `create_backup`, call `apply_retention(dest, keep, protect=final)` before closing `maint_lock`.
  - Add tests in `SyncMe-Server/tests/test_backup.py` for ancestor-file clash during restore, `--include-keys` restore when parent dir does not exist, and oversized `manifest.json` rejection.

- [x] 9. **Fix `lifespan` lock leak, upload cancellation thread race, DB `mtime` alignment, restore no-op SSE/orphan CAS, and `archive_file` collisions** in `SyncMe-Server/app/main.py` and `SyncMe-Server/app/storage.py`:
  - In `main.py` `lifespan`, wrap startup steps after `db.lock_server_state` in `try...finally: os.close(state_lock)`.
  - In `main.py` `put_file`, track any active `_write_chunk`/`_finish_tmp` `to_thread` task and await/shield it before running `_unlink_tmp` in `finally`.
  - In `main.py` `put_file` and `storage.py` `_commit_restored_file`, record `os.stat(tmp).st_mtime` (or set `os.utime` to the recorded timestamp before `os.replace`) so DB `mtime` matches disk `st_mtime`.
  - In `storage.py` `_commit_restored_file`, move `store_cas_object` inside `commit_file` (`before_commit`) so 409 conflicts leave no orphan CAS objects, and wire `on_noop` through `restore_archive` and `restore_history` in `main.py` so no-op restores do not broadcast `file_updated`.
  - In `storage.py` `archive_file`, check `file_path.is_file()` (not `exists()`) and handle `(FileExistsError, NotADirectoryError)` on colliding archive parent paths.
  - Add tests in `SyncMe-Server/tests/test_uploads.py`, `test_api_history.py`, and `test_server_fixes.py`.

- [x] 10. **Harden server input validation, telemetry, CLI, pruning, and SQLite queries** in `SyncMe-Server/app/`:
  - `main.py` (`get_state`): clamp recorded revision to `min(since_revision, latest_revision)` in `record_client_activity`.
  - `auth.py` (`_source_ip`): validate `X-Forwarded-For` with `ipaddress.ip_address()`, falling back to `request.client.host` if invalid.
  - `cli.py`: apply `_clean_cell()` to `last_ip` and `created_date` in `cmd_client_status`, and log a warning (instead of silent `pass`) on `KeyFileError` in `load_all_clients`.
  - `validation.py` (`normalize_path`): reject Unicode control (`Cc`) and format/bidi (`Cf`) characters.
  - `storage.py` (`_prune_storage_locked`): use `lstat()` + `stat.S_ISREG` instead of `is_file()`/`stat()`, and prune empty archive directories bottom-up.
  - `db.py`: use `NULL` (not `''`) for offline deletion tombstones in `index_existing_files`, skip `p.is_symlink()`, escape `_` in `LIKE 'current\_revision:%' ESCAPE '\'` (also in `backup.py`), and remove `BEGIN IMMEDIATE` from read-only `get_referenced_cas_hashes`.
  - Add tests in `test_auth.py`, `test_cli.py`, `test_validation.py`, `test_prune_keep_days.py`, and `test_versioning_db.py`.

- [x] 11. **Fix server test-suite bugs and missing route coverage** in `SyncMe-Server/tests/`:
  - Fix the wrong `get_history_revision` route in `test_path_security.py:137` (`/revisions/1/a.txt`) and add `GET .../files` to `WORKSPACE_ROUTES`.
  - Add `GET .../files`, `GET .../history/{path}`, `GET .../revisions/{revision}/{path}`, and `POST .../history/{path}/restore` to `test_every_workspace_route_requires_a_valid_key` in `test_auth.py`.
  - Clean up stale `keys.txt` / `keys._keys_cache` / un-monkeypatched `settings.SYNCME_KEYS_FILE` mutations in `test_api_history.py`, `test_e2e_history.py`, and `test_api_integration.py`, and reset `SYNCME_KEYS_FILE` in `conftest.py` `_isolated_storage`.

### Root Repository (`scripts/` & CI)

- [x] 12. **Harden root maintenance scripts and workflow**:
  - `scripts/sync_to_github.sh:216`: remove silent `|| true` on `git rm`; check whether paths exist in the index before removing, and fail if removal errors.
  - `scripts/publish_wiki.sh:58`: replace double-quoted `trap "rm -rf '$tmp'" EXIT` with a single-quoted cleanup handler.
  - `.github/workflows/verify-submodules.yml:20`: pin `actions/checkout` by commit SHA (matching `.gitea/workflows/publish-wiki.yml`).
  - Verify with `scripts/test_sync_to_github.py`, `scripts/test_publish_wiki.py`, and `scripts/test_build_wiki.py`.

## Acceptance criteria

- [x] `cd SyncMe-Client && uv run --extra dev pytest` exits `0` with all existing and new tests passing.
- [x] `cd SyncMe-Server && uv run --extra dev pytest` exits `0` with all existing and new tests passing.
- [x] `python3 -m unittest scripts/test_build_wiki.py && pytest scripts/test_publish_wiki.py scripts/test_sync_to_github.py` exits `0`.
- [x] `ConflictResolver.resolve_conflict` with a real `APIClient` + `httpx.MockTransport` sends the file's byte payload (not the path string) for both `local` and `meld` actions.
- [x] Every workspace route in `SyncMe-Server/app/main.py` (all 10) is covered by `test_every_workspace_route_requires_a_valid_key` in `SyncMe-Server/tests/test_auth.py` and by `WORKSPACE_ROUTES` in `SyncMe-Server/tests/test_path_security.py`.
- [x] `betterleaks` reports no secrets in any changed repository.

## Test plan

Run all three test suites:
```bash
cd SyncMe-Client && uv run --extra dev pytest
cd SyncMe-Server && uv run --extra dev pytest
python3 -m unittest scripts/test_build_wiki.py
pytest scripts/test_publish_wiki.py scripts/test_sync_to_github.py
```

Key edge cases & failure modes to cover in new/updated tests:
- Client: `ConflictResolver` with real `APIClient` (`local` & `meld`); `apply_server_deletion` against a directory and a symlink; `notifications.py` `local` action with `on_resolve` does not copy twice; `initial_sync` on HTTP 409 and unreadable `[[files]]`; `409 revision_mismatch` streaming when `size` is absent; `[b]oth` preserving `0600`/`0755` on small files; `archive.restore_file` rejecting leading `/` and symlink targets; `pathsafe.safe_join` rejecting ANSI/bidi control chars; `SyncEngine` skipping deletions when `sync_dir` disappears; `cli` `init`/`sync` closing remaining `APIClient`s on early exit.
- Server: `store_cas_object` cleaning up `cas.*` temp file on copy failure; `backup._repair_workspaces` skipping a regular-file ancestor without aborting restore; `backup.restore_backup --include-keys` when `keys/` does not exist; `backup._verify` rejecting oversized `manifest.json`; `get_state` clamping `since_revision > latest_revision`; `auth._source_ip` rejecting spoofed/control-char `X-Forwarded-For`; `validation.normalize_path` rejecting `\x1b` and U+202E; `restore_archive`/`restore_history` leaving no orphan CAS on 409 and suppressing SSE on no-op; `archive_file` handling colliding parent file; `db.index_existing_files` writing `NULL` tombstone `sha256` and skipping symlinks.
- Scripts: `sync_to_github.sh` failing if `git rm` fails; `publish_wiki.sh` trap safety with special characters in `TMPDIR`.

## Open questions

None at planning time.

- (Claude, 2026-12-07) Four existing tests assert the old behaviour that steps 2, 3 and 10 change. Changing them needs the user's approval:
  - Client `tests/test_engine_retry.py::test_reconcile_failed_deleted_entry_is_retried`: it injects the hashing error with a directory, which step 2 now skips. The new `test_base_engine.py::test_reconcile_deletion_with_local_io_error_is_retried` covers the same intent with a regular file that cannot be hashed. Proposal: delete the old test.
  - Client `tests/test_notifications.py::test_notification_local_action`: it passes a no-op `on_resolve` and expects the handler to copy the file itself, which step 3 removes. Proposal: drop `on_resolve` from that test.
  - Server `tests/test_auth.py::test_forwarded_for_is_truncated_in_the_log`: it expects an invalid `X-Forwarded-For` (`"a"*200`) to be logged and cut to 64 characters; step 10 falls back to the peer address. Proposal: assert that `127.0.0.1` is logged instead.
  - Server `tests/test_client_state_db.py::test_server_activity_recording_in_main`: it expects `last_synced_revision == 5` when the latest revision is 1; step 10 caps it. Proposal: expect 1.
- (Claude, 2026-12-07) Step 5 bullets 1 and 3 (warn on and count HTTP 409 / unknown conflict choices in `_initial_sync_entry`, warn on unhandled 409 in `_upload_local_file_if_changed`) contradict existing tests that were written on purpose for the current silent behaviour (commits `edb6bc0`, `17a41d0`): `test_auth_errors.py::test_reconcile_upload_409_is_silent[dir/file]`, `test_initial_sync_upload_409_is_silent_and_not_a_failure`, `test_initial_sync_conflict_local_upload_409_is_silent_and_not_a_failure`, `test_engine_download_safety.py::test_initial_sync_entry_without_sha256_default_callback_keeps_local`. Which behaviour is intended?
- (Claude, 2026-12-07) Acceptance criterion 3 fails for a reason outside this plan: `scripts/test_build_wiki.py::test_every_docs_markdown_file_is_registered` fails because the new hybrid-workflow files (`docs/architecture/overview.md`, `docs/plans/*.md`) are not registered in `scripts/build_wiki.py`. It failed before any change on this branch. Should these paths be excluded from the wiki (like `docs/superpowers/`) or published?
- (Claude, 2026-12-08) Answers from the user: (1) update all four old tests as proposed; (2) keep the silent 409 behaviour, recorded under Deviations; (3) exclude `docs/architecture/`, `docs/plans/` and `docs/adr/` from the wiki like `docs/superpowers/`.
- (Claude, 2026-12-07) For the reviewer: rejecting all `Cf` characters (client `safe_join`, server `normalize_path`) also rejects ZWJ/ZWNJ, used in some emoji sequences and Persian/Indic names. Implemented as written.

## Implementation log

<!-- Claude: date, what changed, files, test results. -->

- 2026-12-07 Baseline before changes: client 794 passed (ignoring the user's untracked `tests/test_file_engine_newly_added.py`, which fails on `main`), server 574 passed, scripts 14 passed, `test_build_wiki.py` 1 failure (see Open questions).
- 2026-12-07 Step 1 (Client `75e8f1a`): `resolve_conflict` uploads `Path` objects for local/meld; new `pathsafe.atomic_copy_file` (temp file + `os.replace`, refuses symlink target) replaces `shutil.copy2`. Files: `client/conflicts.py`, `client/pathsafe.py`, `tests/test_conflicts.py`, `tests/test_pathsafe.py`. Real `APIClient` + `MockTransport` tests pass for local and meld.
- 2026-12-07 Step 2 (Client `46e6fb4`): `apply_server_deletion` leaves symlinks, directories and FIFOs alone with a warning; dangling symlink counts as present. Files: `client/base_engine.py`, `tests/test_base_engine.py`. New tests pass; breaks `test_engine_retry.py::test_reconcile_failed_deleted_entry_is_retried` (see Open questions).
- 2026-12-07 Step 3 (Client `b284067`): notification "local" copies only without `on_resolve`; `_on_conflict_resolved` uses `atomic_copy_file`. Files: `client/notifications.py`, `client/base_engine.py`, `tests/test_notifications.py`, `tests/test_base_engine.py`. Breaks `test_notifications.py::test_notification_local_action` (see Open questions).
- 2026-12-07 Step 4 (Client `769f1bb`): new `gather_cancel_on_error` used in `BaseEngine.run`, `FileGroupEngine._watch_loop`, cli `_run_all`; `run()` cancels `self._tasks` in `finally`; `sync` checks all engines initialized first; `init`/`sync` close unreached `APIClient`s. Files: `client/base_engine.py`, `client/file_engine.py`, `client/cli.py`, `tests/test_loop_resilience.py`, `tests/test_cli_exit_codes_and_leaks.py`. Tests pass.
- 2026-12-07 Step 5 (Client `8662907`, partial): size-less entries stream with a real `APIClient`; `[b]oth` keeps file mode via `_atomic_write_bytes(mode=...)`; `FileGroupEngine.initial_sync` hashes inside the `try`. Files: `client/base_engine.py`, `client/file_engine.py`, `tests/test_init.py`, `tests/test_single_file_sync.py`, `tests/test_base_engine.py`. Bullets 1 and 3 not implemented (see Deviations). Step left unticked.
- 2026-12-07 Step 6 (Client `119eb21`): archive restore hardening, `safe_join` Cc/Cf rejection, CLI `sanitize_terminal_text`, `_find_file_in_engines` NFC + reject `.`, `sync_dir.is_dir()` re-check, watcher always stopped, config validation, NFC/`/` paths in watcher and file engine, systemd `NoNewPrivileges=yes` + `PrivateTmp=yes`. Files: `client/{archive,pathsafe,cli,engine,config,watcher,file_engine}.py`, `systemd/syncme-client.service`, tests in `test_archive.py`, `test_pathsafe.py`, `test_config.py`, `test_watcher.py`, `test_engine.py`, `test_conflicts.py`, `test_init.py`, `test_issue_75_restore_and_lookup.py`. Tests pass.
- 2026-12-07 Step 7 (Server `07f1eac`): `store_cas_object` flushes before fsync and removes the `cas.*` temp file on any error. Files: `app/storage.py`, `tests/test_versioning_storage.py`. 13/13 passed.
- 2026-12-07 Step 8 (Server `276e045`): `_repair_workspaces` skips rows with a file/symlink ancestor; `_verify` stages the DB copy next to the archive when writable and rejects `manifest.json` > 1 MiB (`MAX_MANIFEST_BYTES`); restore uses `parents=True`; retention runs under `maint_lock`. Files: `app/backup.py`, `tests/test_backup.py`. 65/65 passed.
- 2026-12-07 Step 9 (Server `3cbc557`): `lifespan` releases the state lock on startup error; `put_file` awaits the active worker thread before unlinking tmp; DB `mtime` taken from tmp `st_mtime`; CAS stored inside `commit_file` on restore; `on_noop` wired through `restore_archive`/`restore_history`; `archive_file` uses `is_file()` and returns 409 on archive path collisions. Files: `app/main.py`, `app/storage.py`, `tests/test_uploads.py`, `tests/test_api_history.py`, `tests/test_server_fixes.py`. 64/64 passed.
- 2026-12-07 Step 10 (Server `6a245ba`): `get_state` clamps the recorded revision; `_source_ip` validates `X-Forwarded-For`; CLI `_clean_cell` on `last_ip`/`created`, warning on `KeyFileError`; `normalize_path` rejects Cc/Cf; pruning uses `lstat` + `S_ISREG` and removes empty archive dirs bottom-up; `db.py` NULL tombstones, symlink skip, escaped `LIKE`, read-only `get_referenced_cas_hashes`. Files: `app/{main,auth,cli,validation,storage,db,backup}.py`, `tests/test_{auth,cli,validation,prune_keep_days,versioning_db}.py`. Breaks 2 old tests (see Open questions).
- 2026-12-07 Step 11 (Server `e65775c`): fixed `get_history_revision` URL and added `GET /files` in `test_path_security.py`; added the 4 missing routes to `test_auth.py`; new router-dispatch tests in both files; removed stale key-file state in `test_api_history.py`, `test_e2e_history.py`, `test_api_integration.py`; `conftest.py` resets `SYNCME_KEYS_FILE`.
- 2026-12-07 Step 12 (Root `5bb7873`): `sync_to_github.sh` removes only indexed internal paths and aborts if `git rm` fails; `publish_wiki.sh` uses a single-quoted EXIT trap with a global path; `verify-submodules.yml` pins `actions/checkout@34e114876b0b11c390a56381ad16ebd13914f8d5 # v4.3.1`. Files: `scripts/sync_to_github.sh`, `scripts/publish_wiki.sh`, `scripts/test_sync_to_github.py`, `scripts/test_publish_wiki.py`, `.github/workflows/verify-submodules.yml`. Script tests 17 passed. ShellCheck SC1083 warnings on untouched `^{tree}` lines are pre-existing.
- 2026-12-07 Acceptance evidence:
  - Client full suite: 868 passed, 2 failed (old tests, see Open questions). Not ticked.
  - Server full suite: 625 passed, 2 failed (old tests, see Open questions). Not ticked.
  - Scripts: 17 passed; `test_build_wiki.py` 1 pre-existing failure (see Open questions). Not ticked.
  - Real `APIClient` conflict upload: `tests/test_conflicts.py` local and meld tests pass.
  - Route coverage: `app/main.py` has 10 handlers but 11 workspace routes (`get_state` serves `/sync/state` and `/files`). All 11 are in `test_every_workspace_route_requires_a_valid_key` and `WORKSPACE_ROUTES`; new router-dispatch tests check this mechanically.
  - betterleaks: no leaks in staged changes for every commit in all three repos.
- 2026-12-07 Documentation impact (for `hybrid doc 0001`, in addition to the plan's list): new `pathsafe.atomic_copy_file`; `safe_join`/`normalize_path` reject Cc/Cf; `remote_path = ""` is now a config error and `SYNCME_REQUEST_TIMEOUT` is validated; systemd unit gains `NoNewPrivileges`/`PrivateTmp`; `sync` checks every directory is initialized before syncing any; `backup.MAX_MANIFEST_BYTES` (1 MiB) and `_verify` staging next to the archive; restore of a file onto a colliding archive path returns 409; invalid `X-Forwarded-For` is ignored.
- 2026-12-08 Old tests updated with the user's approval: Client `7726545` (removed `test_reconcile_failed_deleted_entry_is_retried`, `test_notification_local_action` without `on_resolve`), Server `2de3912` (`test_invalid_forwarded_for_is_not_logged`, clamp expects revision 1). Root `86f6413`: `INTERNAL_DOC_PREFIXES` in `scripts/build_wiki.py` and its test. Step 5 ticked with the silent-409 deviation.
- 2026-12-08 Acceptance evidence (final):
  - Client: `uv run --extra dev pytest` 869 passed with `--ignore=tests/test_file_engine_newly_added.py`. Without the ignore, 1 failure in that file, which is the user's untracked work in progress and fails the same way on `main`.
  - Server: `uv run --extra dev pytest` 627 passed.
  - Scripts: `python3 -m unittest scripts/test_build_wiki.py` OK; `pytest scripts/test_publish_wiki.py scripts/test_sync_to_github.py` 17 passed.
  - Real `APIClient` conflict upload (local, meld), route coverage (11 routes), betterleaks: as recorded on 2026-12-07; betterleaks also clean for the 2026-12-08 commits.

## Deviations

<!-- Claude: anything done differently from the plan, and why. -->
- Wiki: `scripts/build_wiki.py` gained `INTERNAL_DOC_PREFIXES` and `scripts/test_build_wiki.py` uses it, so the new hybrid-workflow docs are not wiki pages (user decision 2026-12-08). Not part of the plan's steps; needed for acceptance criterion 3.
- Four old tests changed with the user's approval (2026-12-08); see Open questions.

- Step 1: the local action returns `False` before uploading when the server file is a symlink, so nothing is uploaded and left half-done.
- Step 3: the no-`on_resolve` path in `notifications.py` keeps `shutil.copy2` (with a symlink check) instead of the atomic helper, because `test_notification_nonblocking_file_io` asserts `shutil.copy2` runs via `to_thread`. No production caller uses this path.
- Step 5: bullets 1 and 3 not implemented. Existing tests deliberately require initial sync and reconcile to stay silent on HTTP 409; the user chose on 2026-12-08 to keep that behaviour. Added: the initial-sync streaming path passes `expected_sha or ""`, so a size-less entry without sha256 is refused like in the buffered path instead of being written unverified (`test_initial_sync_stream_without_sha256_is_not_written`).
- Step 6: explicit `remote_path = ""` is now rejected (only an absent value falls back to the file name); `SYNCME_REQUEST_TIMEOUT` is validated too; a symlinked archive entry raises `UnsafePathError`, a missing/non-file entry `FileNotFoundError`; `SyncEventHandler` NFC-normalizes `watch_filenames`; some tests went into `test_init.py` and `test_issue_75_restore_and_lookup.py`; no test for the systemd unit. Side effect: local files whose names contain control/bidi characters are no longer synced or archived.
- Step 9: the plan does not say how to handle an archive parent path collision; `archive_file` returns HTTP 409 and keeps the live file, so archive names stay consistent. The archive-restore mtime test passed before the fix (that path already used the source mtime) and stays as a guard.
- Step 10: the indexer logs a warning when it skips a symlink, because `test_path_security::test_indexer_skips_symlinks_that_escape_the_workspace_without_reading_them` expects it.
- Step 11: added router-dispatch tests in `test_auth.py` and `test_path_security.py`, because the endpoint-name check cannot see the `/files` gap (it shares the `get_state` handler with `/sync/state`). The key-file cleanup has no failing-first test (test hygiene).

## Review

**Verdict:** `approved`

All 12 steps (including the user-approved deviations recorded under Deviations and Open questions) and all 6 acceptance criteria are met, with zero scope creep across `SyncMe`, `SyncMe-Client`, and `SyncMe-Server`.

### Acceptance criteria results

| Criterion | Result | Evidence |
| :--- | :--- | :--- |
| `cd SyncMe-Client && uv run --extra dev pytest` exits `0` | Met | 869 passed (`--ignore=tests/test_file_engine_newly_added.py`; ignored file is an untracked WIP file that also fails on `main`) |
| `cd SyncMe-Server && uv run --extra dev pytest` exits `0` | Met | 627 passed (exit 0) |
| `python3 -m unittest scripts/test_build_wiki.py && pytest scripts/test_publish_wiki.py scripts/test_sync_to_github.py` exits `0` | Met | 17/17 `unittest` OK + 17/17 `pytest` passed (exit 0 via `SyncMe-Server/.venv/bin/pytest`) |
| `ConflictResolver.resolve_conflict` with real `APIClient` + `httpx.MockTransport` sends file bytes for `local` and `meld` | Met | Verified in `SyncMe-Client/client/conflicts.py` and `SyncMe-Client/tests/test_conflicts.py` |
| Every workspace route in `SyncMe-Server/app/main.py` covered in `test_auth.py` and `test_path_security.py` | Met | All 11 workspace routes (10 handlers) covered with mechanical Starlette router-dispatch assertions in both files |
| `betterleaks` reports no secrets in any changed repository | Met | `betterleaks git` on `main..HEAD` clean (0 leaks) across Root, `SyncMe-Client`, and `SyncMe-Server` |

### Non-blocking findings (optional follow-up)

- **[Medium] `SyncMe-Server/app/storage.py:177-182`:** `_commit_restored_file`'s `commit_file()` calls `store_cas_object()` before `os.replace()` without first checking `if target.is_dir(): raise IsADirectoryError(target)` (unlike `put_file` at `app/main.py:180-181`), so restoring a non-CAS archive file onto an existing directory can still leave an orphan CAS object on HTTP 409. **Fix:** Add `if target.is_dir(): raise IsADirectoryError(target)` at the start of `commit_file()`.
- **[Medium] `SyncMe-Server/app/storage.py:382,386`:** `_prune_storage_locked` uses `lstat()` on CAS object files and archive entries, but the outer `cas_base` loops (`ws_dir.is_dir()`, `prefix_dir.is_dir()`) still follow symlinks. **Fix:** Guard both with `is_symlink() or not ...is_dir()`.
- **[Medium] `SyncMe-Client/client/file_engine.py:178-190`:** `w.start()` runs before `watchers.append(w)`, so a partially started watcher that raises during `start()` is not stopped in `finally`. **Fix:** Append `w` before calling `w.start()` (or call `w.stop()` in the `except` handler).
- **[Medium] `SyncMe-Client/client/config.py:200-204`:** `FileConfig.remote_path` rejects empty, `..`, `\`, and `\x00` per Step 6, but still allows `"."`, `"a//b"`, `"a/"`, and `Cc`/`Cf` characters. **Fix:** Reject empty/`"."`/`".."` segments and `Cc`/`Cf` categories in `FileConfig.expand_local_path`.
- **[Medium] `SyncMe-Client/client/cli.py:251-256, 276-281, 633-637, 733-737, 783-789`:** `run`/`sync` init-check guards catch `SystemExit` rather than `BaseException`, and `_find_file_in_engines` (`history`/`restore`) and `conflicts_resolve`'s `finally` close loop can leak remaining engine handles on unexpected `sqlite3`/`OSError` exceptions. **Fix:** Broaden cleanup guards to `BaseException` and isolate each `resolver.api.close()` in `conflicts_resolve`.
- **[Low] `SyncMe-Client/client/base_engine.py:632-651`:** `_download_for_initial_sync` streams the full payload before rejecting a missing `expected_sha`; check `if not expected_sha: return False` before downloading.
- **[Low] `SyncMe-Client/client/conflicts.py:111-152`:** `resolve_conflict(action='meld')` does not check `os.path.islink(server_file)` before launching `meld` (unlike `action='local'`).
- **[Low] `SyncMe-Server/app/main.py:148-150`:** `_create_tmp` runs outside `try...finally`, so cancellation right as it returns can leave an empty `.syncme-upload-*` file until startup sweep.
- **[Info] `SyncMe-Client/systemd/syncme-client.service:12-13` & `Cf` rejection:** Note for `hybrid doc 0001`: `PrivateTmp=yes` can isolate `/tmp/.X11-unix/` for `meld` on X11 setups without abstract sockets (Wayland/D-Bus unaffected), and rejecting all `Cf` characters also rejects ZWJ/ZWNJ in filenames.

## Documentation impact

Updated (`hybrid doc 0001`, 2026-12-08):
- `docs/operations.md`: aligned `cli` service UID (`SERVER_UID:SERVER_GID`), removed stale `--build` claim for `syncme-backup.service` (noting `docker compose --profile tools build`), and documented `X-Forwarded-For` IP validation and `_verify` staging / 1 MiB `manifest.json` cap.
- `docs/server-internals.md`: updated `restore_archive`/`restore_history` (CAS inside `commit_file`, `on_noop` SSE suppression, `st_mtime`), `archive_file` 409 on archive path collision, `get_state` revision clamping, `_source_ip` IP validation, `syncme.index` logging, and full 11-route coverage in `test_auth.py`/`test_path_security.py`.
- `docs/client-internals.md`: documented `pathsafe.atomic_copy_file`, `safe_join` `Cc`/`Cf` rejection, `gather_cancel_on_error` + `self._tasks` cleanup, `apply_server_deletion` directory/symlink/FIFO guards, size-less `APIClient` streaming, `sync` up-front `check_initialized`, and exit code `78` across all `_run_guarded` commands.
- `docs/usage.md`: aligned exit-code table (`78` for `init`/`run`/`sync`/`conflicts resolve`/`history`/`restore`; `1` for unknown `-d`), `archive restore` required `target_path` + atomic/symlink rules, `sync` up-front initialization check, and `syncme-client.service` `NoNewPrivileges=yes`/`PrivateTmp=yes` (with X11 `meld` note).
- `docs/configuration.md`: documented `FileConfig.remote_path` rejection rules and `SYNCME_REQUEST_TIMEOUT` validation.
- `docs/architecture/overview.md`: removed resolved auth-route coverage risk, added per-client workspace ACL note, updated wiki exclusion note (`INTERNAL_DOC_PREFIXES`), and refreshed `Last mapped`.
- `CHANGELOG.md`: created with `## [Unreleased]` summary of Plan 0001 fixes and security hardening.
