# SyncMe Architecture Overview

## Purpose

SyncMe is a self-hosted, real-time file synchronization system for keeping directories and individual dotfiles synchronized across multiple machines. It consists of a centralized FastAPI server (`SyncMe-Server`) that stores active workspace files, content-addressed revision history (CAS), and deleted-file archives, paired with a desktop daemon and CLI (`SyncMe-Client`) that watches local files, reconciles state via REST and Server-Sent Events (SSE), and surfaces conflicts via desktop notifications (`notify-send` / Meld) or the CLI.

## Stack

- **Language & Runtime:** Python >= 3.12 (Docker server base image: `python:3.12-slim`)
- **Packaging & Environments:** `uv` (`uv.lock`, Docker build stage uses `uv==0.12.22`), `setuptools` (`SyncMe-Server`), `hatchling` (`SyncMe-Client`)
- **Server (`SyncMe-Server`):** FastAPI, Uvicorn (`uvicorn[standard]`), `sse-starlette`, Pydantic / `pydantic-settings`, SQLite (stdlib `sqlite3`)
- **Client (`SyncMe-Client`):** Click, `httpx` (async HTTP + SSE), Pydantic, `watchdog`, `pathspec`, SQLite (stdlib `sqlite3`), `tomllib`
- **Desktop / OS Integrations:** `notify-send` and `meld` (optional conflict resolution on Linux), `systemd` user/system service and timer units, Docker / Docker Compose
- **Testing:** `pytest`, `pytest-asyncio`, `httpx`, `pyyaml` (server deploy-file tests), `unittest` (`scripts/test_build_wiki.py`)
- **Multi-Repo Tooling:** Git submodules (`.gitmodules`), `myrepos` (`.mrconfig`)

## Layout

```text
SyncMe/                             Root meta-repository coordinating docs, scripts, CI, and submodules
├── .gitea/workflows/               Gitea Actions workflow to build and publish the internal wiki
├── .github/workflows/              GitHub Actions workflow verifying submodule pins and release tag parity
├── docs/                           User guide, reference, internals, ADRs, and plans
│   ├── architecture/               Codebase architecture overview (this document)
│   ├── plans/                      Hybrid workflow implementation plans and template
│   └── superpowers/                Internal design specs and historical plans (excluded from GitHub export)
├── scripts/                        Internal wiki build/publish and GitHub mirror export scripts + tests
├── SyncMe-Server/                  Git submodule: FastAPI sync server, admin/key CLIs, and Docker setup
│   ├── app/                        Server application modules, route handlers, SQLite, CAS storage, and CLIs
│   ├── systemd/                    Nightly prune + backup systemd service and timer units
│   └── tests/                      Server pytest suite (unit, API, backup, security, and client integration)
└── SyncMe-Client/                  Git submodule: desktop sync daemon and `syncme-client` CLI
    ├── client/                     Client CLI, sync engines, API client, watcher, local SQLite, and conflict UI
    ├── systemd/                    User-level systemd service unit for the client daemon
    └── tests/                      Client pytest suite (engines, CLI, watcher, path safety, conflicts)
```

## Components

### Root Repository (`SyncMe`)
- **Documentation & Wiki Generation:** `docs/` is the single source of truth. `scripts/build_wiki.py` compiles `README.md`, `TLDR.md`, `docs/`, and submodule `README.md`/`TLDR.md` files into a Gitea wiki; `scripts/publish_wiki.sh` builds and pushes changes; `scripts/sync_to_github.sh` exports clean trees to public GitHub mirrors (excluding `scripts/` and `docs/superpowers/`).
- **CI Pipelines:**
  - `.gitea/workflows/publish-wiki.yml`: Runs on pushes to `main` touching docs, scripts, or submodule pins (or `workflow_dispatch`); runs `scripts/publish_wiki.sh`.
  - `.github/workflows/verify-submodules.yml`: Runs on GitHub pushes/PRs/tags (`v*`); verifies each submodule pin is reachable on remote `main` and that `v*` release tags match across submodules.

