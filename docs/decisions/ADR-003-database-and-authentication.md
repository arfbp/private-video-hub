# ADR-003 — SQLite and Owner Authentication

- **Status:** Accepted baseline, implementation details require compatibility check
- **Date:** 2026-12-26

## Context

MVP is single-owner and needs only small application data: owner credential hash, sessions, progress, and preferences. A relational embedded database is sufficient.

## Decision

Use SQLite with migrations and a repository layer. Use server-side sessions with a maintained session middleware/store. Use Argon2id for password hashing where compatible with the target Node runtime. If the package or runtime is incompatible, stop and propose a secure fallback such as Node `crypto.scrypt`; do not silently weaken hashing.

## Consequences

- Low operational complexity.
- Database concurrency and file persistence need validation in the eventual runtime.
- Session storage must not use the in-memory development store as a production implementation.
- Initial owner provisioning must be server-side and must not ship default credentials.

## Revisit when

Multiple users, concurrent writes, remote access, or a runtime constraint justifies another database/session design.
