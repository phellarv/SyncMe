# Server operations

This page covers running the server after it is set up: client keys, status, history pruning, backup and restore, permissions, limits, a reverse proxy, and upgrades. For the first installation see [setup.md](./setup.md); for every environment variable see [configuration.md](./configuration.md).

## Where the commands run

There are two command-line tools on the server: `python -m app.keys` (client keys) and `python -m app.cli` (status, prune, backup, restore).

With Docker Compose, run them as one-off containers from the directory that holds `docker-compose.yml`. The tool services are in the `tools` profile, so `docker compose up` does not start them:

| Service | Runs | Mounts | Runs as | Use it for |
| :--- | :--- | :--- | :--- | :--- |
| `keys` | `python -m app.keys` | key directory (read-write) | `KEYS_UID:KEYS_GID` (default `1000:1000`) | `add`, `list`, `revoke` |
| `cli` | `python -m app.cli` | data (read-write), storage and keys (read-only) | `SERVER_UID:SERVER_GID` (default `1000:1000`) | `clients`, `status`, `client status` |
| `backup` | `python -m app.cli` | data, storage, keys and the backup directory (all read-write); reads `.env` | `SERVER_UID:SERVER_GID` (default `1000:1000`) | `prune`, `backup`, `verify-backup`, `restore` |

```bash
docker compose run --rm keys list
docker compose run --rm cli status
docker compose run --rm backup backup
```

`prune` must go through the `backup` service: the `cli` service mounts storage read-only, and prune refuses to run when it cannot write there.

Without Docker, run the same modules from the `SyncMe-Server` directory with its virtual environment active, so they read the same `.env` as the server:

```bash
python -m app.keys list
python -m app.cli status
```

## Client keys

Every client has its own key. Keys live in a TOML file: `SYNCME_KEYS_FILE` if set, otherwise `<DATA_DIR>/keys.toml`. Docker Compose sets it to `keys/keys.toml` on the host (the `KEYS_DIR` directory, default `./keys`).

```bash
docker compose run --rm keys add laptop      # prints the new key once
docker compose run --rm keys list            # names and creation dates, never keys
docker compose run --rm keys revoke laptop
```

- `add <name>` creates a random key, stores it and prints it once on standard output. It is not logged anywhere. Copy it into the client's `api_key` (see [configuration.md](./configuration.md)).
- Client names: `a-z`, `0-9` and `-`, 1 to 32 characters, not starting with `-`.
- `revoke <name>` removes the key. It refuses to remove the last one; add a new key first.
- The server re-reads the key file when it changes, so `add` and `revoke` take effect without a restart. A revoked client gets HTTP 401, its open event streams close within 15 seconds, and its daemon stops with exit code 78.
- If the edited file is invalid, the server keeps the last valid set of keys and logs an error. At startup, a missing or invalid key file stops the server.
- The file must not be readable by group or others (mode `0600`); the server refuses it otherwise. The tool writes it atomically with mode `0600`. Comments in the file are not kept.
- The `keys` service must be able to write the key directory. If Docker created `keys/` as root, the tool fails with `cannot open lock file`. Create the directory for uid 1000 (or your `KEYS_UID`) before the first `add`:

  ```bash
  install -d -o 1000 -g 1000 -m 700 keys
  ```

- `SYNCME_API_KEY` (the old single shared key) is no longer supported. If it is still set, the server refuses to start.

## Status and telemetry

```bash
docker compose run --rm cli clients
docker compose run --rm cli status
docker compose run --rm cli client status laptop
```

- `clients`: every client from the key file and every client the database has seen, with status, last seen time, last IP and the workspaces it used. Status is `Online (SSE)` (an open event stream, or seen in the last 2 minutes), `Idle (<n>m ago)` or `Idle (<n>h ago)` (within a day), `Offline (<n>d ago)`, or `Never connected`.
- `status`: one row per workspace with the current revision, file count, total size, last change, the client that made it, and how far each client lags behind (`all synced`, or `<client> (-<n>)`).
- `client status <name>`: creation date, status and last IP of one client, its revision per workspace compared with the server's, and its last 10 uploads or deletions. Exits 1 if the client is unknown.

