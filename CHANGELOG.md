# Changelog

All notable changes to SyncMe are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed
- **Client (`SyncMe-Client`):**
  - Fixed a critical bug in `ConflictResolver.resolve_conflict` (`syncme-client conflicts resolve`) where `str` file paths were passed to `APIClient.upload_file`, causing the path string instead of the file contents to be uploaded for `local` and `meld` resolutions.
  - Replaced direct `shutil.copy2` overwrites in conflict resolution and archive restore with symlink-safe atomic writes (`pathsafe.atomic_copy_file`).
  - Guarded `BaseEngine.apply_server_deletion` against local directories, FIFOs, and symlinks (including dangling symlinks) so server deletions do not crash or stall `last_server_revision`.
  - Removed the duplicate unlocked file copy in `notifications.py` when `on_resolve` is provided.
  - Fixed task cancellation and resource cleanup in `BaseEngine.run`, `FileGroupEngine._watch_loop`, and `cli.py` (`gather_cancel_on_error`, `self._tasks` cancellation in `finally`, up-front `check_initialized` in `sync`, and closing remaining `APIClient` instances on early exit).
  - Fixed `FileGroupEngine.initial_sync` crashing on unreadable files, streamed size-less `APIClient` downloads (such as `409 revision_mismatch`), and preserved existing file permissions on `[b]oth` conflicts during `init`.
  - Re-checked `sync_dir.is_dir()` after scanning before local deletions, ensured `SyncEngine._watch_loop` always stops its watcher, and NFC-normalized watcher and `_find_file_in_engines` paths.
- **Server (`SyncMe-Server`):**
  - Fixed `storage.store_cas_object` to flush before `os.fsync()` and remove temporary `cas.*` files on any copy/fsync/replace error.
  - Fixed `backup._repair_workspaces` to skip rows blocked by a non-directory ancestor instead of aborting restore, staged `backup._verify` database copies next to the archive when writable (avoiding `/tmp` tmpfs limits), bounded `manifest.json` reads to 1 MiB, created parent directories on `--include-keys` restore, and ran retention under `maint_lock`.
  - Fixed `lifespan` `state_lock` fd leak on startup error, awaited active upload worker threads before unlinking temp files on cancellation, aligned DB `mtime` with on-disk `st_mtime`, moved archive-restore CAS storage inside `commit_file` with `on_noop` SSE suppression, and returned HTTP `409` on archive parent path collisions.
  - Clamped `get_state` recorded revisions to `min(since_revision, latest_revision)`, wrote `NULL` tombstone hashes and skipped symlinks in `db.index_existing_files`, escaped `_` in `LIKE` metadata queries, and dropped `BEGIN IMMEDIATE` from read-only `db.get_referenced_cas_hashes`.
  - Fixed `test_path_security.py` route mapping, expanded `test_auth.py` and `test_path_security.py` to cover all 11 workspace routes mechanically, and removed stale key-file test state.

### Security
- **Client & Server:** Rejected Unicode control (`Cc`) and format/bidi (`Cf`) characters in `pathsafe.safe_join` and `validation.normalize_path`, sanitized terminal output across client CLI and server `cli client status`, validated `X-Forwarded-For` with `ipaddress.ip_address()`, used `lstat()` + empty-directory cleanup in server pruning, hardened `archive.restore_file` and `FileConfig.remote_path` / `ServerConfig` validation, and added `NoNewPrivileges=yes` and `PrivateTmp=yes` to `systemd/syncme-client.service`.
- **Scripts & CI:** Removed silent `|| true` on `git rm` in `scripts/sync_to_github.sh`, replaced double-quoted trap expansion in `scripts/publish_wiki.sh`, pinned `actions/checkout` by commit SHA in `.github/workflows/verify-submodules.yml`, and excluded internal hybrid-workflow docs from `scripts/build_wiki.py`.
