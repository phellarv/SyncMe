# Design decisions

This page records the major design decisions behind SyncMe: what was decided, why, which alternatives
were rejected, and what a maintainer must keep true today. Each section also says where the current
code differs from the original design.

The full specs and implementation plans live in `docs/superpowers/` in the internal Gitea repository.
They are not published to GitHub. This page summarises:

- `docs/superpowers/specs/2026-10-03-security-hardening-design.md` (deliveries L1, L2 and L3)
- `docs/superpowers/plans/2026-10-03-l1-path-validation.md`
- `docs/superpowers/plans/2026-10-03-l2-client-keys.md`
- `docs/superpowers/plans/2026-10-03-l3-operational-hardening.md`
- `docs/superpowers/specs/2026-10-08-file-versioning-cas-design.md`
- `docs/superpowers/plans/2026-10-08-file-versioning-cas.md`

For how the system works, see [Reference](./reference.md). For terms, see [Glossary](./glossary.md).

## Starting point

The security hardening came out of a code review of both repositories. Two assumptions frame every
decision below:

- TLS terminates in a reverse proxy (HAProxy) in front of the server, and only the owner has access to
  the server host.
- Out of scope on purpose: keys scoped to workspaces, quotas inside the app, and automatic key
  rotation.

The work was split into three deliveries, done in order, each test first: L1 path validation, L2
per-client keys, L3 operational hardening.

## Path validation (L1)

**Decision.** Every path and workspace id that crosses the network is validated by one small module
per side: `SyncMe-Server/app/validation.py` on the server and `SyncMe-Client/client/pathsafe.py` on
the client.

- Server: `validate_workspace_id` (regex `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`, applied to every
  `/workspaces/{workspace_id}/...` route through the `valid_workspace` dependency) and
  `normalize_path` (rejects empty, absolute, NUL, backslash and `..`; collapses `.` and `//`). Invalid
  input gets `400`. The normalized path is used everywhere: database key, disk path and event.
  `storage.get_file_path` keeps a `resolve()` + `is_relative_to` check as a last line of defence and
  also rejects a path equal to the workspace root.
- Client: `safe_join` accepts only canonical paths and checks that the real location of the parent
  directory stays inside the real location of the sync root, which also rejects symlinked parents.
  Downloaded content is checked against the expected SHA-256 (`sha256_matches`) before it is written.

**Why.** The review found that a workspace id or path from a request could reach outside the storage
directory on the server, and that a path from the server could make the client write outside its sync
directory, including through a symlinked parent directory.

**Consequences.**

- A new server route that takes a workspace id or a path must use `valid_workspace` and
  `normalize_path`. A new place in the client where a path from the server becomes a local path must
  use `safe_join`.
- The client skips one unsafe file with a warning and carries on with the rest of the sync.
- Making the rules stricter can make existing workspaces or files unreachable. The plan required a
  check of the real server data before the rules were merged; do the same before tightening them.

**What the code does now.** In addition to the spec:

- Limits: a path component is at most 230 bytes and a whole path at most 3500 bytes
  (`MAX_COMPONENT_BYTES`, `MAX_PATH_BYTES`). The spec said 255 and 4096. 230 leaves room for the
  `_<timestamp>[-<n>]` suffix that the server adds when it archives a deleted file, so every file that
  can be uploaded can also be deleted. 3500 leaves room for the storage directory and workspace id
  within `PATH_MAX`. Archive names in a restore get 25 extra bytes (`ARCHIVE_SUFFIX_BYTES`).
- `normalize_path` also normalizes to Unicode NFC, rejects components starting with
  `.syncme-upload-` (`RESERVED_PREFIX`), and rejects conflict-copy names (`_CONFLICT_ARTIFACT_RE`).
  The client normalizes local paths to NFC as well when it walks the tree.
- `objects` and `archive` are reserved workspace ids (they are directories of the server storage).
- `safe_join` also guards `syncme-client archive restore` (`SyncMe-Client/client/archive.py`).
  `SyncMe-Client/client/file_engine.py` does not use it: the plan left it out because its paths come
  from the user's own config, not from the server.

