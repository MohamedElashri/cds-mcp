# Repository Guidelines

## Project Structure & Module Organization

This is a Python 3.10+ MCP server for CERN Document Server (CDS). Runtime code lives in `cds_mcp/`:

- `server.py` exposes the stdio MCP server and `cds-mcp` console entry point.
- `tools.py` defines the MCP operations and result formatting.
- `cds_client.py` handles CDS API requests; `auth.py` handles CERN OAuth/OIDC; `schema.py` contains Pydantic models.

Tests are in `tests/` and mirror these responsibilities (`test_tools.py`, `test_cds_client.py`, `test_schema.py`, and so on). `tests/dev/` contains manual debugging helpers and is excluded from pytest discovery. CI and release automation are in `.github/workflows/`; `.env.example` documents local configuration.

## Build, Test, and Development Commands

Use `uv` for reproducible environments:

```bash
uv sync --all-extras --dev       # install runtime and development dependencies
uv run cds-mcp                   # run the MCP server from source
uv run pytest tests/ -v          # run the test suite
uv run pytest tests/ --cov=cds_mcp --cov-report=term-missing
uv run ruff check cds_mcp/       # lint
uv run ruff format --check cds_mcp/
uv run mypy cds_mcp/             # type-check
uv build                         # build distribution artifacts
```

Run `uv run pre-commit run --all-files` before submitting changes. Integration scripts may contact the live CDS API; use them deliberately and expect network-dependent checks to skip or fail outside CI conditions.

## Coding Style & Naming Conventions

Follow Black/Ruff formatting with 88-character lines, four-space indentation, and standard Python `snake_case` for functions and variables, `PascalCase` for classes, and descriptive test names beginning with `test_`. Keep public functions typed and documented. Preserve MCP response shapes and `cds:<record-id>` identifiers when changing client or tool behavior.

## Testing Guidelines

Add focused pytest tests for new behavior, mocking CDS and authentication boundaries rather than relying on network access. Keep tests in `tests/` and use the existing `Test...` class organization where appropriate. CI runs the suite with coverage reporting, but no minimum coverage threshold is configured.

## Commit & Pull Request Guidelines

All modifications should be done on a pull request.

Use short, imperative subjects such as `chore: bump version...` or `Configure Dependabot...`; dependency updates commonly use `Bump ...`. Keep commits focused. Pull requests should explain the behavior change, mention validation commands, link an issue when applicable, and call out configuration or authentication changes. Ensure lint, type checks, and tests pass before requesting review.

## Security & Configuration Tips

Never commit CERN client secrets or tokens. Use `CERN_CLIENT_ID` and `CERN_CLIENT_SECRET` via the environment (see `.env.example`), and avoid logging credential values or authenticated response contents.
