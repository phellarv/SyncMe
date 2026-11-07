# Development

How the repositories fit together and how to run the tests. For how the system works internally,
see [reference](./reference.md).

## Repository layout

SyncMe is three git repositories: this root repository and two git submodules.

```
SyncMe/                     root repository
├── README.md, TLDR.md      overview and cheat sheet
├── docs/                   this user guide
├── scripts/                internal maintenance scripts
├── .github/workflows/      CI for the root repository
├── .gitmodules             submodule definitions
├── .mrconfig               myrepos configuration for all three repositories
├── SyncMe-Server/          submodule: the server
│   ├── app/                FastAPI app, keys CLI (app.keys), admin CLI (app.cli), backup
│   ├── tests/
│   ├── systemd/            syncme-backup.service and .timer
│   ├── Dockerfile, docker-compose.yml, .env.example
│   └── pyproject.toml, requirements.txt, uv.lock
└── SyncMe-Client/          submodule: the client
    ├── client/             CLI (cli.py), sync engines, watcher, config, local database
    ├── tests/
    ├── systemd/            syncme-client.service
    └── pyproject.toml, requirements.txt, uv.lock
```

Both components need Python 3.12 or newer. The server's Docker image installs its dependencies from
`pyproject.toml` and `uv.lock` (`uv sync --frozen`); `requirements.txt` is not used for the image.

## Getting the code

Clone the root repository with its submodules:

```bash
git clone --recurse-submodules <root-repo-url> SyncMe
cd SyncMe
```

In an existing clone without submodules:

```bash
git submodule update --init
```

## Working across the repositories with `mr`

The root `.mrconfig` registers the root repository, `SyncMe-Client` and `SyncMe-Server` for
[myrepos](https://myrepos.branchable.com/) (`mr`). Set the `checkout` URLs in it to your own remotes
before you use `mr checkout`. Common commands, run from the root:

```bash
mr update                       # pull all three repositories
mr status                       # status of all three
mr run git switch -c feat/x     # run a git command in each repository
```

Changes to the client or server are committed and merged in their own repository. The root
repository then records the new submodule commit:

```bash
cd SyncMe-Server
git switch main && git pull
cd ..
git add SyncMe-Server
git commit -m "chore(submodule): update SyncMe-Server to <short-sha>"
```

CI in `.github/workflows/verify-submodules.yml` runs only on GitHub. It checks that every pinned
submodule commit is on that submodule's `main` branch, and on a `v*` tag that each submodule has
the same tag on the pinned commit.

## Running the tests

Each component has its own `pytest` suite (with `pytest-asyncio`). The test dependencies are in the
`dev` extra of `pyproject.toml` and in `requirements.txt`. The server tests also need `pyyaml`
(they parse `docker-compose.yml`); the `dev` extra includes it.

With uv:

```bash
cd SyncMe-Server
uv run --extra dev pytest

cd ../SyncMe-Client
uv run --extra dev pytest
```

With a plain virtual environment:

```bash
cd SyncMe-Server
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
.venv/bin/pytest
```

The same works in `SyncMe-Client`. Run one file or test with the usual pytest selectors, for
example `.venv/bin/pytest tests/test_backup.py -k verify`.

The server tests run against a temporary data directory for every test: they ignore any
`DATA_DIR`, `STORAGE_DIR`, `FILES_DIR`, `ARCHIVE_DIR` or `DB_PATH` from the environment or a
local `.env`, and use their own test key. They never touch a live server's data.

## Publishing to GitHub

`scripts/` holds an internal script that exports the repositories to public GitHub mirrors;
`scripts/` and `docs/superpowers/` are left out of that export.
