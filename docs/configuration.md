# Configuration

Everything the client and the server can be configured with. For the order of setup steps, see
[setup.md](./setup.md).

- [Client config file](#client-config-file)
- [Client environment variables](#client-environment-variables)
- [Ignoring files: .smignore and exceptions](#ignoring-files-smignore-and-exceptions)
- [Server environment variables](#server-environment-variables)
- [Docker Compose variables](#docker-compose-variables)
- [File permissions](#file-permissions)
- [HTTPS rules](#https-rules)

## Client config file

Path: `~/.config/SyncMe/config.toml`, or the path in `SYNCME_CONFIG_PATH`.

`syncme-client init` creates it with mode `0600` if it does not exist. It never overwrites an existing
file. The generated file:

```toml
[server]
url = "http://localhost:8000"
# Create a key on the server: docker compose run --rm keys add <client-name>
api_key = ""
client_id = "default_client"
debounce_seconds = 1.0
poll_interval_seconds = 300
request_timeout = 300.0

[[directories]]
name = "default"
local_path = "~/.syncme_data"
conflict_strategy = "ask"
```

A fuller example, with two directory workspaces and a group of single files:

```toml
[server]
url = "https://sync.example.com"
api_key = "<key from keys add>"
client_id = "laptop"

[[directories]]
name = "notes"
local_path = "~/Sync/notes"
conflict_strategy = "ask"

[[directories]]
name = "projects"
local_path = "~/Sync/projects"
conflict_strategy = "server"
replace_symlinks = true
exceptions = ["build/", "*.log"]

[[files]]
local_path = "~/.bashrc"
workspace = "dotfiles"

[[files]]
local_path = "~/.config/git/config"
workspace = "dotfiles"
remote_path = "gitconfig"
```

`syncme-client targets` prints what the client has loaded. `syncme-client targets --toml` prints the
`[[directories]]` and `[[files]]` blocks in config file form, with paths under your home directory
written as `~/...`, ready to paste into the config of another machine. `--json` prints the same as JSON.

### `[server]`

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `url` | string | `"http://localhost:8000"` | Server base URL. Must be `https://`; `http://` only for `localhost`, `127.0.0.1` and `::1`. See [HTTPS rules](#https-rules). |
| `api_key` | string | `""` | This machine's key, from `keys add` on the server. Empty and `default_token` are rejected. Printable ASCII only, no spaces, tabs or line breaks; it is used exactly as written, never trimmed. |
| `client_id` | string | `"default_client"` | Sent in the `X-Client-ID` header. 1-64 characters from `A-Z a-z 0-9 . _ -`. The server identifies a client by the name of its key; `client_id` only tells apart processes that use the same key, so a change is not sent back to the process that made it. |
| `debounce_seconds` | float | `1.0` | How long local file events are collected before a sync runs. |
| `poll_interval_seconds` | integer | `300` | Interval of the fallback full sync, in seconds. |
| `request_timeout` | float | `300.0` | Read and write timeout for requests to the server, in seconds. The connect timeout is fixed at 15 seconds. |

`init`, `run`, `sync`, `history` and `restore` check `url`, `api_key` and `client_id` before they start
and exit with code 1 and an error message when one is invalid. The message never contains the key.

### `[[directories]]`

One block per synced directory. Each block is its own workspace on the server.

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `name` | string | `"default"` | Workspace name on the server. Machines that use the same name share the directory. Must be unique in the config. |
| `local_path` | path | `"~/.syncme_data"` | Local directory. `~` is expanded. Created if it does not exist. |
| `conflict_strategy` | string | `"ask"` | Preselected answer at the conflict prompt of `init`: `ask`, `server`, `local` or `both`. Not used by `run` or `sync`. |
| `replace_symlinks` | boolean | `false` | `false`: symlinks are left alone, never uploaded or overwritten. `true`: the content a symlink points to is uploaded, and a change from the server replaces the symlink with a regular file. |
| `exceptions` | list of strings, or one comma-separated string | `[]` | Extra ignore patterns for this directory. See [exceptions](#exceptions). |

The server accepts workspace names of 1-64 characters from `A-Z a-z 0-9 . _ -`, starting with a letter
or digit. `objects` and `archive` are reserved.

Without any `[[directories]]` block, the client uses one directory with the defaults above (`default`
in `~/.syncme_data`).

State is kept inside each directory, in `<local_path>/.syncme/` (`local_state.db`, and `archive/` with
local copies of overwritten or deleted files).

### `[[files]]`

Single files from anywhere on the disk, grouped into a workspace. Use this for dotfiles: the state
database lives in a central directory instead of a `.syncme/` directory next to them. Archive copies
still go to `.syncme/archive/` next to the file (see [Usage](./usage.md#archive)).

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `local_path` | path | required | Local file. `~` is expanded. |
| `workspace` | string | `"files"` | Workspace the file belongs to on the server. All `[[files]]` blocks with the same `workspace` form one group. |
| `remote_path` | string | file name of `local_path` | Path of the file inside the workspace on the server. A leading `/` is removed; an explicit empty value (`""`), `..`, `\`, or NUL byte is rejected. |
| `conflict_strategy` | string | `"ask"` | As for directories. In a group, the value of the first `[[files]]` block of that workspace is used. |
| `replace_symlinks` | boolean | `false` | As for directories. |

Rules, checked when the config is loaded:

- A `[[files]]` workspace must not have the same name as a `[[directories]]` workspace.
- Two `[[files]]` blocks in the same workspace must not have the same `remote_path`. Two files called
  `config` in different directories need different `remote_path` values.

State for file groups is kept in `~/.local/share/SyncMe/state/<workspace>.db`. `.smignore` and
`exceptions` do not apply to `[[files]]`.

## Client environment variables

Set in the environment of `syncme-client` (for the service: in the systemd unit or a drop-in). They
override the config file.

| Variable | Overrides |
| :--- | :--- |
| `SYNCME_CONFIG_PATH` | Path of the config file (default `~/.config/SyncMe/config.toml`). |
| `SYNCME_SERVER_URL` | `[server] url` |
| `SYNCME_API_KEY` | `[server] api_key` (same checks as in the file) |
| `SYNCME_CLIENT_ID` | `[server] client_id` |
| `SYNCME_SYNC_DIR` | `local_path` of the first `[[directories]]` block |
| `SYNCME_REQUEST_TIMEOUT` | `[server] request_timeout` (must be a finite positive number) |

## Ignoring files: .smignore and exceptions

### .smignore

Put a file named `.smignore` in the root of a synced directory. Only the file in the root is read.
Changes to it take effect without a restart. It applies to `[[directories]]` only.

Syntax, based on `.gitignore` patterns:

- One pattern per line. Blank lines are skipped.
- Lines starting with `#` or `//` are comments. Text after ` #` or ` //` (with a space in front) on a
  pattern line is a comment too.
- A pattern without a leading `/` or `**/` matches at any depth: `*.tmp` also matches `a/b/c.tmp`.
  Start a pattern with `/` to match only at the root of the directory.
- `name/` matches a directory and everything in it.
- Prefix a pattern with `(?i)` to match without regard to case: `(?i)*.bak`.
- A `(?d)` prefix, found in older examples, is accepted and removed; it has no effect.

Example:

```gitignore
# editor and build output
*.swp
*.tmp
/build/
node_modules/
(?i)thumbs.db
```

SyncMe does not read `.gitignore`.

These patterns are always ignored, whatever `.smignore` says:

```gitignore
.smignore
.syncme/
.git/
*.conflict.*
.syncme-tmp-*
.syncme-upload-*
```

Because of `*.conflict.*`, a file with `.conflict.` in its name (for example `app.conflict.json`) is
never synced. `.smignore` itself is not synced either: create it on every machine.

### exceptions

`exceptions` in a `[[directories]]` block adds patterns for that directory only, with the same pattern
rules as `.smignore`, but:

- No comment handling: each entry is a pattern.
- A string is split on commas: `exceptions = "build/,*.log"` equals `exceptions = ["build/", "*.log"]`.
- Empty entries are dropped. An entry starting with `!` is rejected when the config is loaded.

Use `exceptions` for machine-specific exclusions, since `.smignore` is not synced and the config file
is per machine anyway.

## Server environment variables

The server reads these from the environment or from a `.env` file. `.env` is searched in the
`SyncMe-Server/` directory and in the current directory. A variable set to an empty value (`NAME=`)
counts as unset. Start from `.env.example`:

```bash
cp .env.example .env
```

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SYNCME_KEYS_FILE` | `<DATA_DIR>/keys.toml` | Client key file. Docker Compose sets it to `/keys/keys.toml` (the host directory `KEYS_DIR`). |
| `DATA_DIR` | `./data` | Base directory. Holds the SQLite database by default. |
| `STORAGE_DIR` | `<DATA_DIR>/files` | Synced files, content-addressed revisions, and (by default) archived deletions. `.env.example` sets `./storage`. |
| `FILES_DIR` | unset | Older name for `STORAGE_DIR`, used only when `STORAGE_DIR` is not set. |
| `ARCHIVE_DIR` | `<STORAGE_DIR>/archive` | Archive of files deleted through the API. |
| `DB_PATH` | `<DATA_DIR>/server_state.db` | SQLite database (WAL mode). |
| `MAX_UPLOAD_BYTES` | `268435456` (256 MiB) | Largest accepted upload; larger ones get HTTP 413. |
| `QUEUE_MAXSIZE` | `100` | Events queued per event stream. A client that falls further behind has its stream closed, then reconnects and reconciles. Minimum 1. |
| `MAX_SUBSCRIBERS_PER_CLIENT` | `10` | Open event streams per client name; more get HTTP 429. Each workspace of each running client opens one. Minimum 1. |
| `TRUST_PROXY_HEADERS` | `false` | When `true`, the client source IP is the first entry of `X-Forwarded-For`; when `false`, the peer address. The IP is used in the failed-login log and the per-client activity record, never for an access decision. |
| `BACKUP_DIR` | unset | Where `backup` writes archives. No default: `backup` needs this or `--dest`. Docker Compose sets `/backups` in the `backup` service. |
| `BACKUP_KEEP` | `0` | Number of backups kept by `backup`; `0` keeps all. `.env.example` sets `7`. |
| `HOST` | `0.0.0.0` | Docker Compose only: interface the port is published on. A local `uvicorn` run uses its `--host` option. |
| `PORT` | `8000` | Docker Compose and the Docker image: published port and the port `uvicorn` listens on in the container. A local `uvicorn` run uses its `--port` option. |
| `SYNCME_API_KEY` | must not be set | Removed shared key. If it is set (environment or `.env`), the server refuses to start. Each client has its own key in the key file instead. Not to be confused with the client variable of the same name. |

In Docker Compose, `DATA_DIR`, `STORAGE_DIR` and `BACKUP_DIR` in `.env` are host paths. Compose mounts
them at `/data`, `/storage` and `/backups` and sets the variables inside the containers to those paths.
`ARCHIVE_DIR` and `DB_PATH` from `.env` are passed to the `server` and `backup` containers as written, so
they must be container paths (under `/data` or `/storage`) there. The `cli` service does not read `.env`,
so it always uses the default database path under `/data`.

Backup, restore and prune options are described in [operations.md](./operations.md).

## Docker Compose variables

These are read by `docker-compose.yml` from `.env` (or the shell), not by the server.

| Variable | Default | Used for |
| :--- | :--- | :--- |
| `DATA_DIR` | `./data` | Host directory mounted at `/data`. |
| `STORAGE_DIR` | `./storage` | Host directory mounted at `/storage`. |
| `KEYS_DIR` | `./keys` | Host directory mounted at `/keys`: read-only for `server` and `cli`, writable for `keys` and `backup`. |
| `BACKUP_DIR` | `./backups` | Host directory mounted at `/backups` in the `backup` service. |
| `BACKUP_KEEP` | `0` | Passed to the `backup` service. |
| `HOST` | `0.0.0.0` | Interface the server port is published on. |
| `PORT` | `8000` | Published port, and the port the server listens on in the container. |
| `SERVER_UID` / `SERVER_GID` | `1000` / `1000` | User of the `server` and `backup` services. |
| `KEYS_UID` / `KEYS_GID` | `1000` / `1000` | User of the `keys` and `cli` services. Keep equal to `SERVER_UID`/`SERVER_GID`, so the server can read the key file the `keys` service writes. |

`keys`, `cli` and `backup` are in the `tools` profile: `docker compose up` does not start them, `docker
compose run --rm <service> ...` does.

## File permissions

| File | Rule |
| :--- | :--- |
| Client `config.toml` | Holds the API key. `init` creates it with mode `0600`. If group or others have any access, `init`, `run`, `sync`, `history` and `restore` print a warning to stderr with the fix (`chmod 600 <path>`). They do not refuse to run. |
| Server `keys.toml` | Must not be accessible by group or others (`chmod 600`). Otherwise the server refuses to start. The `keys` CLI always writes it with mode `0600`. |
| Server `keys/` directory | Must be writable by the user that runs the `keys` service (`KEYS_UID`, default 1000), which creates a lock file there. |
| Synced files | A file that already exists keeps its mode when the client overwrites it. A new file gets `0666` minus the client's umask. File modes are not synced between machines. |

The server re-reads `keys.toml` when it changes, without a restart. If the new file is invalid, the
last valid keys stay active and an error is logged.

## HTTPS rules

- The client accepts `https://` URLs, and `http://` only for `localhost`, `127.0.0.1` and `::1`. Any
  other `http://` URL is rejected at startup.
- The URL must not contain a user name or password in front of the host name. The key goes in
  `api_key`; it is sent as `Authorization: Bearer <key>`.
- The client verifies the server certificate. There is no setting to turn that off.
- The server speaks plain HTTP. Terminate TLS in a reverse proxy in front of it (see
  [operations.md](./operations.md)) and publish the server port only where the proxy can reach it, for
  example `HOST=127.0.0.1` when the proxy runs on the same host.
- If the proxy sets `X-Forwarded-For`, set `TRUST_PROXY_HEADERS=true` so failed logins and client activity
  are recorded with the real source IP. The proxy must then remove any `X-Forwarded-For` sent by the client first.