## Per-client keys (L2)

**Decision.** One key per client, stored in plain text in a key file on the server
(`keys.toml`, `[clients.<name>]` tables with `key` and `created`). A key identifies the client; it does
not limit which workspaces the client can use. Keys are created and revoked with `python -m app.keys`
(`SyncMe-Server/app/keys.py`).

**Why.** Before L2 all clients shared one key from `SYNCME_API_KEY`, which had a built-in default
(`default-dev-key`) and was also accepted in a `?token=` query parameter. Keys also had to stay out of the container log and `docker inspect`.

**Rejected alternatives.**

- Keys scoped to workspaces: listed as out of scope. One key per client was chosen; a key identifies
  the client and does not restrict which workspaces it can use.
- Running the key CLI with `docker compose exec` in the server container: the server does not start
  without a key file, and its key mount is read-only. A separate `keys` service (profile `tools`) runs
  the CLI instead, so the first key can be made before the server can start and nothing goes through
  the server log.
- Bind-mounting the key file itself: `os.replace` over a single-file bind mount fails with `EBUSY`.
  The directory is mounted instead (`./keys` at `/keys`, read-only for `server`, read-write for
  `keys`).

**Consequences.**

- The server fails closed. `KeyStore.load` refuses to start on a missing, empty or invalid file, a key
  shorter than 32 characters, a file accessible by group or others, or a leftover `SYNCME_API_KEY`.
  Error messages never contain key values.
- The authenticated client name, never a request header, is what the server records as `client_name`
  and sends as `origin_client_id`.
- Keys are compared with `secrets.compare_digest` against every entry, without early exit. Only the
  `Authorization: Bearer` header is read. A failed attempt logs the source IP, never the key.
- `add` prints the key once to stdout. `revoke` refuses to remove the last client, because an empty
  file is invalid and a running server would keep the old key set.
