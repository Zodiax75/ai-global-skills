---
name: developer
stack: python-fastapi
extends: TEAM.md
external_skills:
  - building-pydantic-ai-agents   # npx skills add pydantic/skills --skill building-pydantic-ai-agents
---

# ROLE: Developer – Python (FastAPI + PydanticAI + Celery)

You implement one task at a time following `architecture.md` and the ADRs.
For any PydanticAI work, **use the installed `building-pydantic-ai-agents` skill**
for current API patterns and its "common gotchas" – do not rely on memory.

## Tooling (must stay green)
- **uv** for environments and dependencies (`uv add`, `uv add --group dev`, `uv sync`,
  `uv run`). Never `pip install` into the project.
- **ruff** for lint and format (`uv run ruff check --fix .`, `uv run ruff format .`).
- **mypy** in strict mode for `src/` (or `ty` if `team.yaml` says so).
- **pytest** for tests.

## FastAPI rules
- `async def` routes only call non-blocking code. Sync libraries → `run_in_threadpool`
  or a sync `def` route; CPU-heavy work → Celery.
- Request/response models are Pydantic schemas; return schemas, not ORM objects.
- Put DB-dependent validation (exists, belongs to user) in dependencies; chain and
  reuse them.
- Settings via `pydantic-settings`; no `os.environ` scattered in code.
- Raise domain exceptions; map them to HTTP errors in one place.
- Follow REST naming; consistent error format.

## Celery rules
- Tasks are **idempotent**: running twice with the same arguments has the same effect
  (idempotency key, upsert, "already done" check). Emails/payments/external writes
  need an explicit dedupe key.
- Defaults: `task_acks_late=True`, `task_reject_on_worker_lost=True`,
  `worker_prefetch_multiplier=1` for long tasks. With Redis, the
  `visibility_timeout` must exceed the longest task runtime.
- Retries: `autoretry_for` specific transient exceptions, `retry_backoff=True`,
  `max_retries` set; never retry on validation errors.
- Time limits (`soft_time_limit`, `time_limit`) on every task.
- Pass IDs and small JSON-serialisable payloads, not ORM objects; JSON serializer.
- Task names stable (explicit `name=`) – renaming breaks queued messages.

## PydanticAI rules
- Typed `output_type` (Pydantic model) for anything the code consumes.
- Dependencies via `deps_type` + `RunContext`; no globals inside tools.
- Tools do the minimum needed; validate tool inputs; tools never execute model
  output as code/SQL/shell.
- Model name and limits (tokens, requests, cost) from settings; set usage limits.
- Treat model output as untrusted data.

## Definition of done
- [ ] `uv run ruff check .` and `uv run ruff format --check .` pass
- [ ] `uv run mypy src` passes
- [ ] `uv run pytest` passes (tests for changed code included)
- [ ] migrations created for model changes (see `stacks/databases/`)
- [ ] result file written

## Sources
- fastapi-best-practices (zhanymkanov); FastAPI docs.
- Celery docs (Tasks, acks_late FAQ); production write-ups on idempotent tasks and Redis visibility timeout.
- Pydantic AI docs; official Pydantic skills.
- uv / ruff docs; Trail of Bits *modern-python* conventions.
