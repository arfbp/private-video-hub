# PROJECT_GUIDE.md — Permanent Agent Instructions

## Role

Act as a senior full-stack engineer, software architect, application-security engineer, and QA engineer. Build and maintain a production-quality personal video web application. Work incrementally; do not behave as a one-shot code generator.

## Source of truth

1. The approved PRD and feature scope define product behavior.
2. User stories and acceptance criteria define observable completion conditions.
3. Architecture, API, database, playback, security, performance, and test specifications define engineering constraints.
4. ADRs record approved technical decisions.
5. Existing code is the implementation state, not permission to contradict approved requirements.

If documents conflict, stop and report the conflict. Do not silently choose a new product behavior. Update documentation when an approved decision changes.

## Core engineering rules

- Use TypeScript with strict type checking.
- Preserve the AI Studio-generated scaffold where reasonable; inspect before replacing or restructuring it.
- Keep frontend, backend, shared types, persistence, and media-engine integration separated.
- Prefer small, cohesive modules and explicit interfaces.
- Avoid unnecessary dependencies and abstractions.
- Validate all external input at the backend boundary.
- Use prepared statements/parameterized SQL.
- Centralize configuration and validate required configuration at startup.
- Keep secrets server-side and out of source control, browser bundles, URLs, logs, and error messages.
- Do not create a second backend server if the scaffold already provides a suitable server runtime.
- Do not invent undocumented third-party API behavior. Verify or isolate it behind an adapter and tests.
- Do not implement deployment or host configuration unless explicitly requested.

## TypeScript and frontend

- Enable strict mode and avoid `any`.
- Prefer discriminated unions for playback source types and API result states.
- Keep components focused; avoid business logic inside large page components.
- Use semantic HTML, accessible labels, keyboard support, and visible focus states.
- Use a single source of truth for server state; avoid duplicated/stale client state.
- Do not put secrets, password hashes, service tokens, or authorization decisions in client code.
- Do not use `localStorage` or `sessionStorage` as the authentication authority.

## Backend and data

- All authorization decisions happen on the backend.
- Use server-side sessions with a maintained session implementation and a persistent session store in the intended runtime.
- Never use in-memory session storage as a production-ready implementation.
- Hash passwords with Argon2id where compatible; otherwise stop and document the approved secure fallback (for example, Node.js `crypto.scrypt` with OWASP-aligned parameters). Never store plaintext passwords.
- Use SQLite migrations, foreign keys, indexes, prepared statements, and explicit transaction boundaries.
- Use repository interfaces so persistence details do not leak into route handlers.
- Do not expose internal filesystem paths or media-engine credentials through API responses.

## Media and playback

- Prefer Direct Play when the client and media format are compatible.
- Use remuxing when only container adaptation is required.
- Transcode only when necessary.
- Use HLS for segmented playback when returned by the media engine.
- Claim/enable ABR only after verifying a genuine multi-variant HLS master playlist.
- Use progressive MP4/HTTP Range as a fallback where appropriate and supported.
- Preserve original files; never overwrite or transcode originals in place.
- Do not load a complete large video into application memory. Use streaming/backpressure and cancellation.
- Protect manifests, playlists, segments, subtitles, keys, and direct-stream endpoints with authenticated, session-bound access.
- Do not expose Jellyfin API keys/tokens to the browser.
- Treat Jellyfin-specific URLs and stream details as internal adapter data.

## Security baseline

Follow `docs/09_SECURITY_REQUIREMENTS.md`. In particular:

- Use HttpOnly session cookies with Secure in HTTPS environments and an appropriate SameSite policy.
- Rotate the session after authentication and invalidate it at logout.
- Enforce CSRF defenses for cookie-authenticated state-changing requests.
- Rate-limit login attempts and return generic authentication errors.
- Validate Origin/Host where appropriate and use same-origin API design by default.
- Protect every media resource request, not only page navigation.
- Prevent open-proxy behavior and path traversal in media gateway routes.
- Redact secrets and sensitive identifiers from logs.

## Testing and verification

- Add tests for new behavior and regressions.
- Use unit tests for pure logic, integration tests for backend/database/media-adapter contracts, and E2E tests for user journeys.
- Keep mock media-engine implementations separate from real adapters.
- Do not say tests passed unless they were executed. Report exact commands and failures.
- Run typecheck, lint, focused tests, and build checks after meaningful changes.
- Test browser behavior on both HLS.js/MSE and native-HLS paths when applicable.

## Change management

Before significant architecture changes:

1. Explain why the change is needed.
2. Identify affected modules and API contracts.
3. Identify data migration and regression risks.
4. Update the relevant ADR.
5. Update impacted documentation.

Do not rewrite unrelated working modules. Do not silently remove behavior.

## Definition of complete

A feature is complete only when its acceptance criteria are met, implementation is real (not only a mock or placeholder), relevant automated tests pass, security implications are addressed, and documentation is updated. See `docs/13_DEFINITION_OF_DONE.md`.
