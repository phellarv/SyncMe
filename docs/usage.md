# Daily use

This page covers the `syncme-client` commands you use after setup. For installation and the first `init`, see [setup.md](./setup.md). For the config file, see [configuration.md](./configuration.md).

Most commands take `-d, --directory <name>` to act on one workspace only: the `name` of a `[[directories]]` entry, or the `workspace` of a group of `[[files]]` entries. Without it, the command acts on every configured workspace.

## Commands at a glance

| Command | What it does | Contacts the server |
| :--- | :--- | :--- |
| `syncme-client init` | Creates the config file if missing, then runs the initial sync | yes |
| `syncme-client run` | Runs the daemon: one reconcile, then file watcher, event stream and periodic poll | yes |
| `syncme-client sync` | Runs one reconcile and exits | yes |
| `syncme-client status` | Prints how many files each workspace tracks | no |
| `syncme-client targets` | Lists the configured directories and files | no |
| `syncme-client conflicts list\|count\|resolve` | Shows and resolves pending conflicts | `resolve` only |
| `syncme-client history <file>` | Lists the server-side revisions of a file | yes |
| `syncme-client restore <file> -r <rev>` | Restores a file to an earlier revision | yes |
| `syncme-client archive list\|restore` | Lists and restores local archive copies | no |

## init

```bash
syncme-client init
syncme-client init -d notes
syncme-client init --conflict-strategy server
```