### Server (`SyncMe-Server`)
- **Entry points:**
  - ASGI HTTP/SSE server: `uvicorn app.main:app` (single-process in `Dockerfile`).
  - Client key management CLI: `python -m app.keys` (`add`, `list`, `revoke`), exposed via `docker compose run --rm keys`.
  - Admin & backup CLI: `python -m app.cli` (`clients`, `status`, `client status`, `prune`, `backup`, `verify-backup`, `restore`), exposed via `docker compose run --rm cli` and `docker compose run --rm backup`.
  - Scheduled job: `systemd/syncme-backup.timer` triggers `syncme-backup.service` nightly (`03:15`) to prune history/archives and create a verified backup.
- **Core modules (`SyncMe-Server/app/`):**
  - `main.py`: FastAPI `app` (schema docs disabled), `lifespan` startup/shutdown hook (logging, key loading, shared state lock, stale temp sweep, stale SSE cleanup, background file indexing), and all REST + SSE route handlers under `/health`, `/api/v1/health`, and `/api/v1/workspaces/{workspace_id}/...`.
  - `auth.py` & `keys.py`: Bearer token authentication (`verify_token`) backed by `KeyStore` (constant-time `secrets.compare_digest` over `keys.toml`, hot-reloaded on stat change, fail-closed at startup).
  - `validation.py`: Workspace ID validation (`valid_workspace`), path normalization (`normalize_path`), and `If-Match` revision header parsing (`parse_if_match`).
  - `db.py`: Thread-local SQLite connections, `init_db`, monotonic per-workspace revision counters, `files` / `file_versions` / `client_state` / `sse_connections` tables, prune queries, startup indexing, and `flock`-based state locking.
  - `storage.py`: On-disk workspace trees, content-addressed storage (CAS) for revisions, timestamped deletion archives, restore paths, stale upload temp-file sweeping, and storage pruning.
  - `events.py`: In-process `Broadcaster` managing bounded per-subscriber `asyncio.Queue`s with per-client subscriber caps and echo suppression.
  - `backup.py`: Online SQLite backup snapshot + CAS/workspace/archive `.tar.gz` bundling, checksum verification, and atomic staging restore (with `REVISION_GAP` seeding).
  - `config.py` & `logging_config.py`: `pydantic-settings` `Settings` loader and `log_config.json` setup with query-string credential redaction (`RedactQueryTokensFilter`).

### Client (`SyncMe-Client`)
- **Entry points:**
  - CLI & daemon: `syncme-client` (`client.cli:cli` in `pyproject.toml`), with commands `init`, `run`, `sync`, `status`, `targets`, `history`, `restore`, `archive list|restore`, and `conflicts list|count|resolve`.
  - Daemon service: `systemd/syncme-client.service` runs `syncme-client run` with `RestartPreventExitStatus=78` (stops restarting on auth rejection).