- The key file has mode `0600`, so the `keys` service and the server must run as the same uid
  (`KEYS_UID:KEYS_GID` equal to `SERVER_UID:SERVER_GID`); see
  [Operations: Running as non-root](./operations.md#running-as-non-root).
- The client has no default key (`""` and `default_token` are rejected) and refuses a non-`https://`
  URL except for `localhost`, `127.0.0.1` and `::1`. There is no opt-out; see
  [Configuration: HTTPS rules](./configuration.md#https-rules).
- Rollout order was: create keys, update client configs, then update the server; see
  [Operations: From a shared key to per-client keys](./operations.md#from-a-shared-key-to-per-client-keys).

**What the code does now.** In addition to, or different from, the spec:

- Client names match `[a-z0-9][a-z0-9-]{0,31}`: no leading `-`, so a name cannot read as a CLI option.
- A key must be printable ASCII without whitespace, so it can always be sent in an HTTP header, and two
  clients may not share a key.
- The file is reloaded when its `(mtime_ns, inode, size)` changes, not only its mtime. An invalid new
  file keeps the last valid set and logs the error once. Read-modify-write in the CLI holds an
  `flock` on `.keys.lock` in the key directory.
- Without `SYNCME_KEYS_FILE` the path is `<DATA_DIR>/keys.toml`. Docker Compose sets
  `/keys/keys.toml`.
- The source IP comes from `X-Forwarded-For` only when `TRUST_PROXY_HEADERS=true` (default `false`).
  The spec assumed the header is always used; see [Operations: Reverse proxy](./operations.md#reverse-proxy).
- `X-Client-ID` is not ignored, as the spec said: it is used for echo suppression only (see
  [Per-instance echo suppression](#per-instance-echo-suppression)). `client_id` in a restore request
  body is ignored.
- An open event stream re-checks its key on every wake-up (at least every 15 seconds) and ends when the
  key no longer maps to the same client.

## Operational hardening (L3)

**Decision.** Bound what an authenticated client can make the server do, make every write
crash-consistent, run the container with least privilege, and make the client behave sanely when its
key is rejected or the event stream drops.

**Why.** After L1 and L2 an authenticated client could still upload without a size limit, open any
number of event streams, and crash requests into `500` with odd headers or colliding paths. Review of
L1 also found two data-safety bugs: a restore copied the archived file over the target before the
revision check (so a `409` still lost the file), and `put_file` committed the database row before the
rename (so a failed rename left a row without a file).

**Decisions in detail.**

| Area | Decision |
| :--- | :--- |
| Uploads | `PUT` streams to a temp file, hashing on the way, and stops with `413` above `MAX_UPLOAD_BYTES` (default 256 MiB). `Content-Length` is checked first. The temp file is always removed on failure. |
| Write order | The rename into place runs inside the database transaction (`before_commit` in `db.upsert_file`), so a failed rename rolls the row back. A restore checks the revision before it touches the target. |
| Headers and limits | `If-Match` that does not parse gives `400`, not `500`. A file/directory collision gives `409`, not `500`. `/health` returns no exception text. |
| Event streams | Each subscriber has a queue of 100 events (`QUEUE_MAXSIZE`); an overflow ends that stream and the client reconnects and reconciles. At most 10 streams per client name (`MAX_SUBSCRIBERS_PER_CLIENT`), then `429`. Both are settings (`.env`) with these defaults and a minimum of 1, because a queue size of 0 would make the queue unbounded. |
| Container | Image installs from `uv.lock` and runs as `USER app` (uid 1000). Compose sets `read_only: true`, `tmpfs: ["/tmp"]`, `cap_drop: ["ALL"]` and `no-new-privileges`. |
| Client | Config file mode `0600`, with a warning when it is looser. Notification text is cleaned, truncated and escaped. Auth failures stop the daemon with exit code 78. |
| Outside the app | Request body limit, per-IP rate limiting and `X-Forwarded-For` belong in the proxy; documented, not delivered or tested here. |

**Rejected alternatives and changes during implementation.** The spec records these itself:

- Path limits 255/4096 were replaced by 230/3500 (see [Path validation](#path-validation-l1)).
- The upload temp file is written in the workspace root, not next to the target, and the target's
  directories are created only inside the commit step. A rejected upload therefore leaves neither a
  temp file nor an empty directory.
- A `403` is not fatal on the client: it comes from a proxy or WAF rule, not from the server. Only
  `401` stops the client (`is_auth_error` in `SyncMe-Client/client/errors.py`).
- The client's reconnect backoff (1 s to 60 s) resets only after a stream stayed open for 30 seconds,
  not after every event, to avoid a reconnect storm against a server that closes streams at once.
- `listen_events` yields a synthetic `connected` event when the stream opens, and the engines reconcile
  on it, so no change is lost between a reconnect and the catch-up.
- `SyncMe-Client/client/file_engine.py` follows `engine.py`: downloads are verified before any local
  file is renamed, archived or removed, and the stored revision is not advanced past a retryable
  failure.
- Rolling back to root needs more than `SERVER_UID=0 SERVER_GID=0`: with all capabilities dropped,
  root cannot read files owned by uid 1000, so the files must be `chown`ed back as well.

**Consequences.**

- Any new write path must follow the same pattern: temp file with `RESERVED_PREFIX` in the workspace
  root, `fsync`, then the rename inside `before_commit`, so a row never exists without its file.
- Known limit: if the SQLite commit fails after a successful rename, the file stays without its row;
  startup indexing records it as a new revision at the next start.
- Startup removes `.syncme-upload-*` files older than one hour (`sweep_stale_temp_files`).
- The read-only root filesystem means nothing may write outside `/tmp` and the mounted directories.
- `systemd/syncme-client.service` must keep `RestartPreventExitStatus=78`, or a revoked key makes
  systemd restart the client in a loop.

**What the code does now.** The spec and L3 plan also had the server refuse to start when the data,
storage or archive directory is not writable. That check was removed later (`storage.check_dirs_writable`
is gone) because write probes fail on some NFS shares. Nothing replaces it; see
[Operations: Running as non-root](./operations.md#running-as-non-root) for the ownership the directories
need.

## File versioning with CAS

**Decision.** Keep every revision of every file in a content-addressed store, per workspace, with the
history in a `file_versions` table in the same SQLite database. Add endpoints and client commands to
list history, fetch an old revision and restore it.

**Why.** The spec's objectives: keep the history of every change to a file, let users list it and
restore an earlier version (`syncme-client history`, `syncme-client restore`), store identical content
only once, and keep SQLite as the single, atomic source of truth and the existing optimistic
concurrency.

**Rejected alternatives and constraints.**

- Deduplication across workspaces was avoided on purpose, to prevent side channels between
  workspaces. The same content in two workspaces is stored twice.
- No external process is spawned on the sync hot path.
- Existing clients, the sync protocol and the `If-Match` semantics had to stay unchanged.

**Consequences.**

- Revisions stay per workspace and monotonic. A restore is a new revision with old content, broadcast
  as `file_updated`; history is never rewritten.
- A delete adds a `file_versions` row with `is_deleted = 1`, `sha256 = NULL`, `size = 0`. Fetching such
  a revision gives `404`.
- Objects are only removed by `prune`, which first removes history rows and then deletes objects that
  neither `files` (live rows) nor `file_versions` refer to. A backup fails if an object the database
  refers to is missing.
- Startup indexing gives a file that has a `files` row but no history row a `baseline` row and copies
  its content into the CAS, so files from before versioning are restorable.

**What the code does now.** The design was implemented with these differences:

| Spec | Code |
| :--- | :--- |
| Content of a revision at `GET .../history/{path}/revisions/{revision}`, `ETag: "<revision>"` | `GET .../revisions/{revision}/{path}`, `ETag: "<sha256>"` |
| History `limit` default 50, max 200; response key `versions` | `limit` 1-1000, default 50; response key `history` |
| Restore body `restore_revision`, `expected_revision` | Also accepts `revision` instead of `restore_revision`; response is `{"path", "revision", "new_revision", "sha256"}` |
| Client methods `get_version_content`, `restore_version` | `get_history_revision`, `restore_history` in `SyncMe-Client/client/api.py` |
| Object stored by hardlink or copy, before the database commit | Always a copy (`store_cas_object` writes a `cas.*` temp file, fsyncs and renames it). On upload it runs inside `before_commit`, after the revision check, together with the rename into the workspace. A restore from the archive stores the object before the transaction starts. |
| Garbage collection protects objects younger than 1 hour | No age-based grace period. `prune_storage` lists object files (skipping `cas.*` temp files), then reads the referenced hashes with `get_referenced_cas_hashes` (in a `BEGIN IMMEDIATE` transaction), then deletes the unreferenced ones. |

Pruning by age (`--keep-days`) and server-side backups came later; see
[Operations: Pruning history](./operations.md#pruning-history).

## Decisions made after the specs

These are not in a spec. They are taken from the code and the commit history.

### Per-instance echo suppression

The spec made the server ignore `X-Client-ID`. The code uses it again, but only to decide which event
streams get a change: a change is not sent to streams of the same key with the same `X-Client-ID`, and
if either side has no `X-Client-ID`, to no stream of that key (`Broadcaster.broadcast` in
`SyncMe-Server/app/events.py`). This lets two processes that share a key still see each other's
changes. Identity still comes only from the key. See
[Reference: Server-Sent Events](./reference.md#server-sent-events).

### Backup and restore with a state lock

`python -m app.cli backup` and `restore` (`SyncMe-Server/app/backup.py`) work on the whole server state.
Decisions a maintainer must keep:

- The server holds a shared `flock` on `<db>.lock` for its lifetime (`db.lock_server_state`); restore
  takes it exclusively. So a restore refuses to run while the server runs, and the server refuses to
  start during a restore.
- Restore never deletes existing data; it moves it to `.pre-restore-<UTC time>/`.
- Revision numbers are never reissued: each workspace continues from the higher of the backup's and the
  replaced database's counter, and a workspace without a usable live counter jumps `REVISION_GAP`
  (1,000,000) ahead. A client may have seen revisions after the backup was taken, and a reused number
  would point at different content.
- `keys.toml` is only included with `--include-keys`, since it holds every key in plain text.

See [Operations: Backup](./operations.md#backup) and [Operations: Restore](./operations.md#restore).
