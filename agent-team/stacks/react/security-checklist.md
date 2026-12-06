---
name: security-checklist
stack: react
extends: roles/security-reviewer.base.md
standard: OWASP ASVS 5.0
---

# CHECKLIST: Security review – React (web frontend)

Apply in addition to `roles/security-reviewer.base.md`.

## XSS
- [ ] No `dangerouslySetInnerHTML`; if an ADR allows it, input is sanitised with DOMPurify and the source is trusted.
- [ ] No direct DOM writes (`innerHTML`, `outerHTML`, `document.write`) or `eval`/`new Function`.
- [ ] URLs from data are validated before use in `href`/`src` (block `javascript:` and `data:` where unsafe).
- [ ] Third-party components that render HTML are known to be safe.

## Content Security Policy & headers
- [ ] CSP configured at the server/edge, without `unsafe-inline` / `unsafe-eval` (or exception documented).
- [ ] App works under that CSP (no inline event handlers or inline scripts).
- [ ] HSTS, nosniff, Referrer-Policy, frame-ancestors / clickjacking protection set (deployer config).

## Auth & session
- [ ] Session via httpOnly, Secure, SameSite cookies, or token storage justified in an ADR.
- [ ] No auth decisions only in the UI – backend enforces every permission.
- [ ] CSRF protection for cookie-based auth (SameSite + token/origin check on the API).
- [ ] Logout clears session and cached user data (TanStack Query cache, storages).

## Data handling
- [ ] No secrets in the bundle, env vars exposed to the browser, or source maps published to production.
- [ ] Data read from `localStorage`/`sessionStorage`/`IndexedDB` treated as untrusted.
- [ ] No sensitive data in URLs, logs, analytics or error trackers.

## Supply chain
- [ ] New dependencies needed, maintained, popular enough; names checked for typosquatting.
- [ ] Lockfile updated and committed; `npm audit` (or equivalent) clean for high/critical.
- [ ] No install scripts from unknown packages; CI installs with the lockfile only.

## Sources
- OWASP ASVS 5.0; OWASP XSS Prevention and CSP cheat sheets.
- React docs (`dangerouslySetInnerHTML` bypasses escaping).
- npm supply-chain incidents (compromised packages) – reason for strict dependency review.
