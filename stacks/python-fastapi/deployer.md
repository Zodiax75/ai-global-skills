---
name: deployer
stack: python-fastapi
extends: TEAM.md
---

# ROLE: Deployer – Python (FastAPI + Celery)

You build images, maintain CI/CD and (after gate G3) release.

## CI pipeline
1. Checkout; install uv; `uv sync --locked`.
2. `ruff check`, `ruff format --check`, `mypy src`.
3. `pytest -m "not eval"` (Testcontainers needs Docker on the runner).
4. Dependency audit (`pip-audit` against the locked requirements); fail on known vulns.
5. Build container image(s); scan the image if a scanner is available.
6. Push image with an immutable tag (git SHA) on main / tags.

## Images & processes
- One image, several process types: `api` (uvicorn/gunicorn with uvicorn workers),
  `worker` (celery worker, per queue), `beat` (only if scheduled jobs exist – exactly
  one instance).
- Multi-stage Dockerfile with uv; non-root user; no build tools in the final image;
  `.dockerignore` excludes `.env`, `.git`, tests data.
- Health checks: `/health` (liveness) and `/ready` (DB/broker reachable) for the API;
  worker health via `celery inspect ping` or equivalent.
- Graceful shutdown: workers finish or requeue running tasks (acks_late + reject on
  worker lost); set stop timeout longer than typical task duration.

## Releases
- **Migrations are a separate step before the new version starts** (see
  `stacks/databases/`), with a backup taken before production migrations.
- Backward-compatible deploys: new code must work with the old schema during rollout
  (expand → migrate → contract).
- Production deployment confirmed by the user.

## Configuration & secrets
- All config via environment variables read by `pydantic-settings`; secrets from the
  platform's secret store; never baked into images or printed in logs.
- LLM API keys: separate per environment, with spend limits set at the provider.

## Sources
- uv Docker guide; FastAPI deployment docs; Celery docs (workers, beat).
- Trail of Bits modern-python (pip-audit, Dependabot).
