# 07 — Database Specification

## 1. Purpose

SQLite stores application-owned account/session state, normalized media references/cache (if needed), playback progress, and preferences. Video files, HLS segments, and large artwork binaries must not be stored as BLOBs in the application database.

## 2. Design principles

- Use migrations; never mutate production schema ad hoc at application startup without versioning.
- Enable foreign keys.
- Use parameterized statements/prepared queries.
- Create indexes for common lookups.
- Use transactions for multi-row updates.
- Store timestamps in UTC (ISO 8601 text or integer epoch milliseconds; choose one consistently).
- Validate JSON columns on read/write.
- Keep media-engine IDs opaque and separate from application IDs.
- Do not store raw service credentials in the database.

## 3. Proposed schema

The agent may refine names/types only with a documented reason and matching migration/tests.

### `users`

| Column | Type | Rules |
|---|---|---|
| `id` | TEXT | Primary key, random/UUID. |
| `username` | TEXT | Unique, normalized, not an email requirement. |
| `password_hash` | TEXT | Argon2id encoded hash; never plaintext. |
| `is_active` | INTEGER | Boolean check constraint. |
| `created_at` | TEXT | UTC timestamp. |
| `updated_at` | TEXT | UTC timestamp. |

Only one owner account is supported in MVP. Do not build registration APIs.

### `sessions`

| Column | Type | Rules |
|---|---|---|
| `id_hash` | TEXT | Primary key; hash of opaque session ID where compatible with session-store design. |
| `user_id` | TEXT | FK to users. |
| `created_at` | TEXT | UTC timestamp. |
| `last_seen_at` | TEXT | UTC timestamp. |
| `expires_at` | TEXT | UTC timestamp. |
| `revoked_at` | TEXT | Nullable. |

The implementation may use a maintained Express session store instead of this exact table, provided persistence, expiration, rotation, revocation, and tests are satisfied. Never use the in-memory development store as production behavior.

### `media_items` (optional cache)

| Column | Type | Rules |
|---|---|---|
| `id` | TEXT | Application media ID, primary key. |
| `engine_item_id` | TEXT | Unique engine ID, never exposed unnecessarily. |
| `title` | TEXT | Normalized display title. |
| `duration_seconds` | REAL | Nullable, non-negative. |
| `media_type` | TEXT | Allowlisted type. |
| `metadata_json` | TEXT | Optional validated JSON; no filesystem paths or credentials. |
| `updated_at` | TEXT | UTC timestamp. |

If media metadata is inexpensive to fetch and caching adds complexity, omit this table for MVP and use a well-designed in-memory/request cache. Decide in ADR after testing actual library behavior.

### `playback_progress`

| Column | Type | Rules |
|---|---|---|
| `user_id` | TEXT | FK to users. |
| `media_id` | TEXT | Application media ID. |
| `position_seconds` | REAL | Non-negative. |
| `duration_seconds` | REAL | Nullable, non-negative. |
| `completed` | INTEGER | Boolean check constraint. |
| `updated_at` | TEXT | UTC timestamp. |
| — | — | Composite primary key (`user_id`, `media_id`). |

### `favorites` (P1)

Composite primary key (`user_id`, `media_id`) with `created_at`.

### `user_preferences` (P1)

Composite primary key (`user_id`, `preference_key`) with validated `value_json` and `updated_at`. Preference keys are allowlisted in application code.

## 4. Indexes

- Unique index on normalized `users.username`.
- Index on `sessions.expires_at` and `sessions.user_id`.
- Index on `playback_progress.user_id, updated_at DESC`.
- Index on `media_items.title` if local search is performed on cached records.
- Foreign-key indexes where query patterns require them.

## 5. Transactions and concurrency

- Wrap session rotation/revocation and related state changes in transactions where needed.
- Use an upsert for progress.
- Enable SQLite WAL mode when appropriate for the runtime and storage filesystem; verify behavior on the target filesystem before relying on it.
- Keep transactions short. Never hold a write transaction open while a network/media-engine request is in progress.

## 6. Migrations

- Number migrations sequentially.
- Migrations must be repeatable in a controlled migration runner and tracked in a schema-version table.
- Do not drop or rewrite user data without explicit migration logic and backup considerations.
- Add tests for fresh database creation and upgrade from the previous schema version.

## 7. Session-store choice

Prefer a maintained session middleware and compatible persistent store. Check package/native-module compatibility with the AI Studio runtime before implementation. If a compatible SQLite store is unavailable, propose alternatives and obtain approval. Do not quietly fall back to `MemoryStore` for a completed implementation.

## 8. Data retention

- Expired/revoked sessions are periodically cleaned up.
- Playback progress is retained until the user clears it or the app's documented retention policy says otherwise.
- Do not collect IP addresses, device fingerprints, or detailed browsing history unless needed and explicitly approved.
