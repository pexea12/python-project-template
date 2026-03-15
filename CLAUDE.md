# python-project-template

A Copier-based Python project template for personal use.

## Purpose

This repo is a template. It is not a runnable project itself. All files under `template/` are Jinja2-rendered and copied into new projects via Copier.

## Structure

```
copier.yml          # Copier questions and config
template/           # Files generated into new projects (.jinja files are rendered)
README.md           # How to use this template
CLAUDE.md           # This file
```

## How Copier works here

- `copier.yml` defines the questions asked at generation time
- `_subdirectory: template` means only the `template/` folder is copied into the destination
- Files ending in `.jinja` are rendered as Jinja2 templates; the `.jinja` suffix is stripped
- Directory/file names containing `{{ variable }}` are also rendered (e.g. `src/{{ project_slug }}/`)

## Modifying the template

- To change generated project structure: edit files under `template/`
- To add/remove questions: edit `copier.yml`
- To test locally: `copier copy . /tmp/test-project`
- After pushing changes, existing projects can pull updates via `copier update`

## Template variables

| Variable | Description |
|---|---|
| `project_name` | Human-readable name |
| `project_slug` | Python package name (auto-derived) |
| `project_description` | One-line description |
| `author_name` | Author full name |
| `author_email` | Author email |
| `python_version` | Python version (default: 3.13) |
