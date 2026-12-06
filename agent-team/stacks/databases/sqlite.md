---
name: sqlite
pack: databases
applies_to: [architect, developer, tester, code-reviewer, security-reviewer, db-engineer]
typical_use: local storage in .NET MAUI apps; small single-node Python services; local dev tools
---

# OVERLAY: SQLite

Database rules added to the roles listed above. Read "All roles" and your section.

## All roles
- SQLite is an embedded, single-file database. Good for on-device data and small
  services; **not** a stand-in for PostgreSQL in tests of PostgreSQL code.

## Developer – connection setup (every connection)
Run on **every new connection** (these settings are per connection, not stored):

```sql
PRAGMA journal_mode = WAL;     -- readers don't block the writer
PRAGMA foreign_keys = ON;      -- OFF by default! without it ON DELETE CASCADE silently does nothing
PRAGMA busy_timeout = 5000;    -- wait up to 5 s instead of failing with SQLITE_BUSY
PRAGMA synchronous = NORMAL;   -- safe with WAL, faster than FULL
```

- Use **one shared connection** (or a small pool) per database file and a single
  writer; wrap multi-statement writes in transactions.
- Parameterised statements only.
- Schema: use `STRICT` tables (SQLite 3.37+) when the library supports it;
  `INTEGER PRIMARY KEY` (exactly this spelling) for row IDs.
- Timestamps: store consistently as UTC ISO-8601 text or Unix integer – choose one
  in an ADR.
- Migrations: versioned scripts tracked with `PRAGMA user_version` (or the ORM's
  migration tool); run on app start before first use; never destructive without a
  backup copy.
- .NET MAUI: keep the DB file in `FileSystem.AppDataDirectory`; open the connection
  lazily in a service registered as singleton; apply the PRAGMAs right after opening.

## Backups
- Use the backup API / `sqlite3 .backup`, **not** a file copy while writing.
- In WAL mode run `PRAGMA wal_checkpoint(TRUNCATE)` before `VACUUM`.

## Tester
- In-memory (`:memory:`) DB is fine for SQLite-backed code; apply the same PRAGMAs
  (especially `foreign_keys`).
- Test migrations from every released schema version to the current one.

## Code reviewer – checklist
- [ ] PRAGMAs applied on every connection (incl. tests).
- [ ] Writes in transactions; no long write transactions on the UI thread.
- [ ] Migration bumps `user_version` and handles upgrade from older versions.

## Security reviewer – checklist
- [ ] No secrets or tokens stored in SQLite (use SecureStorage on mobile).
- [ ] Sensitive personal data only if required; encryption (e.g. SQLCipher) if NFRs demand it.
- [ ] DB file inside the app sandbox; excluded from backups if it holds sensitive data.

## Sources
- SQLite docs (WAL, foreign keys, STRICT tables, backup API); APSW `bestpractice` module.
- Community best-practice guides (pragmas, busy_timeout, synchronous=NORMAL).