- **Core modules (`SyncMe-Client/client/`):**
  - `cli.py`: Click command group; wires `ServerConfig`, `APIClient`, `LocalDB`, and engines; exits with code `78` (`EXIT_AUTH`) on HTTP 401 in `init`/`run`/`sync`.
  - `config.py`: Pydantic models (`ServerConfig`, `DirectoryConfig`, `FileConfig`, `ClientConfig`), TOML loading, environment overrides, URL/key validation (enforcing `https://` except on localhost), and `targets` formatting.
  - `base_engine.py`: Shared sync engine logic (`BaseEngine`) — per-entry download/upload/delete, optimistic concurrency (`If-Match` / HTTP 409 handling), conflict detection, atomic temp-file writes, streaming above 64 KiB, and the `_sse_loop` / `_poll_loop` / `_watch_loop` runner.
  - `engine.py` (`SyncEngine`): Whole-directory sync (`[[directories]]`) with recursive `Watcher`, `.smignore`/exception filtering, `safe_join` path enforcement, and mass-deletion guard.
  - `file_engine.py` (`FileGroupEngine`): Single-file group sync (`[[files]]`) grouped by workspace with non-recursive parent-directory watchers.
  - `api.py`: Async `httpx` `APIClient` per workspace (REST calls with 3-attempt transport retries and SSE event streaming).
  - `db.py`: Per-workspace SQLite `LocalDB` (WAL mode) tracking synced files, `last_server_revision`, initialization flag, and pending conflicts.
  - `watcher.py` & `ignore.py`: `watchdog`-based debounced filesystem event batching and cached `pathspec` `.smignore` matcher (with un-ignorable `DEFAULT_IGNORES`).
  - `pathsafe.py`, `archive.py`, `conflicts.py`, `notifications.py`, `errors.py`: Path traversal protection (`safe_join`), local pre-delete/conflict archiving, CLI conflict resolution, desktop notification + Meld integration, and auth/stream error helpers.

## Data Flow

1. **Client Startup & Reconciliation:**
   - `syncme-client run` loads `config.toml` (+ env overrides) and creates one `(LocalDB, APIClient, SyncEngine | FileGroupEngine)` per workspace.
   - Each engine runs an initial `reconcile()`, then concurrently runs `_watch_loop()`, `_sse_loop()`, and `_poll_loop()` serialized per workspace via `self._lock`.
2. **Pull (Server -> Client):**
   - Client requests `GET /api/v1/workspaces/{workspace_id}/sync/state?since_revision=<rev>`.
   - Server queries SQLite `files` rows newer than `since_revision` and records client telemetry (`client_state`).
   - For each changed/deleted entry, the client compares hashes/metadata against `LocalDB`, downloads changed files via `GET .../files/{path}` (streamed above 64 KiB) to a `.syncme-tmp-*` file, checks for concurrent local edits, and atomically renames into place (or moves the local file to a `.conflict` copy and spawns a conflict notification).
   - `last_server_revision` is advanced only if no retryable entry errors occurred.
3. **Push (Client -> Server):**
   - Local filesystem events (debounced by `Watcher`) or periodic polls trigger `reconcile()`.
   - Changed local files are uploaded via `PUT /api/v1/workspaces/{workspace_id}/files/{path}` with `If-Match: <expected_revision>` and `X-Client-ID`.
   - Server streams the upload to a workspace temp file while hashing SHA-256 and enforcing `MAX_UPLOAD_BYTES`. Inside a `BEGIN IMMEDIATE` SQLite transaction, `db.upsert_file` verifies `expected_revision` (returning HTTP `409` with `X-SyncMe-Conflict-Reason` on mismatch), increments the workspace revision, writes `files` and `file_versions`, stores the object in CAS, and atomically replaces the active workspace file.
   - On commit, `events.broadcaster.broadcast()` pushes `file_updated` (or `file_deleted`) to all other subscribed SSE clients in that workspace, triggering them to reconcile.
4. **Real-Time Events (SSE):**
   - Clients hold `GET /api/v1/workspaces/{workspace_id}/events`. The server re-validates the bearer token every 15 seconds, touches `sse_connections` in SQLite (for cross-container `cli status` visibility), and drops slow subscribers whose queue overflows (forcing reconnect + reconcile).

## Commands

All commands below were verified from `docs/development.md`, `README.md`, `SyncMe-Server/docker-compose.yml`, and `SyncMe-Server`/`SyncMe-Client` `pyproject.toml`.

### Server (`SyncMe-Server/`)
- **Build & run (Docker Compose):**
  ```bash
  docker compose run --rm keys add <client-name>
  docker compose up -d --build
  ```
