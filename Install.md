## 💻 Install

### Requirements

Running the bot only needs [Docker](https://docs.docker.com/engine/install/) with the Compose v2
plugin, because every service ships as a container.

Developing it also needs the toolchains of both halves of the project.

| Tool | Used for |
|---|---|
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | Python 3.14 core, its dependencies and task runner |
| [Bun](https://bun.sh/docs/installation) | WhatsApp gateway in `gateway/` |
| [git](https://git-scm.com/downloads) | Source control and the pre-commit hooks |

uv downloads the Python version pinned in `.python-version` by itself, so there is no separate
Python install.

### Clone the repository

```bash
git clone git@github.com:sandrosmarzaro/resenhazord2.git
cd resenhazord2
```

### Install the dependencies

The core and the gateway keep separate lockfiles, so install each one.

```bash
uv sync
cd gateway && bun install && cd ..
```

### Install the git hooks

The hooks run ruff, the type checkers, the complexity gate, eslint, prettier, a secret scan and
the patch coverage check, mirroring what CI runs on a pull request.

```bash
uv run pre-commit install --hook-type pre-commit --hook-type pre-push
```

Next, follow [Run](Run) to configure and start the bot.
