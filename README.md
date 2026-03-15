# python-project-template

A personal Python project template using [Copier](https://copier.readthedocs.io/).

## Stack

- **[uv](https://docs.astral.sh/uv/)** — package and environment manager
- **[devbox](https://www.jetify.com/devbox)** — reproducible dev environments via Nix
- **[ruff](https://docs.astral.sh/ruff/)** — linter and formatter
- **[ty](https://github.com/astral-sh/ty)** — type checker
- **[pytest](https://pytest.org/)** — testing

## Usage

### Create a new project

```bash
copier copy gh:pexea12/python-project-template my-new-project
```

### Update an existing project

```bash
cd my-project
copier update
```

## Requirements

- [Copier](https://copier.readthedocs.io/en/stable/#installation) (`pip install copier` or `uv tool install copier`)
