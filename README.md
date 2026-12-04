# SyncMe

## TL;DR

Self-hosted, real-time file sync between your machines: a FastAPI server ([SyncMe-Server](./SyncMe-Server)) and a desktop daemon ([SyncMe-Client](./SyncMe-Client)). Syncs whole directories and single dotfiles, keeps every revision, and asks you (with Meld) when two machines change the same file.

```bash
# Server
cd SyncMe-Server && cp .env.example .env
install -d -o 1000 -g 1000 -m 700 keys
docker compose run --rm keys add laptop    # prints the client key once; copy it
docker compose up -d --build

# Client (on each machine)
cd SyncMe-Client && uv tool install --editable .
syncme-client init                         # writes ~/.config/SyncMe/config.toml, then stops: no key yet
$EDITOR ~/.config/SyncMe/config.toml       # set url, api_key and [[directories]]
syncme-client init && syncme-client run
```

More: [user guide](./docs/README.md) · [cheat sheet](./TLDR.md) · [multi-machine example](./docs/example-multi-machine.md).

---

## Documentation

| Page | What it covers |
| :--- | :--- |
| [Setup](./docs/setup.md) | Server and client from scratch, first key, systemd service, check that it works |
| [Configuration](./docs/configuration.md) | Client `config.toml`, environment variables, `.smignore`, permission and HTTPS rules |
| [Usage](./docs/usage.md) | Daily CLI use: sync, status, conflicts, history and restore, archives, Waybar, exit codes |
| [Operations](./docs/operations.md) | Server administration: keys, status, backup and restore, pruning, reverse proxy, upgrades |
| [Troubleshooting](./docs/troubleshooting.md) | Error messages and symptoms with cause and fix, plus a short FAQ |
| [Reference](./docs/reference.md) | How it works: architecture, revisions, events, storage, database schema, REST API |
| [Glossary](./docs/glossary.md) | The terms SyncMe uses, each linked to where it is explained |
| [Design decisions](./docs/design-decisions.md) | Why the system is built the way it is, and what that commits maintainers to |
| [Client internals](./docs/client-internals.md) | SyncMe-Client module map, runtime flow and where to make common changes |
| [Server internals](./docs/server-internals.md) | SyncMe-Server module map, request lifecycle and where to make common changes |
| [Development](./docs/development.md) | Repository layout, `mr` workflow, running the tests, publishing the wiki |
| [Example: multi-machine setup](./docs/example-multi-machine.md) | One personal setup syncing shell and agent configs between two machines |

## Repositories

| Component | What it is |
| :--- | :--- |
| [SyncMe-Server](./SyncMe-Server) | FastAPI server: stores files and every revision, pushes changes to clients |
| [SyncMe-Client](./SyncMe-Client) | Desktop daemon and `syncme-client` CLI |
