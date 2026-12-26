# Prompt 04 — Phase 3: Media Adapter and Library

Implement only Phase 3 from `docs/12_DEVELOPMENT_ROADMAP.md`.

First verify the target Jellyfin API/version and authentication contract against official documentation and a test instance. Implement the `MediaEngineAdapter` interface and a Jellyfin adapter behind the backend. Map engine payloads to application-owned DTOs. Implement library list, search, detail, artwork proxy, pagination, and clear engine-unavailable states.

Security constraints:
- frontend never calls Jellyfin directly;
- Jellyfin service credentials stay server-side;
- no raw filesystem paths or private upstream URLs in responses;
- validate IDs, sorting, pagination, and search;
- artwork requests must be scoped to known media items.

Add adapter contract tests and backend integration tests. Clearly separate mock adapter from real adapter. Stop after Phase 3.
