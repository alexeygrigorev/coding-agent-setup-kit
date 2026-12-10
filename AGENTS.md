# AGENTS.md

<!-- Template. Replace the <...> parts and delete what you don't need. Keep it short: link documents instead of copying them in. -->

## Project

<What the project does, in one or two sentences.>

Where things live:

- `<src/>`: <the application code>
- `<tests/>`: <the tests>
- `_docs/`: specs, process and roles

## Commands

- `<uv sync>`: install dependencies
- `<uv run pytest>`: the whole suite
- `<uv run pytest tests/test_home.py>`: one test file

## Rules

- Dependencies are added in `<pyproject.toml>`. Do not add one without asking
- Commit regularly
- <Conventions to follow>

## Do not touch

- <Files and folders the agent must not change>
- Ask before destructive commands: `rm -rf /`, force push, dropping a database, `terraform apply`

## Documents

- `_docs/process.md` - how work is organized
- `_docs/task-template.md` - the template for a groomed task
- Before writing tests, read `<_docs/testing-guidelines.md>`
- For anything touching the UI, read `<_docs/design-system.md>`
