# Prompt 03 — Phase 2: Authentication and Persistence

Implement only Phase 2 from `docs/12_DEVELOPMENT_ROADMAP.md`.

Before coding, inspect the current backend scaffold and verify SQLite/session/password-hash package compatibility. Implement owner provisioning, password hashing, persistent server-side sessions, login/logout/current-session APIs, CSRF/origin checks, rate limiting, database migrations, repositories, and protected API middleware.

Requirements:
- no public registration;
- no default password;
- no plaintext password storage/logging;
- no frontend credential/session authority;
- no in-memory session store as a production implementation;
- no service secrets in client bundle;
- session rotation after login and server-side invalidation on logout.

Add integration tests for all AUTH-01/02/03 criteria. If native package/runtime compatibility fails, stop and propose a secure alternative; do not silently downgrade. Stop after Phase 2.
