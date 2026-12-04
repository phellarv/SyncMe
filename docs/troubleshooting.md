# Troubleshooting and FAQ

This page lists the errors and warnings SyncMe prints, what causes them, and what to do. Each heading
is the symptom or the message as the program prints it; `<...>` marks a part that is filled in. For how
things work, see [How SyncMe works](./reference.md); for commands, see [Daily use](./usage.md) and
[Server operations](./operations.md).

## Where to look

| What | Command |
| :--- | :--- |
| Client daemon log | `journalctl --user -u syncme-client.service -f` |
| Client service state and last exit code | `systemctl --user status syncme-client.service` |
| Server log (Docker Compose) | `docker compose logs -f server` |
| Clients and their last contact | `docker compose run --rm cli clients` |
| Workspace revisions and client lag | `docker compose run --rm cli status` |

Client log lines start with `[<label>]`: the name of the local directory for a `[[directories]]` entry,
or the workspace name for a `[[files]]` group. A few download and upload warnings have no label.

## Client won't start

### `Error: No API key configured. Create one on the server with ...`

Cause: `api_key` is empty, or still the old placeholder `default_token`. `init` writes a default config
with an empty key the first time it runs, so the first `init` ends here unless `SYNCME_API_KEY` is set.

Fix: create a key on the server, put it in the `[server]` section of `~/.config/SyncMe/config.toml`
(or in `SYNCME_API_KEY`), and run the command again:

```bash
docker compose run --rm keys add laptop      # on the server
syncme-client init                           # on the client
```