- If the config file does not exist yet, `init` writes a default one (mode `0600`) and then stops with an error, because the default has no `api_key`. Fill in the `[server]` section and run `init` again.
- `init` checks the `[server]` section before it does anything else. A missing or malformed key, a non-`https://` URL (plain `http://` is only allowed for `localhost`, `127.0.0.1` and `::1`) or an invalid `client_id` ends with exit code 1.
- For a workspace that is already initialized, `init` asks `Re-run initial sync?` before it continues.
- `init` compares the full local tree with the full server state. A file that exists only locally is uploaded, a file that exists only on the server is downloaded, and a file with the same SHA-256 on both sides is recorded as `Unchanged` without a transfer.
- When a file exists on both sides with different content, `init` asks for each one:
  - `s`: server wins. The local copy is saved to the archive first (see [Archive](#archive)).
  - `l`: local wins. The local copy is uploaded.
  - `b`: both. The local copy is renamed to a `.conflict` file, the server copy is downloaded, and a pending conflict is recorded.
  - `S` / `L`: server or local wins for every remaining conflict in this run, across all workspaces.
- `--conflict-strategy ask|server|local|both` (or `conflict_strategy` in the config) only sets the default answer: you are still asked, and Enter accepts the default.
- At the end it prints a summary per workspace: `Uploaded`, `Downloaded`, `Conflicts`, `Unchanged`, `Failed`. A file that fails is counted under `Failed`; the exit code stays 0.

## run

```bash
syncme-client run
syncme-client run -d notes
```

The daemon. Normally it runs as the systemd user service (see [setup.md](./setup.md)), not by hand.

- Every workspace must have been initialized with `init`; otherwise `run` exits with code 1.
- It starts with one reconcile, then runs three loops per workspace:
  - a file watcher that uploads local changes, batched over a short debounce (`debounce_seconds`),
  - an event stream (SSE) from the server that triggers a reconcile when another client changes something, and reconnects with backoff when it breaks,
  - a fallback poll that reconciles every `poll_interval_seconds` (`0` turns it off).
- A failed reconcile inside a loop is logged and the loop carries on.
- An HTTP 401 anywhere ends the process with exit code 78 (see [Exit codes](#exit-codes)).
- The shipped systemd unit sets `NoNewPrivileges=yes` and `PrivateTmp=yes` (note: on X11 setups without abstract sockets, `PrivateTmp=yes` isolates `/tmp/.X11-unix/` from `meld`; Wayland and D-Bus notifications are unaffected).

Logs go to standard output. Under systemd:

```bash
journalctl --user -u syncme-client.service -f
```

## sync

```bash
syncme-client sync
syncme-client sync -d notes
```

Runs one reconcile per workspace (download remote changes, upload local ones) and prints `[<name>] Sync complete`. Useful when the daemon is not running. Every matched workspace must be initialized before any workspace is synced. Per-file problems are printed as warnings; the command still prints `Sync complete` and exits 0.

## status and targets

```bash
syncme-client status
syncme-client targets
syncme-client targets --json
syncme-client targets --toml
```

- `status` prints `[<name>] Tracking <n> files.` per workspace. It reads only the local state database.
- `targets` lists every `[[directories]]` and `[[files]]` entry with its path, whether that path exists, the conflict strategy and `replace_symlinks`. `--json` prints the same as JSON; `--toml` prints it as `config.toml` sections, with paths under your home directory written as `~/...`. `--json` and `--toml` cannot be combined.

## Conflicts

A conflict happens when the server has a newer version of a file and the local copy was also changed since the last sync (or is an untracked local file with different content).

What the client does:

1. It renames the local copy to `<name>.conflict.<unix time><extension>`, for example `todo.conflict.1762300000.txt` (`_1`, `_2`, ... is added when the name is taken).
2. It writes the server version under the original name.
3. It records a pending conflict in the local state database.
4. The daemon shows a desktop notification (`notify-send`) with three actions: resolve with Meld, keep my local version, keep the server version.

`.conflict` files are never uploaded: `*.conflict.*` is in the built-in ignore list, and the server rejects such names.

If a second conflict hits the same file while one is still pending, a copy of the older `.conflict` file is saved in a `.syncme/archive/` directory next to it.

### List and count

```bash
syncme-client conflicts list
syncme-client conflicts count
syncme-client conflicts count --format waybar
syncme-client conflicts count --format json
```

- `list` prints each pending conflict as `[<id>] <path>`, grouped by workspace, or `No pending conflicts found.`
- `count --format plain` (the default) prints the number. `--format json` prints `{"count": <n>, "conflicts": [...]}`. `--format waybar` prints the JSON described under [Waybar](#waybar).

A conflict counts as pending only while its `.conflict` file exists. Deleting the `.conflict` file by hand therefore clears the conflict and keeps the server version.

### Resolve

```bash
syncme-client conflicts resolve
```

For each pending conflict it shows a colored diff of the server version against the `.conflict` copy (limited to 60 lines; binary files and files over 1 MB are not diffed), then asks:

| Key | Action |
| :--- | :--- |
| `s` | Server wins: deletes the `.conflict` copy. |
| `l` | Local wins: uploads the `.conflict` copy, copies it over the file, deletes the `.conflict` copy. |
| `m` | Opens `meld` with both files. When Meld exits with status 0, the file under the original name (your merge) is uploaded and the `.conflict` copy is deleted. |
| `d` | Dismiss: marks the conflict as handled without touching any file. The `.conflict` copy stays on disk. |
| `n` | Skip to the next conflict. |
| `q` | Quit. |

`l` and `m` upload to the server, so they need a working `[server]` section. `m` needs `meld` installed.

Save your merge into the file under the original name before you close Meld. The client does not check whether you saved: whenever Meld exits with status 0, the file under the original name is uploaded and the `.conflict` copy is deleted. If you closed Meld without saving, that uploads the unchanged server version and your local edits are gone. The same applies to the "Resolve with Meld" button in the desktop notification.

## History and restore

The server keeps every version of every file until the operator prunes history (see [operations.md](./operations.md#pruning-history)).

```bash
syncme-client history ~/Sync/notes/todo.txt
syncme-client history ~/Sync/notes/todo.txt --limit 10
syncme-client restore ~/Sync/notes/todo.txt --revision 42
```

- The file argument is a local path (relative paths are resolved against the current directory). It must be inside a configured directory, or be the exact `local_path` of a `[[files]]` entry; otherwise the command exits with code 1. The file does not need to exist locally, so a deleted file can be restored.
- `history` prints a table with `Revision`, `Timestamp`, `Size`, `Client` and `Deleted`. `-l, --limit` sets how many revisions are listed (default 50; the server accepts 1 to 1000).
- `restore -r, --revision <n>` asks the server to make revision `n` the current content. The server stores it as a new revision, so nothing is overwritten in history. The client then downloads it, checks its SHA-256 and replaces the local file atomically, keeping the file mode. Other clients get the change through their normal sync.
- If the server side succeeded but the local write failed, the message says so; run `syncme-client sync` to fetch the file.

## Archive

The client keeps a local copy of a file before it removes or replaces it:

- when `init` resolves a conflict with "server wins",
- when another client deleted a file and the local copy was unchanged, so it is deleted here too,
- when a newer conflict replaces a pending `.conflict` file (that copy is saved next to the `.conflict` file).

Copies live in `<local_path>/.syncme/archive/` for a directory workspace, and in `.syncme/archive/` next to the file for a `[[files]]` entry. The archive name is the relative path with `/` replaced by `__` (for a `[[files]]` entry, the file name), then `_<unix time>` (and `-1`, `-2`, ... when the name is taken). Nothing removes these copies automatically.

```bash
syncme-client archive list
syncme-client archive list -d notes
syncme-client archive restore -d notes projects__plan.md_1762300000 projects/plan-old.md
```

- `list` prints `[<name>] <n> archives found:` and one line per copy with its size.
- `restore <archive name> <target path>` copies the archived file back atomically. The target path is relative to the workspace directory (for `[[files]]`, to the file's directory), must not start with `/` or `\`, and cannot target a symlink or point outside the workspace.
- `restore` needs `-d` when more than one workspace is configured.
- The restored file is a normal local change: the running daemon, or the next `sync`, uploads it.

## Waybar

`syncme-client conflicts count --format waybar` prints one line of JSON with three keys:

- `text`: a warning sign and the number of conflicts, or a check mark when there are none,
- `tooltip`: `<n> conflicts pending` or `All synced`,
- `class`: `warning` when there are conflicts, `synced` otherwise.

A custom module that polls it and opens the resolver on click (replace `<terminal>` with your terminal emulator's command to run a program):

```jsonc
"custom/syncme": {
    "exec": "syncme-client conflicts count --format waybar",
    "return-type": "json",
    "interval": 15,
    "on-click": "<terminal> -e syncme-client conflicts resolve"
}
```

Style the two classes in `style.css`:

```css
#custom-syncme.warning { color: #f38ba8; font-weight: bold; }
#custom-syncme.synced  { color: #a6e3a1; }
```

Then add `"custom/syncme"` to one of the `modules-*` lists in the bar config.

## Exit codes

| Code | Meaning |
| :--- | :--- |
| `0` | Success. Per-file warnings during `init` or `sync` do not change this. |
| `1` | Configuration error (missing or malformed `api_key`, `url` or `client_id`, invalid config file), an unknown `-d <name>`, a workspace that is not initialized, a file outside every configured target (`history`, `restore`), a failed history or restore request, or a sync pass that failed as a whole (for example the server is unreachable). |
| `2` | Command-line usage error, such as an unknown command, missing required argument, or invalid option. |
| `78` | The server rejected the API key (HTTP 401), for example because it was revoked (from `init`, `run`, `sync`, `conflicts resolve`, `history`, and `restore`). |

- `78` is `EX_CONFIG` from sysexits. The systemd unit sets `RestartPreventExitStatus=78`, so a revoked key stops the service instead of restarting it every 5 seconds. Put a new key in `api_key` and run `systemctl --user restart syncme-client.service`.
- Only HTTP 401 means a rejected key. A 403 comes from something in front of the server (a proxy or firewall rule) and is handled like any other HTTP error.
- `init`, `run`, `sync`, `history`, `restore` and `archive restore` with a `-d <name>` that is not in the config print `Directory '<name>' not found in config.` and exit 1.
