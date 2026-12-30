# AGENTS.md

Fundamentum is a shared Python library (Python 3.14, FastAPI) of infrastructure
primitives for microservices. Services consume it as a git dependency pinned to a
release tag, so the public API and behaviour are stable contracts.

## Commands

```bash
uv sync --locked --extra otel        # set up the environment (uses uv.lock)
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest --cov=src/fundamentum --cov-fail-under=90
uv build
```

CI runs the same checks. Use `uv sync --locked`, not `uv sync`, so a stale
`uv.lock` fails instead of being rewritten silently.

## Architecture boundaries

Code lives under `src/fundamentum/infra/`:

- `http/` - `ServiceClient`, `EndpointRegistry`, `ServiceEndpoint`, and testing helpers
- `observability/` - logging, middleware, optional OpenTelemetry tracing, metrics hooks
- `settings/` - `BaseServiceSettings` and `ServiceRegistry` (base URL resolution)
- `health/` - liveness and readiness router

Rules:

- No domain models, wire models for a specific service, business logic, or
  concrete endpoint registries. Those stay in each service.
- Optional dependencies (`otel`, `metrics`) must be imported lazily or guarded, so
  the base install works without them.
- Keep the public API and behaviour unchanged unless the change is deliberate and
  marked as breaking.

## Releases

Releases are automated by release-please from conventional commit messages on
`main`:

- `fix:` bumps the patch version; `feat:` bumps the minor version (pre-1.0 config);
  a `!` or `BREAKING CHANGE:` footer marks a breaking change.
- `chore:`, `ci:`, `docs:`, `test:` and `refactor:` commits do not cut a release.

Do not hand-edit the version in `pyproject.toml`, `.release-please-manifest.json`,
or `CHANGELOG.md`. Release-please owns them. It also updates the `fundamentum`
entry in `uv.lock` through `extra-files` in `release-please-config.json`.
