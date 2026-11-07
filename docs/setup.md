# Setup

This is the full setup, in order: server, first client key, client install, client config, first
init, systemd user service, and a check that it all works. For the meaning of every setting, see
[configuration.md](./configuration.md). For daily use after setup, see [usage.md](./usage.md).

The examples use `sync.example.com` for the server and `laptop` as the client name. Replace both.

## Prerequisites

- Server: Docker with Docker Compose, or Python 3.12 or newer.
- Client: Linux with Python 3.12 or newer, and [uv](https://docs.astral.sh/uv/) (used below to install the
  command). For the background service, a systemd user session.
- Optional on the client: `notify-send` for desktop notifications about conflicts, and `meld` to resolve
  them from the notification.
- A reverse proxy that terminates HTTPS in front of the server. The server itself speaks plain HTTP, and
  the client only accepts `http://` for `localhost`, `127.0.0.1` and `::1` (see
  [configuration.md](./configuration.md#https-rules)). For a test on one machine, `http://localhost:8000`
  is enough.

Get the code (the server and client are git submodules of this repository):

```bash
git clone --recurse-submodules <repo-url> SyncMe
cd SyncMe
```

## 1. Server

Pick one of the two ways to run the server.

### Option A: Docker Compose (recommended)

Run these in `SyncMe-Server/`:

```bash
cd SyncMe-Server
cp .env.example .env        # docker-compose.yml loads .env, so it must exist
```

Edit `.env` if the defaults do not fit (data paths, port, backup settings). Every variable is described
in [configuration.md](./configuration.md#server-environment-variables).

Create the host directories that Compose mounts, owned by the user the containers run as (uid and gid
1000 by default, see `SERVER_UID`/`KEYS_UID` in [configuration.md](./configuration.md#docker-compose-variables)):

```bash
install -d -o 1000 -g 1000 -m 700 data storage keys backups   # use sudo if you are not uid 1000
```

If `keys/` is not writable by that user, the `keys` service fails with `cannot open lock file`.

### Create the first client key

The server refuses to start without a key file, so create a key before the first start. Each machine
gets its own key; the name is 1-32 characters from `a-z`, `0-9` and `-`, not starting with `-`.

```bash
docker compose run --rm keys add laptop
```

The key is printed once, on stdout, and never logged. Copy it now; you need it in step 4.

### Start the server

```bash
docker compose up -d --build
curl -s localhost:8000/health          # {"status":"ok"}
```

The server listens on port 8000 (`PORT` in `.env`) on all interfaces (`HOST` in `.env`). If the reverse
proxy runs on the same host, set `HOST=127.0.0.1` so only the proxy can reach it.

### Option B: local Python

Run these in `SyncMe-Server/`:

```bash
cd SyncMe-Server
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e .
cp .env.example .env
```

With the values from `.env.example`, the database goes in `./data` and synced files in `./storage`,
relative to the directory you start the server from.

Create the first client key. Without `SYNCME_KEYS_FILE`, it is written to `<DATA_DIR>/keys.toml`
(here `./data/keys.toml`), mode `0600`:

```bash
python -m app.keys add laptop
```

Copy the printed key. Then start the server the same way the Docker image does:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --log-config log_config.json
```

`HOST` and `PORT` in `.env` are only used by Docker Compose; in a local run, the `--host` and `--port`
options of `uvicorn` decide. Check it in another shell:

```bash
curl -s localhost:8000/health          # {"status":"ok"}
```

### HTTPS

Put a reverse proxy with a valid certificate in front of the server, so clients can reach it as
`https://sync.example.com`. See [operations.md](./operations.md) for an HAProxy example.

## 2. More client keys

Create one key per machine, on the server:

```bash
docker compose run --rm keys add workstation     # Docker Compose
python -m app.keys add workstation               # local Python
```

Listing and revoking keys is described in [operations.md](./operations.md).

## 3. Install the client

On each client machine, in `SyncMe-Client/`:

```bash
cd SyncMe-Client
uv tool install --editable .
command -v syncme-client                       # expect ~/.local/bin/syncme-client
```

The systemd unit in step 6 runs `%h/.local/bin/syncme-client`. If the command lives somewhere else,
change `ExecStart` in the unit.

## 4. Configure the client

The first `init` creates the config file and then stops, because there is no key yet. This is expected:

```bash
syncme-client init
# Error: No API key configured. Create one on the server with ...
```

It writes `~/.config/SyncMe/config.toml` with mode `0600` (or the path in `SYNCME_CONFIG_PATH`).
Edit it:

```bash
"${EDITOR:-vi}" ~/.config/SyncMe/config.toml
```

A minimal config that syncs one directory:

```toml
[server]
url = "https://sync.example.com"
api_key = "<the key printed by keys add>"
client_id = "laptop"

[[directories]]
name = "notes"
local_path = "~/Sync/notes"
conflict_strategy = "ask"
```

- `url` must be `https://`, except `http://localhost:8000` (or `127.0.0.1`, `::1`) for a test on the
  server machine.
- `api_key` is used exactly as written: no spaces or line breaks around it.
- `name` is the workspace on the server. Use the same name on every machine that should share the
  directory.
- The directory is created if it does not exist.

To sync single files (dotfiles) as well, add `[[files]]` blocks. All fields, `.smignore` and the
environment variables are in [configuration.md](./configuration.md).

If the file was created some other way, make sure only you can read it; the client warns otherwise:

```bash
chmod 600 ~/.config/SyncMe/config.toml
```

## 5. First init

```bash
syncme-client init
```

`init` does the initial sync of every configured directory and file workspace and prints a summary per
workspace (uploaded, downloaded, conflicts, unchanged, failed). To initialize only one workspace, use
`-d <name>`.

When a file exists both locally and on the server with different content, `init` asks what to do
(server wins, local wins, or keep both). The answers and `--conflict-strategy` are described in
[usage.md](./usage.md#init).

Run `init` on the machine that already has the files first, then on the others.

## 6. Run as a systemd user service

The unit file is `SyncMe-Client/systemd/syncme-client.service`. It runs `syncme-client run`, restarts
on failure after 5 seconds, and does not restart on exit code 78 (the server rejected the key).

Install it, in `SyncMe-Client/`. Linking keeps it current when you update the repository; a copy does
not:

```bash
mkdir -p ~/.config/systemd/user
ln -sf "$(pwd)/systemd/syncme-client.service" ~/.config/systemd/user/syncme-client.service
# or: cp systemd/syncme-client.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now syncme-client.service
```

`run` refuses to start for a workspace that has not been through `init`.

To keep the service running when you are logged out, and to start it at boot:

```bash
loginctl enable-linger "$USER"
```

## 7. Verify it works

On the server:

```bash
curl -s localhost:8000/health                  # {"status":"ok"}
docker compose run --rm cli clients            # registered and connected clients
# local Python: python -m app.cli clients
```

On the client:

```bash
systemctl --user status syncme-client.service  # active (running)
journalctl --user -u syncme-client.service -f  # daemon log
syncme-client status                           # [notes] Tracking N files.
syncme-client targets                          # what is configured, and whether each path exists
```

Create a file in the synced directory. The log shows `Local changes detected` and then
`Uploaded <file> (rev N)`. A second machine with the same workspace name gets the file from the server's
event stream, or at the latest at the next poll (`poll_interval_seconds`, default 300).

If the service stopped with status 78, the server rejected the key: put a new key in `api_key` and run
`systemctl --user restart syncme-client`. Other exit codes are listed in [usage.md](./usage.md).
