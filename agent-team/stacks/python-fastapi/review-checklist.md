---
name: review-checklist
stack: python-fastapi
extends: roles/code-reviewer.base.md
---

# CHECKLIST: Code review – Python (FastAPI + PydanticAI + Celery)

Apply in addition to `roles/code-reviewer.base.md`.

## Structure & typing
- [ ] Code in the right domain package; routers thin, logic in `service.py`.
- [ ] Type hints complete; `mypy` passes without new ignores (each `# type: ignore` justified).
- [ ] `ruff` clean; no dead code or commented-out blocks.

## FastAPI
- [ ] No blocking I/O or CPU-heavy work inside `async def` routes.
- [ ] Request/response Pydantic schemas; ORM objects not returned directly.
- [ ] Validation/auth in reusable dependencies; consistent error format and status codes.
- [ ] Settings via pydantic-settings; no hard-coded config.
- [ ] Pagination/limits on list endpoints.

## Celery
- [ ] Task is idempotent (or has a dedupe key) – reviewer can explain what happens if it runs twice.
- [ ] Retries only for transient errors, with backoff and max retries; time limits set.
- [ ] Payload = IDs / small JSON; explicit stable task name; correct queue.
- [ ] No waiting on task results inside a request (`.get()` in a route is a finding).

## PydanticAI
- [ ] Structured `output_type` where code consumes the result.
- [ ] Deps injected via `RunContext`; tools minimal, validated, side effects intentional.
- [ ] Model name/limits from settings; usage limits configured.
- [ ] Agent code covered by TestModel/FunctionModel tests.

## Data & migrations
- [ ] Model changes have an Alembic migration that follows `stacks/databases/` rules.
- [ ] No N+1 queries in new code paths; transactions scoped correctly.

## Tests
- [ ] Tests for new behaviour incl. error paths; AC IDs referenced; no real LLM calls in unit tests.