- **Admin & backup CLIs (Docker Compose):**
  ```bash
  docker compose run --rm keys list
  docker compose run --rm keys revoke <client-name>
  docker compose run --rm cli status
  docker compose run --rm cli clients
  docker compose run --rm cli client status <client-name>
  docker compose run --rm cli prune --keep-days 14 --archive-days 14
  docker compose run --rm backup backup
  docker compose run --rm backup verify-backup <archive>
  docker compose run --rm backup restore <archive>
  ```
- **Run tests (with `uv`):**
  ```bash
  cd SyncMe-Server && uv run --extra dev pytest
  ```
- **Run tests (plain venv):**
  ```bash
  cd SyncMe-Server && .venv/bin/pytest
  ```

### Client (`SyncMe-Client/`)
- **Install CLI (editable with `uv`):**
  ```bash
  cd SyncMe-Client && uv tool install --editable .
  ```
- **Run client:**
  ```bash
  syncme-client init
  syncme-client run
  syncme-client sync
  syncme-client status
  syncme-client targets
  syncme-client conflicts list
  syncme-client conflicts resolve
  syncme-client history <file_path>
  syncme-client restore <file_path> <revision>
  ```
- **Run tests (with `uv`):**
  ```bash
  cd SyncMe-Client && uv run --extra dev pytest
  ```
- **Run tests (plain venv):**
  ```bash
  cd SyncMe-Client && .venv/bin/pytest
  ```

### Root Repository (`SyncMe/`)
- **Multi-repo management (`myrepos`):**
  ```bash
  mr update
  mr status
  ```
- **Wiki build & publish:**
  ```bash
  python3 scripts/build_wiki.py <outdir>
  scripts/publish_wiki.sh <wiki-clone-url>
  ```
- **Script tests:**
  ```bash
  python3 -m unittest scripts/test_build_wiki.py
  pytest scripts/test_publish_wiki.py
  pytest scripts/test_sync_to_github.py
  ```

## Configuration

### Server (`SyncMe-Server`)
Configured via environment variables and `SyncMe-Server/.env` (template in `SyncMe-Server/.env.example`), parsed by `app/config.py` (`Settings`):
- **Secrets / Auth:** `SYNCME_KEYS_FILE` (path to `keys.toml`, mode `0600`, mounted read-only at `/keys` in `server` container). Legacy `SYNCME_API_KEY` is explicitly rejected at startup if set.
- **Paths:** `DATA_DIR` (default `./data`), `STORAGE_DIR`, `FILES_DIR`, `ARCHIVE_DIR`, `DB_PATH`, `BACKUP_DIR`.
- **Runtime & Limits:** `HOST` (Compose bind host, default `127.0.0.1`), `PORT` (default `8000`), `MAX_UPLOAD_BYTES` (default 256 MiB), `TRUST_PROXY_HEADERS` (default `false`), `QUEUE_MAXSIZE` (default `100`), `MAX_SUBSCRIBERS_PER_CLIENT` (default `10`), `BACKUP_KEEP` (default `0`; `.env.example` sets `7`).
- **Docker Compose UID/GID & Mounts:** `SERVER_UID`, `SERVER_GID`, `KEYS_UID`, `KEYS_GID`, `KEYS_DIR`.

### Client (`SyncMe-Client`)
Configured via TOML file (default `~/.config/SyncMe/config.toml`, overridden by `SYNCME_CONFIG_PATH`), with environment overrides in `client/config.py`:
- **Config sections:** `[server]` (`url`, `api_key`, `client_id`, `debounce_seconds`, `poll_interval_seconds`, `request_timeout`), `[[directories]]`, and `[[files]]`.
- **Environment overrides:** `SYNCME_CONFIG_PATH`, `SYNCME_SERVER_URL`, `SYNCME_API_KEY`, `SYNCME_CLIENT_ID`, `SYNCME_SYNC_DIR`, `SYNCME_REQUEST_TIMEOUT`, `SYNCME_STRICT_CONFIG_PERMS`.
- **Ignore files:** Per-directory `<sync_dir>/.smignore` (gitignore syntax) plus `exceptions` in `config.toml` and immutable `DEFAULT_IGNORES`.
- **Local state:** `<local_path>/.syncme/local_state.db` (directories) and `~/.local/share/SyncMe/state/<workspace>.db` (file groups).
- **Security rules:** Config file permissions checked for `0o077` (warns by default, fails when `SYNCME_STRICT_CONFIG_PERMS` is truthy); `url` must use `https://` except for `localhost`/`127.0.0.1`/`::1`.

