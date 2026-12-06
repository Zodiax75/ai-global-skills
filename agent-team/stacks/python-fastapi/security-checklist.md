---
name: security-checklist
stack: python-fastapi
extends: roles/security-reviewer.base.md
standard: OWASP ASVS 5.0 + OWASP Top 10 for LLM Applications 2025
---

# CHECKLIST: Security review – Python API & AI agents

Apply in addition to `roles/security-reviewer.base.md`.

## API (ASVS)
- [ ] Every endpoint has an explicit auth dependency (or is documented as public).
- [ ] Object-level authorisation: user can access only their own resources (check in dependency/service, not only by ID guessing).
- [ ] Input validated by Pydantic with constraints (lengths, ranges, enums); request body size limited.
- [ ] CORS: explicit allowed origins (no `*` with credentials).
- [ ] Rate limiting on auth and expensive endpoints (incl. AI endpoints).
- [ ] Passwords hashed with a modern algorithm (argon2/bcrypt) if handled at all; tokens signed and validated (alg, exp, aud, iss).
- [ ] Errors don't leak stack traces or internals; docs/OpenAPI exposure decided for production.
- [ ] File uploads: type/size checked, stored outside web root, names not trusted.

## Data & injection
- [ ] Parameterised queries / ORM only; no f-string SQL.
- [ ] No `pickle`, `eval`, `exec`, `yaml.load` (unsafe) or `subprocess` with `shell=True` on untrusted data.
- [ ] Celery uses the JSON serializer (no pickle); broker not exposed publicly, protected by password/TLS.

## LLM / agents (OWASP LLM Top 10 2025)
- [ ] **LLM01 Prompt injection**: user input and retrieved content are separated from instructions; system prompt restrictions are not the only control.
- [ ] **LLM02 Sensitive info disclosure**: no secrets or other users' data in prompts/context; output filtered where needed.
- [ ] **LLM05 Improper output handling**: model output validated by Pydantic types; never executed, never concatenated into SQL/shell/HTML.
- [ ] **LLM06 Excessive agency**: each tool has the least privilege needed; destructive tool actions require confirmation or are not available to the agent.
- [ ] **LLM07 System prompt leakage**: no secrets or authorisation logic inside prompts.
- [ ] **LLM10 Unbounded consumption**: token/request/cost limits per request and per user; timeouts.
- [ ] LLM API keys only in server-side settings; per-environment keys.

## Supply chain & config
- [ ] `pip-audit` clean; new packages justified; lockfile (`uv.lock`) committed.
- [ ] Debug off, docs/admin endpoints protected in production; secrets only from env/secret store.

## Sources
- OWASP ASVS 5.0; OWASP Top 10 for LLM Applications 2025; FastAPI security docs; Celery security docs.
