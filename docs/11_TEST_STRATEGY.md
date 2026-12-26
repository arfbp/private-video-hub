# 11 — Test Strategy

## 1. Test pyramid

- **Unit tests:** pure functions, validators, mapping logic, progress rules, playback decision normalization, playlist URI mapping.
- **Integration tests:** API routes with SQLite test database, session store, media adapter contract, streaming gateway behavior.
- **End-to-end tests:** login → browse → play → seek → save progress → resume → logout.
- **Manual compatibility tests:** actual desktop and mobile browsers, including Safari/iOS native HLS and Android/Chromium HLS.js paths.

## 2. Recommended tooling

Use the toolchain already present in the AI Studio scaffold where possible. Baseline suggestions:

- Vitest for unit/integration tests;
- React Testing Library for component behavior;
- Playwright for browser E2E;
- a schema validator such as Zod for request/response contracts.

Do not add multiple overlapping test frameworks.

## 3. Unit test coverage

Required areas:

- request schema validation;
- opaque media ID validation;
- progress clamping and completion threshold;
- quality menu generation from actual variant list;
- no-ABR behavior for single-variant HLS;
- playback decision mapping;
- HLS playlist URI parsing/rewriting;
- session ownership checks;
- sort allowlist validation;
- error mapping/redaction.

## 4. Integration tests

- fresh SQLite database migration;
- migration from previous schema version;
- owner login and session persistence;
- logout/revocation;
- CSRF and rate-limit middleware;
- unauthenticated library/metadata request;
- authenticated library request through mock adapter;
- media-engine unavailable response;
- progressive Range `bytes=0-` and non-zero range;
- unsatisfiable Range response;
- HEAD stream response;
- client disconnect/cancellation;
- HLS master and nested playlist rewriting;
- segment resource authorization;
- session A cannot use session B resource handle;
- arbitrary upstream host/URL rejection;
- playback session close/expiry cleanup.

## 5. E2E user journeys

### E2E-01 — Login and library

1. Open app unauthenticated.
2. Verify redirect/login view.
3. Submit invalid credentials and verify generic error.
4. Submit valid test credentials.
5. Verify library loads and cards render.

### E2E-02 — HLS playback

1. Login.
2. Open an item with an HLS-capable test fixture.
3. Create playback session.
4. Verify manifest request succeeds.
5. Verify segment requests are application-owned and authorized.
6. Play, pause, seek, and verify no uncaught browser errors.
7. Verify quality options match actual variants.

### E2E-03 — Progressive large-file playback

1. Login.
2. Open a progressive test fixture.
3. Verify browser requests Range when appropriate.
4. Seek to a later position.
5. Verify `206`/`Content-Range` behavior where supported.
6. Confirm backend memory does not scale with entire file size.

### E2E-04 — Resume

1. Play to a known timestamp.
2. Pause and wait for progress save.
3. Leave player.
4. Return to item.
5. Verify resume prompt and correct approximate position.

### E2E-05 — Unauthorized access

1. Logout or clear session.
2. Attempt to request library, stream, manifest, and previously observed segment URLs.
3. Verify every protected request fails with auth error.

## 6. Media fixtures

Use small, redistributable or locally generated test fixtures. Include a matrix such as:

- MP4 with H.264/AAC;
- container/codec combination requiring remux or transcode;
- HLS master playlist with multiple variants;
- HLS with one rendition;
- subtitles and multiple audio tracks if supported;
- large sparse/generated progressive file for Range/memory testing.

Do not commit copyrighted media or multi-gigabyte fixtures to the repository. Document how the operator supplies local test media for integration tests.

## 7. Browser matrix

At minimum, test:

- Chrome or Edge desktop;
- Firefox desktop;
- Safari on macOS if available;
- Safari on iPhone/iPad for native HLS path;
- Chrome on Android for HLS.js/MSE path.

A browser's `canPlayType` or MediaCapabilities result is advisory; actual playback tests remain required.

## 8. Network tests

Use browser devtools or automated network throttling to test the profiles in `10_PERFORMANCE_AND_RELIABILITY.md`. Test transient disconnect, bandwidth reduction, and restoration. Record actual TTFF, rebuffering, request errors, and quality changes. Do not claim ABR works based only on a menu rendering.

## 9. Test data and secrets

Use disposable test accounts, fake credentials, and mock upstream tokens. Never place production media-engine credentials in tests or fixtures. Reset the test database between isolated test cases.

## 10. Release gate

All P0 acceptance criteria must have a test or explicit manual verification record. Security checks for the media gateway are mandatory. A passing UI snapshot alone is not sufficient.
