# 0001: Tech stack

- Status: Accepted
- Date: 2026-12-15

## Context

FAIDA needs a language, framework and tooling before work on the project structure (#2), linting (#3) and CI (#4) can start.

## Decision

| Area | Choice |
|---|---|
| Language | Python 3.12 |
| Web/API framework | FastAPI |
| Tests | pytest |
| Lint and format | ruff |
| Packaging | `pyproject.toml` |

## Why

- Python is widely known, so it's easy to onboard contributors.
- FastAPI gives typed request validation and generated API docs with little code.
- pytest is the standard Python test runner.
- ruff replaces flake8, isort and black with one fast tool and one config.
- `pyproject.toml` is the standard place for dependencies and tool settings.

## Consequences

- Follow-up issues use this stack: #2 creates the layout and `pyproject.toml`, #3 configures ruff, #4 runs ruff and pytest in CI.
- Changing the stack later means writing a new decision record that supersedes this one.
