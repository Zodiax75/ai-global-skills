---
name: security-checklist
stack: dotnet-maui
extends: roles/security-reviewer.base.md
standard: OWASP MASVS (+ MASTG), OWASP ASVS for the backend it calls
---

# CHECKLIST: Security review – .NET MAUI (mobile)

Apply in addition to `roles/security-reviewer.base.md`. References are MASVS groups.

## MASVS-STORAGE – data at rest
- [ ] Tokens, keys and credentials only in `SecureStorage` (Keychain / Android Keystore-backed) – never `Preferences`, files, SQLite plain columns or logs.
- [ ] App handles a missing SecureStorage value (e.g. after Android backup restore) by re-authenticating – no crash, no fallback to insecure storage.
- [ ] Sensitive data excluded from Android auto-backup where needed; no sensitive data in screenshots/app switcher previews for sensitive screens.
- [ ] Local SQLite contains no secrets; sensitive columns justified (encryption if required by NFRs).
- [ ] No sensitive data in logs, crash reports or analytics.

## MASVS-CRYPTO
- [ ] Platform crypto APIs only; no home-made crypto; no hard-coded keys or IVs.

## MASVS-AUTH
- [ ] Auth via the backend (OAuth2/OIDC with PKCE for public clients); no client secret in the app.
- [ ] Short-lived access tokens, refresh handled securely; logout clears tokens and cached user data.
- [ ] Biometric unlock (if any) protects a key in secure hardware, not just a UI flag.

## MASVS-NETWORK
- [ ] HTTPS only; no disabled certificate validation (no custom `ServerCertificateCustomValidationCallback` returning true).
- [ ] Android: no cleartext traffic allowed in release; iOS: no broad ATS exceptions.
- [ ] Certificate pinning only if required by NFRs (with a rotation plan).

## MASVS-PLATFORM
- [ ] Deep links / app links validate all parameters; no sensitive actions without user confirmation.
- [ ] WebViews: JavaScript and file access only if needed; no loading of untrusted URLs; no JS bridges exposing sensitive functions.
- [ ] Permissions requested are the minimum needed and declared with purpose strings.

## MASVS-CODE
- [ ] **No secrets in the app bundle** (API keys, connection strings) – anything in the bundle is public.
- [ ] Dependencies: `dotnet list package --vulnerable --include-transitive` clean; new packages justified.
- [ ] Release config: debug off, verbose logging off.

## MASVS-RESILIENCE (only if required by NFRs)
- [ ] Root/jailbreak detection or obfuscation only as defence in depth, never as a replacement for server-side controls.

## Backend calls
- [ ] All authorisation enforced on the server; the app never trusts its own checks.

## Sources
- OWASP MASVS v2 / MASTG; OWASP Mobile Application Security Cheat Sheet.
- .NET MAUI docs: Secure storage (backup/restore behaviour).