See [Configuration: `[server]`](./configuration.md#server).

### `Error: The configured API key contains characters that are not allowed: ...`

Cause: the key has a space, tab, line break or non-ASCII character in it. The key is used exactly as
written and never trimmed, so a trailing newline from a copy and paste is enough.

Fix: edit `api_key` so the quotes contain only the key. The message never shows the key itself.

### `Error: Server URL '<origin>' must use https:// (plain http:// is only allowed for localhost).`

Cause: `url` uses `http://` for a host other than `localhost`, `127.0.0.1` or `::1`.

Fix: put a TLS-terminating reverse proxy in front of the server and use its `https://` URL. See
[HTTPS rules](./configuration.md#https-rules) and [Reverse proxy](./operations.md#reverse-proxy).

### `Error: Server URL is not a valid https:// URL (check the scheme, host name and port, ...)`

Cause: `url` cannot be parsed: a bad port, an unbalanced IPv6 bracket, a space or a control character.

Fix: correct `url` in the `[server]` section, or `SYNCME_SERVER_URL` if that is set.

### `Error: Server URL must be an https:// URL without a user name or password in front of the host name. ...`

Cause: `url` has the form `https://<user>:<password>@<host>`.

Fix: remove the `<user>:<password>@` part. The key belongs in `api_key`; it is sent as a Bearer token.

### `Error: client_id must be 1-64 characters from A-Z a-z 0-9 . _ -`

Cause: `client_id` (or `SYNCME_CLIENT_ID`) is empty, too long, or has other characters.

Fix: use for example the host name: `client_id = "laptop"`.

### A Python traceback ending in `ConfigError` or a TOML error

The config file is read when `syncme-client` starts, before any command runs, so these errors show up
as a traceback for every command, including `targets` and `status`. The end of the traceback names the
problem:

| Error in the traceback | Cause and fix |
| :--- | :--- |
| `tomllib.TOMLDecodeError: <message> (at line <n>, column <n>)` | Syntax error in `config.toml`. Fix the line named. |
| `client.config.ConfigError: Duplicate directory workspace name: <name>` | Two `[[directories]]` blocks have the same `name`. Rename one. |
| `client.config.ConfigError: File workspace '<name>' collides with directory workspace of the same name` | A `[[files]]` `workspace` equals a `[[directories]]` `name`. Rename one. |
| `client.config.ConfigError: Duplicate remote_path '<path>' in workspace '<name>'` | Two `[[files]]` in one workspace map to the same server path (by default the file name). Set different `remote_path` values. |
| `pydantic_core._pydantic_core.ValidationError: 1 validation error for ClientConfig`, followed by `Value error, exception patterns cannot start with '!'` | An `exceptions` entry starts with `!`. Negation is not supported; remove the entry. |

See [Configuration](./configuration.md#files) for the rules.

### `Warning: config file <path> is accessible by group or others (mode <mode>); run: chmod 600 <path>`

Cause: the config file holds the API key and can be read by other users. This is a warning; the command
still runs.

Fix:

```bash
chmod 600 ~/.config/SyncMe/config.toml
```

### `Error: SyncMe is not initialized for directory '<name>'. Please run 'syncme-client init' first.`

Cause: `run` or `sync` found a workspace without a completed `init`. This also happens after you add a
new `[[directories]]` or `[[files]]` block to the config: every workspace needs its own `init`.

Fix:

```bash
syncme-client init -d <name>
systemctl --user restart syncme-client.service
```

### `Directory '<name>' not found in config.`

Cause: `-d <name>` does not match any `[[directories]]` `name` or `[[files]]` `workspace`. The command
then does nothing and exits with code 0, so a service started with a misspelled `-d` stops without an
error and systemd does not restart it.

Fix: check the names with `syncme-client targets` and correct the `-d` value.

### `Multiple directories found. Please specify --directory for restore.`

Cause: `archive restore` was run without `-d` while more than one workspace is configured.

Fix: add `-d <name>`. See [Archive](./usage.md#archive).

### The service restarts every 5 seconds

Cause: the daemon exits with an error that is not exit code 78, for example because the first
reconcile failed (server unreachable) or the file watcher of a directory workspace could not start.
The unit has `Restart=on-failure` and `RestartSec=5`. The reason is in the log just before each exit.

Fix: read the log, fix the cause shown there, and check the server is reachable from the client:

```bash
journalctl --user -u syncme-client.service -n 50
curl https://sync.example.com/health
```

`/health` needs no key and answers `{"status": "ok"}`. If the traceback comes from the watcher, the
system may have run out of inotify watches (a directory workspace watches every subdirectory). That
limit is the kernel setting `fs.inotify.max_user_watches`. A `[[files]]` group only prints
`[<workspace>] Warning: failed to watch <directory>: <error>` and carries on without that watch.

## Auth and keys

### `Error: the server rejected the API key (HTTP 401). The key may have been revoked: ...`

Cause: the server does not know the key: it was revoked, mistyped, or belongs to another server. The
client exits with code 78, and the systemd unit (`RestartPreventExitStatus=78`) does not restart it.
The server logs `authentication failed from '<ip>'` for each attempt.

Fix: get a new key from the server operator, put it in `api_key`, then:

```bash
systemctl --user restart syncme-client.service
```

If the service keeps restarting instead of stopping on 78, the installed unit is older than the
repository copy; see [Upgrading: Client](./operations.md#client).

### HTTP 403 in the client log

Cause: a 403 never comes from the SyncMe server. It is a deny rule in a proxy, firewall or load
balancer in front of it. The client treats it as an ordinary error and keeps retrying.

Fix: check the proxy configuration. See [Reverse proxy](./operations.md#reverse-proxy).

### `error: cannot open lock file <dir>/.keys.lock: Permission denied. The key directory must be writable by uid <uid> ...`

Cause: `keys add` or `keys revoke` cannot write the key directory, usually because Docker created
`keys/` as root.

Fix:

```bash
install -d -o 1000 -g 1000 -m 700 keys
```

See [Client keys](./operations.md#client-keys).

### `error: refusing to revoke the last client: ...`

Cause: removing the last key would leave an empty key file, which the server treats as invalid.

Fix: add the new key first, then revoke the old one.

### `error: invalid client name '<name>' (allowed: a-z, 0-9 and '-', 1-32 characters, not starting with '-')`

Fix: pick a name that fits the rule, for example `laptop` or `work-pc`.

### `ignoring invalid key file: <message>` in the server log

Cause: `keys.toml` changed while the server runs, and the new content is invalid. The server keeps the
last valid set of keys. The message is one of the key-file errors listed under
[Server startup](#server-startup).

Fix: correct the file by hand. The `keys` tool reads the file before it changes it, so `keys add` and
`keys revoke` fail with the same error until the file is valid again.

## Sync and conflicts

### A `<name>.conflict.<unix time><extension>` file appeared

Cause: the file changed on this machine and on another one (or on the server) since the last sync.
The client kept your copy under the `.conflict` name and put the server version in place.

Fix:

```bash
syncme-client conflicts list
syncme-client conflicts resolve
```

See [Conflicts](./usage.md#conflicts). Deleting the `.conflict` file by hand also clears the conflict
and keeps the server version.

### `[Notifications] Conflict notification error on <path>: <error>`

Cause: the desktop notification for a conflict failed, for example because `notify-send` or `meld` is
not installed. The conflict itself is recorded.

Fix: resolve it from a terminal with `syncme-client conflicts resolve`, or install `notify-send` and
`meld`.

### `[<label>] Warning: mass deletion threshold exceeded (<n>/<n> files missing), skipping local deletion pass to prevent catastrophic data loss`

Cause: in a directory workspace with 5 or more tracked files, more than half are missing locally. This
usually means the directory was moved, emptied, or is an unmounted drive. Nothing is deleted on the
server.

Fix: put the files back (mount the drive, restore the directory). If you really meant to delete most of
the files, delete them in steps: the check applies to each reconcile, so a step that leaves more than
half of the tracked files in place is sent to the server.

### `[<label>] Warning: sync directory does not exist or is not a directory, aborting reconcile`

Cause: `local_path` is missing, for example an unmounted drive.

Fix: mount or recreate the directory. The commands create it at start, so this shows up when it
disappears while the daemon runs.

### `[<label>] Warning: not deleting '<path>': the server deleted it, but the local file changed since the last sync (kept as is)`

Cause: another machine deleted the file while you edited it here. Your edit wins: it is uploaded again
as a new revision.

Fix: nothing. Delete the file again if the deletion was what you wanted.

### `[<label>] Warning: not deleting '<path>': the server deleted it, but the local file is not tracked here (kept as is)`

Cause: a file with that name exists locally but was never synced from this machine.

Fix: nothing; the file is left alone. Delete or rename it yourself if it is not needed.

### `[<label>] Warning: hash mismatch for <path>, not written`

Cause: the downloaded content does not match the SHA-256 the server listed. Either the file changed on
the server between the state request and the download (the next reconcile fetches it again), or files
under the server's `workspaces/` directory were changed by hand, so disk and database disagree.

Fix: if it repeats, restart the server: startup indexing records files changed on disk (see
[Server startup](./reference.md#server-startup)).

```bash
docker compose restart server
```

### `[<label>] Warning: <n> entries will be retried on the next reconcile; server revision not advanced`

Cause: some server changes could not be applied (network error, HTTP error, hash mismatch, local I/O
error). The client asks for the same changes again on the next pass. The warnings before this line say
which files failed.

Fix: fix the cause in those warnings. Nothing is lost while the line repeats.

### `[<label>] Warning: skipping unsafe path from server: <reason>`

Cause: `safe_join` in `SyncMe-Client/client/pathsafe.py` rejected a path from the server. The reason is
`unsafe path: '<path>'` (not a canonical relative path: empty, `.` or `..` parts, a leading or doubled
`/`, a backslash or a NUL byte), or `path escapes sync root: '<path>'` (the real location of the parent
directory is outside the local directory, for example because a local subdirectory is a symlink that
points elsewhere). The client never writes such a path.

Fix: for `path escapes sync root`, check the local directory for a symlinked subdirectory on that path.

### A file never reaches the server, and the log says nothing

Possible causes, in order:

1. It is ignored: by the built-in list (`.smignore`, `.syncme/`, `.git/`, `*.conflict.*`,
   `.syncme-tmp-*`, `.syncme-upload-*`), by `.smignore` in the directory root, or by `exceptions`.
   Note that `app.conflict.json` matches `*.conflict.*`. See
   [Ignoring files](./configuration.md#ignoring-files-smignore-and-exceptions).
2. It is a symlink and `replace_symlinks` is `false`, or it lies under a symlinked directory (those are
   never walked).
3. Its path clashes with the server: for example the file is `notes/a` here, and another machine
   synced a file called `notes`. The server answers `409` (`Path conflicts with an existing file or
   directory`) and the client does not log it. Rename one of the two.

Check what is configured with `syncme-client targets`, and whether the server has it with
`syncme-client history <file>`.

### `[<label>] Warning: upload of <path> failed: HTTP <code>`

| Code | Cause | Fix |
| :--- | :--- | :--- |
| `400` | Path component over 230 bytes, whole path over 3500 bytes, or a reserved name | Rename the file, or ignore it in `.smignore` |
| `413` | File larger than `MAX_UPLOAD_BYTES` (default 256 MiB), or a proxy body limit | Raise `MAX_UPLOAD_BYTES` on the server and the proxy limit, or ignore the file |
| `5xx` | Server or proxy error | See the server log |

The upload is tried again on every reconcile. See [Limits](./operations.md#limits).

### `Error fetching history: <error>` or `Error restoring file: <error>`

Cause: the history or restore request failed: server unreachable, a revision that does not exist
(`404`), or a file changed since you looked (`409`).

Fix: run `syncme-client history <file>` again and pick a revision from the list. See
[History and restore](./usage.md#history-and-restore).

### `File <path> is not in any configured sync directory.`

Cause: `history` or `restore` was given a path outside every `[[directories]]` entry, and not equal to
the `local_path` of a `[[files]]` entry.

Fix: use the local path of the file as configured. Relative paths are resolved against the current
directory.

## Server startup

A key-file problem or a running restore stops the server during startup. With Docker Compose the
container exits; the message is in `docker compose logs server`.

### `SYNCME_API_KEY is no longer supported: create per-client keys with ...`

Cause: the old shared key variable is still set in the server's environment or `.env`.

Fix: remove it and create per-client keys. See
[From a shared key to per-client keys](./operations.md#from-a-shared-key-to-per-client-keys).

### `key file not found: <path>`

Cause: no key file at `SYNCME_KEYS_FILE`, or at `<DATA_DIR>/keys.toml` when that is not set. Docker
Compose sets it to `/keys/keys.toml`, which is `<KEYS_DIR>/keys.toml` on the host.

Fix: create the first key:

```bash
docker compose run --rm keys add laptop
```

### `key file <path> must not be accessible by group or others (chmod 600)`

Fix:

```bash
chmod 600 keys/keys.toml
```

### `key file <path> is not accessible: Permission denied` or `key file <path> is not readable: Permission denied`

Cause: the server runs as a different user than the one that wrote the file. The file has mode `0600`,
so only its owner can read it.

Fix: keep `KEYS_UID:KEYS_GID` equal to `SERVER_UID:SERVER_GID`, or `chown` the key directory and file to
the server's uid. See [Running as non-root](./operations.md#running-as-non-root).

### Other key-file errors

The `keys` tool reads the file before it changes it, so `keys add` and `keys revoke` fail with the same
message. Correct the file by hand, or move it aside and create a new one with `keys add <name>` for every
client; each of those clients then needs its new key in `api_key`.

| Message | Cause |
| :--- | :--- |
| `key file <path> is not valid TOML: <error>` | Syntax error at the position named. |
| `key file <path> is not valid UTF-8` | The file has bytes that are not UTF-8. |
| `key file <path> defines no clients` | No `[clients]` table, or an empty one. |
| `invalid client name '<name>' (allowed: a-z, 0-9 and '-', 1-32 characters, not starting with '-')` | A client name in the file breaks the naming rule. |
| `client '<name>': key is missing or shorter than 32 characters, or contains whitespace or non-ASCII characters` | That client's `key` is missing or malformed. |
| `two clients share the same key` | Two entries have the same `key`; give one of them a new key. |

### `a restore of the server state is in progress; start the server when it has finished`

Cause: `cli restore` holds the lock on `server_state.db.lock`.

Fix: wait for the restore to finish, then start the server.

### `WARNING: index_existing_files: skipping <kind> '<name>': <reason>`

Cause: startup indexing found something under `workspaces/` it cannot record: a directory whose name
is not a valid workspace id, or a file whose path is invalid, cannot be encoded as UTF-8, or resolves
outside its workspace directory. The server starts anyway; the entry is not synced.

Fix: rename or remove the entry on the server disk. See [Server startup](./reference.md#server-startup).

### `unrecognized arguments` from a `keys`, `cli` or `backup` command

Cause: the tool image is older than the checkout. `docker compose build` without the profile only
rebuilds `server`.

Fix:

```bash
docker compose --profile tools build
```

## Backup and restore

### `error: no backup destination: pass --dest or set BACKUP_DIR`

Fix: set `BACKUP_DIR` in `.env` (Docker Compose mounts it at `/backups`), or pass `--dest <dir>`.

### `error: backup failed: backup destination <dir> is not a directory`

Cause: the directory does not exist, or the path is not a directory.

Fix: create it, owned by the user the `backup` service runs as (default uid 1000):

```bash
install -d -o 1000 -g 1000 -m 700 backups
```

### `error: backup failed: no server database at <path>; nothing to back up`

Cause: the tool looks for the database at another path than the server uses, or the server never ran.

Fix: run backups through the `backup` service, which reads `.env` like the server. See
[Where the commands run](./operations.md#where-the-commands-run).

### `error: backup failed: <n> CAS object(s) referenced by the database are missing (was a prune running at the same time?); retry the backup`

Cause: a prune deleted stored content while the backup ran.

Fix: run the backup again. Schedule prune before backup, as the shipped systemd timer does. See
[Backup](./operations.md#backup).

### `error: failed to prune storage: Storage directory '<path>' is not writable`

Cause: prune was run through the `cli` service, which mounts storage read-only.

Fix: use the `backup` service:

```bash
docker compose run --rm backup prune --keep-days 14 --archive-days 14
```

### `error: restore failed: the server is running (it holds the state lock); stop it before restoring`

Fix:

```bash
docker compose stop server
docker compose run --rm backup restore /backups/<archive>.tar.gz --force
docker compose start server
```

### `error: restore failed: existing data at <paths>; pass --force to move it aside and restore`

Cause: data exists already. `restore` does not replace it without `--force`, and never deletes it.

Fix: add `--force`. The old data is moved to `.pre-restore-<UTC time>/` directories; the command prints
each path. Delete them once the restore is confirmed. See [Restore](./operations.md#restore).

### `error: restore failed: the backup contains no keys file (it was made without --include-keys)`

Fix: run the restore without `--include-keys`; the current key file stays as it is.

### `error: restore failed: <dir> is inside <dir>; restore does not support nested storage directories`

Cause: one storage path lies inside another, for example `ARCHIVE_DIR` inside the workspaces directory.

Fix: change the paths in `.env` so none is inside another, then restore.

### `error: restore failed: restore failed halfway: <error>. Already moved aside: <paths>. ...`

Cause: an I/O error while the old data was being moved aside and the restored data moved in.

Fix: fix the cause, then run the same `restore ... --force` again.

### `error: <message>` from `verify-backup`, such as `checksum mismatch for '<member>'`

Cause: the archive is damaged or incomplete, or not a SyncMe backup.

Fix: use another archive. A backup that `verify-backup` rejects cannot be restored either, because
`restore` runs the same check before it changes anything.

### Clients lost their latest changes after a restore

Cause: changes made after the backup exist only on the clients.

Fix: on each client, once the server runs again:

```bash
syncme-client init --conflict-strategy local
```

## Performance and limits

### `[<label>] Reconcile failed: <error type>: <message>`

Cause: a whole reconcile pass failed, usually because the state request to the server failed (server
down, network error, HTTP error). The daemon keeps running; the next file change, event or poll tries
again.

Fix: check that the server is reachable (`curl https://sync.example.com/health`) and look at the error
type in the line.

### `[<label>] Event stream interrupted (<error>); reconnecting in <n>s` repeats

| Error in the message | Cause | Fix |
| :--- | :--- | :--- |
| `ReadTimeout` | No data for 60 seconds. The server sends a keepalive every 15 seconds, so something in between holds or drops it. | Raise the proxy idle timeout well above 15 seconds. |
| `HTTPStatusError: HTTP 429 for /api/v1/workspaces/<ws>/events` | More open event streams for one key than `MAX_SUBSCRIBERS_PER_CLIENT` (default 10). Each workspace of each running client opens one. | Give every machine its own key, or raise `MAX_SUBSCRIBERS_PER_CLIENT` on the server. |
| `ConnectError` | Server or proxy unreachable. | Check the server and the network. |

The client backs off up to 60 seconds between attempts and keeps syncing through the fallback poll in
the meantime.

### `Warning: Failed to upload <path>: <error>` or `Warning: Failed to download <path>: <error>` for large files

Cause: the connection waited longer than `request_timeout` (default 300 seconds) to read or write the
next piece of data; it is a read and write timeout, not a limit on the whole transfer. The client
retries a timed-out request twice, after 1 and 2 seconds.

Fix: raise `request_timeout` in `[server]` (or `SYNCME_REQUEST_TIMEOUT`). The connect timeout is fixed
at 15 seconds.

### Changes from other machines arrive late

Cause: the event stream is down (see above) and the client falls back to the poll every
`poll_interval_seconds` (default 300; `0` turns the poll off).

Fix: fix the event stream. Run `syncme-client sync` to fetch changes at once.

### The server's storage keeps growing

Cause: every version of every file and every deleted file is kept until a prune.

Fix: prune regularly. See [Pruning history](./operations.md#pruning-history).

## FAQ

**Does SyncMe sync symlinks?**
Not by default: with `replace_symlinks = false` a symlink is neither uploaded nor overwritten. With
`true`, the content of the file it points to is uploaded, and a change from the server replaces the
symlink with a regular file. Symlinked directories are never walked. See
[`[[directories]]`](./configuration.md#directories).

**What happens when I delete a file?**
The client sends the delete to the server, which keeps the old content in its history and a copy in its
archive. Other clients copy their local file to `.syncme/archive/` and then delete it, unless they
changed it since the last sync; then they keep it and upload it again. See [Archive](./usage.md#archive).

**How far back does history go?**
Forever, until the operator runs `prune`. Nothing prunes automatically. See
[Pruning history](./operations.md#pruning-history).

**Can I get a deleted file back?**
Yes. `syncme-client history <path>` works for a file that no longer exists locally, and
`syncme-client restore <path> -r <revision>` brings back an earlier revision. See
[History and restore](./usage.md#history-and-restore).

**Can two machines edit the same file?**
Yes, but not merge. Every upload carries the revision the client last saw; the server rejects a stale
one with `409`. The losing client then keeps its copy as a `.conflict` file next to the server version.
See [Revisions and optimistic concurrency](./reference.md#revisions-and-optimistic-concurrency).

**Are file permissions or empty directories synced?**
No. Only file content is synced. An existing file keeps its mode when it is overwritten; a new file
gets `0666` minus the umask. See [File permissions](./configuration.md#file-permissions).

**Is `.smignore` synced?**
No. Create it on every machine, or use `exceptions` in each machine's config. See
[.smignore](./configuration.md#smignore).

**Can several machines share one key?**
They can, but then revoking it stops all of them, they share the limit of event streams (`MAX_SUBSCRIBERS_PER_CLIENT`, default 10), and
`cli clients` shows them as one client. Use one key per machine.

**How large can a file be?**
`MAX_UPLOAD_BYTES` on the server, 256 MiB by default. See [Limits](./operations.md#limits).

**Can I use plain `http://`?**
Only for `localhost`, `127.0.0.1` and `::1`. Anything else needs `https://`, usually through a reverse
proxy. See [HTTPS rules](./configuration.md#https-rules).