## Testing

- **Server (`SyncMe-Server/tests/`):** `pytest` + `pytest-asyncio` suite covering auth/keystore, path security, uploads/limits, optimistic concurrency and races, CAS/history/versioning, pruning, SSE bounds, workspaces, admin CLI, backup/restore, logging, and deploy files (`docker-compose.yml`). `conftest.py` uses autouse fixtures to isolate storage to temp directories and install a test key (`testclient`), never touching live data. `test_api_integration.py` imports `SyncMe-Client` to verify the server/client API contract.
- **Client (`SyncMe-Client/tests/`):** `pytest` + `pytest-asyncio` suite covering `SyncEngine`, `FileGroupEngine`, `BaseEngine`, `init`, SSE reconnect/retry, auth exit codes, CLI commands, config validation, `LocalDB`, `Watcher`, `.smignore` caching, path safety, archiving, and conflicts. `conftest.py` patches `handle_conflict_notification` via an autouse fixture so tests never invoke real desktop notifications.
- **Root scripts (`scripts/`):** `test_build_wiki.py` (`unittest`), `test_publish_wiki.py` (`pytest`), and `test_sync_to_github.py` (`pytest`).
- **CI test gap:** Neither `SyncMe-Server` nor `SyncMe-Client` has a CI workflow running `pytest` or a linter automatically; root CI only checks submodule pins/tags (GitHub) and publishes the wiki (Gitea).

## Risks and open questions

- **No automated test/lint CI:** Push/PR pipelines do not run `pytest` or `ruff` for `SyncMe-Server`, `SyncMe-Client`, or `scripts/`. Regressions rely on manual local test runs.
- **No per-client workspace ACLs:** `SyncMe-Server` authenticates clients by Bearer key (`keys.toml`) but does not restrict which workspaces a client may access.
- **No SQLite migration mechanism:** Both `SyncMe-Server/app/db.py` and `SyncMe-Client/client/db.py` rely solely on `CREATE TABLE IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS` with no `PRAGMA user_version` or migration runner; adding columns to existing tables requires manual, idempotent upgrade logic.
- **Single-process server constraint:** `SyncMe-Server/app/events.py` (`Broadcaster`) is in-memory and in-process; running multiple Uvicorn workers would break SSE fan-out.
- **Dual conflict-resolution paths in client:** Conflict resolution logic is implemented separately in `SyncMe-Client/client/notifications.py` (desktop notifications + Meld) and `SyncMe-Client/client/conflicts.py` (`conflicts resolve` CLI); changes must be kept in sync manually.
- **Import-time config loading in client:** `SyncMe-Client/client/config.py` executes `settings = load_config()` at module import time, coupling CLI/test behavior to import order and environment state.
- **Unused server config fields:** `Settings.HOST` and `Settings.PORT` in `SyncMe-Server/app/config.py` are not read by `app/` (the bind address comes from the Uvicorn CLI in `Dockerfile`).
- **Wiki integration for new docs:** `scripts/build_wiki.py` maintains an explicit page list and sidebar; internal hybrid-workflow directories (`docs/architecture/`, `docs/plans/`, `docs/adr/`, `docs/superpowers/`) are excluded via `INTERNAL_DOC_PREFIXES`, while user-facing pages under `docs/` must be registered in `scripts/build_wiki.py`.

Last mapped: 2026-12-08 at 86f6413