The last IP is the address of the connection, or the first valid IP address in `X-Forwarded-For` when `TRUST_PROXY_HEADERS=true` (malformed or non-IP values are ignored and fall back to the peer address; see [Reverse proxy](#reverse-proxy)).

`GET /health` answers `{"status": "ok"}` without a key while the database is reachable, and 503 otherwise. The Docker Compose health check uses it. Server logs:

```bash
docker compose logs -f server
```

## Pruning history

The server keeps every version of every file and every deleted file until `prune` removes them. Nothing prunes automatically, and every backup contains the whole history.

```bash
docker compose run --rm backup prune --keep-days 14 --archive-days 14
docker compose run --rm backup prune --keep-versions 10
```

- `--keep-days N`: keeps every version from the last N days, plus per file the newest version older than that (the state N days ago) and the current version. Any state from the last N days stays restorable, including a file deleted in that time.
- `--keep-versions N` (default 10, at least 1): keeps the newest N versions of each file. Deletions do not push out content: the newest N content versions are kept as well, and the current version always stays. Cannot be combined with `--keep-days`.
- `--archive-days N`: deletes server-side copies of deleted files that are older than N days.
- Content that no remaining version refers to is deleted from storage.
- It prints `Pruned <n> old version record(s), <n> unreferenced CAS object(s), <n> archive file(s).`

Prune is safe while the server runs. Do not run it at the same time as a backup: a prune that deletes content during a backup makes that backup fail. Run prune first and then the backup, as the systemd timer below does.

## Backup

`backup` writes one archive with the whole server state while the server keeps running: a snapshot of the SQLite database, all stored content, the live workspace files, and the server-side copies of deleted files.

Create the backup directory once, owned by the user the `backup` service runs as (Docker would otherwise create it as root):

```bash
install -d -o 1000 -g 1000 -m 700 backups
```

Then:

```bash
docker compose run --rm backup backup                  # into BACKUP_DIR (mounted at /backups)
docker compose run --rm backup backup --keep 14        # keep only the newest 14 archives
docker compose run --rm backup backup --include-keys   # also back up keys.toml
docker compose run --rm backup verify-backup /backups/syncme-backup-20261105T031500Z.tar.gz
```

Without Docker:

```bash
python -m app.cli backup --dest ./backups
python -m app.cli verify-backup ./backups/syncme-backup-20261105T031500Z.tar.gz
```

- **Destination:** `--dest`, or `BACKUP_DIR`. There is no default; without either the command fails. The directory must exist. With Docker Compose, `BACKUP_DIR` on the host is mounted at `/backups` (default `./backups`).
- **Output:** `syncme-backup-<UTC time>.tar.gz` with mode `0600`. The archive is read back and checked (layout, SHA-256 of every stored object, every object the database needs, and `manifest.json` <= 1 MiB; the temporary database copy is staged next to the archive when writable instead of `/tmp`) before it gets its final name. The archive is not encrypted.
- **Retention:** `--keep N`, or `BACKUP_KEEP`, deletes all but the newest N archives after the new one is verified. `0` keeps all. Only files named like `syncme-backup-<UTC time>.tar.gz` are deleted.
- **Keys:** `keys.toml` is left out unless you pass `--include-keys`. It holds every client key in plain text, so such an archive is as sensitive as the key file.
- **Off-site:** a backup on the same disk as the data does not survive a disk failure. Point `BACKUP_DIR` at another disk, or copy the archives off the machine.
- If a prune runs at the same time, the backup fails with a message saying so. Run it again.
- Files a restore would reject (for example a directory under `workspaces/` with an invalid workspace id) are skipped with a warning instead of failing the backup. Symlinks are not followed; hard links are stored as separate copies.
- Workspace files are copied after the database snapshot, so a file changed during the backup can differ from its row. Restore fixes that (see below).
- `verify-backup` checks an archive without restoring it and prints `OK: backup from <time> (<workspace>@<revision>, ...; keys included: <True|False>)`, or an error and exit code 1.

### Nightly backup with systemd

`SyncMe-Server/systemd/` has a service and a timer. Every night at 03:15 (plus a random delay of up to 15 minutes) the service runs:

```bash
docker compose run --rm backup prune --keep-days 14 --archive-days 14
docker compose run --rm backup backup
```

A failed prune does not skip the backup. Rebuild tool images explicitly on upgrade with `docker compose --profile tools build`. `Persistent=true` makes a run that was missed while the machine was off happen at the next boot.

Install it:

1. Edit `WorkingDirectory=` in `systemd/syncme-backup.service` to the directory that holds `docker-compose.yml` and `.env` (the file ships with `/opt/SyncMe-Server`). Change the prune options there if you want a different history window.
2. Install and start the timer:

   ```bash
   sudo cp systemd/syncme-backup.* /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now syncme-backup.timer
   ```

3. Check it:

   ```bash
   systemctl list-timers syncme-backup.timer
   journalctl -u syncme-backup.service
   ```

Set `BACKUP_DIR` (a host path) and `BACKUP_KEEP` in `.env`: Docker Compose mounts `BACKUP_DIR` at `/backups` and passes `BACKUP_KEEP` to the `backup` service (`0`, keep all, if unset).

## Restore

The server must be stopped. While it runs it holds a lock next to the database (`server_state.db.lock`), and `restore` refuses to start. While `restore` runs, a server that is started refuses to start.

```bash
docker compose stop server
docker compose run --rm backup restore /backups/syncme-backup-20261105T031500Z.tar.gz --force
docker compose start server
```

Without Docker, stop the server process, then run `python -m app.cli restore <archive> --force`.

- The archive is verified completely before anything is changed.
- If data exists already, `restore` needs `--force`. The existing database, stored content, workspace files and deleted-file copies are not deleted: they are moved to a `.pre-restore-<UTC time>/` directory next to each of them. The command prints every path it moved. Delete those directories yourself once the restore is confirmed.
- `--include-keys` also restores `keys.toml`, if the archive contains it (otherwise the restore fails). Without it the current key file is left alone. The restored database and `keys.toml` get mode `0600`.
- Restore refuses a layout in which one storage directory lies inside another (for example `ARCHIVE_DIR` inside the workspaces directory).
- Revision numbers are never reused. Each workspace continues from the higher of the backup's and the replaced database's revision. A workspace with no usable current revision (no database, or a damaged one) jumps 1,000,000 revisions ahead.
- Workspace files that differ from the database snapshot are rewritten from stored content, and the command reports how many.

After the restore, changes clients made after the backup exist only on those clients. Once the server runs again, run on every client:

```bash
syncme-client init --conflict-strategy local   # push the client's copy where they differ
syncme-client init --conflict-strategy both    # or keep both versions
```

`init` asks before it re-runs on an initialized workspace, and asks for each conflict with the strategy as the default answer (see [usage.md](./usage.md#init)).

## Running as non-root

The image runs as uid/gid 1000 (user `app`). `docker-compose.yml` runs the `server`, `cli` and `backup` services as `SERVER_UID:SERVER_GID`, and the `keys` service as `KEYS_UID:KEYS_GID`, all defaulting to 1000. Every service has a read-only root filesystem (only `/tmp`, a tmpfs, and the mounted directories are writable), drops all Linux capabilities and sets `no-new-privileges`.

- The data, storage, key and backup directories must be writable by that uid. Data created by an older, root-running install is owned by root: `chown -R` it to the uid before the first start.
- Keep `KEYS_UID:KEYS_GID` equal to `SERVER_UID:SERVER_GID`. The key file has mode `0600`, so the server can only read it when it runs as the same user that wrote it.
- To run as another user (for example the owner of an NFS export), set `SERVER_UID`, `SERVER_GID`, `KEYS_UID` and `KEYS_GID` in `.env`. On NFS, that uid must be allowed to write to the export.
- Setting the uids to 0 is not enough to run as root again: with all capabilities dropped, root cannot read files owned by uid 1000. Change the owner of the files back as well.

## Limits

| What | Limit | Answer when exceeded |
| :--- | :--- | :--- |
| Upload size | `MAX_UPLOAD_BYTES`, default 256 MiB; checked on `Content-Length` and on the bytes received | `413` |
| Event streams | `MAX_SUBSCRIBERS_PER_CLIENT`, default 10 open streams per client name | `429` |
| Events queued per stream | `QUEUE_MAXSIZE`, default 100; a client that falls behind has its stream closed and reconnects | stream ends |
| Path component | 230 bytes (UTF-8) | `400` |
| Whole path | 3500 bytes | `400` |
| Reserved names | components starting with `.syncme-upload-`, and conflict-copy names (`<name>.conflict.<digits>...`) | `400` |
| Workspace id | 1 to 64 characters from `A-Z a-z 0-9 . _ -`, starting with a letter or digit; `objects` and `archive` are reserved | `400` |
| Path that collides with an existing file or directory | | `409` |
| `If-Match` header | a revision of 1 to 18 digits: `3`, `"3"` or `W/"3"` | `400` |
| Restore request body | 64 KiB | `413` |
| History listing | `limit` 1 to 1000 | `422` |
| State request | `since_revision` 0 to 2^62 | `422` |

A rejected upload leaves no file and no database row behind.

## Reverse proxy

Clients only accept an `https://` server URL (plain `http://` only for `localhost`, `127.0.0.1` and `::1`), so something must terminate TLS in front of the server. The server itself speaks plain HTTP on `PORT` (default 8000).

- **Client IP:** by default the server logs and records the address of the connection, which behind a proxy is the proxy. Set `TRUST_PROXY_HEADERS=true` to use the first `X-Forwarded-For` entry instead if it parses as a valid IP address (invalid values fall back to the peer address; it appears in failed-login log lines and in `cli clients`). Only do this when the proxy replaces any `X-Forwarded-For` the client sent, or a client can put any address there.
- **Event streams:** each client keeps one long-lived `GET .../events` request open per workspace. With no events, the server sends a keepalive every 15 seconds, so proxy idle timeouts must be longer than that.
- **Uploads:** the server enforces `MAX_UPLOAD_BYTES` itself. A proxy body limit must not be lower, or large files fail.
- **Errors:** a 401 from the server stops the client daemon (exit code 78). A 403 or other denial from the proxy is treated as an ordinary error and retried.

An HAProxy starting point. It is not tested here; add your own `bind`, TLS certificate and backend:

```haproxy
frontend syncme
    # the server trusts the first X-Forwarded-For entry with TRUST_PROXY_HEADERS=true: drop any the client sent
    http-request del-header X-Forwarded-For
    option forwardfor
```

The client URL is then `https://sync.example.com`.

## Upgrading

### Server with Docker Compose

```bash
git pull
docker compose --profile tools build   # server and the keys, cli and backup tool images
docker compose up -d server
```

`docker compose build` and `up --build` without `--profile tools` rebuild only the `server`, and `docker compose run` reuses an existing image. A stale tool image runs old code, which shows up as errors like `unrecognized arguments`. Always run `docker compose --profile tools build` after upgrading so `keys`, `cli` and `backup` (including the systemd backup timer) use the new image.

If `systemd/syncme-backup.*` changed, copy the files to `/etc/systemd/system/` again (keeping your `WorkingDirectory=`) and run `sudo systemctl daemon-reload`.

### From a shared key to per-client keys

Older versions used one shared key, `SYNCME_API_KEY`. The server now refuses to start while that variable is set. To move over:

1. Remove `SYNCME_API_KEY` from `.env` and the environment of the server.
2. Create a key per machine with `keys add <name>` (see [Client keys](#client-keys)).
3. On each client, set the new key in `api_key` (or `SYNCME_API_KEY` on the client), make sure `url` starts with `https://`, and run `systemctl --user restart syncme-client.service`.

### Server without Docker

Update the checkout, update the dependencies in the virtual environment the same way you installed them (see [setup.md](./setup.md)), and restart the server process.

### Client

1. Update the checkout and reinstall `syncme-client` the same way you installed it (see [setup.md](./setup.md)).
2. Refresh the systemd unit. A copied unit in `~/.config/systemd/user/` does not change when the repository does; settings added later (such as `RestartPreventExitStatus=78`) only apply after you copy it again:

   ```bash
   cp systemd/syncme-client.service ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user restart syncme-client.service
   ```

   A symlinked unit is current on disk, but still needs the `daemon-reload` and restart.
3. Check what systemd has loaded:

   ```bash
   systemctl --user show -p RestartPreventExitStatus syncme-client.service
   ```
