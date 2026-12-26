# 15 — Assumptions and Open Decisions

This document separates the current baseline from items that must be verified. The coding agent must not silently convert an assumption into a confirmed fact.

## Approved baseline assumptions

1. The application is for one owner in the MVP.
2. Public registration and multi-user roles are out of scope.
3. The user manages deployment and homelab infrastructure.
4. The original media remains in local storage and is not modified by the app.
5. Jellyfin is the initial media engine.
6. React + TypeScript is the frontend baseline because it aligns with AI Studio Build's current web-app scaffold; preserve the scaffold if it differs in a compatible way.
7. Node.js + TypeScript is the backend baseline; reuse existing server runtime and use Express only if a framework is required.
8. SQLite is the application-state database.
9. The frontend communicates only with the Local Video Hub API.
10. All private media access is authenticated.

## Must verify during Phase 0–5

| ID | Question / uncertainty | Required action | Decision gate |
|---|---|---|---|
| OQ-01 | Which backend server framework does the actual AI Studio scaffold provide? | Inspect project files before adding/replacing framework. | Phase 0 |
| OQ-02 | Is the chosen SQLite driver/session store compatible with the AI Studio runtime? | Install/smoke-test in a disposable branch; inspect native dependencies. | Phase 0/2 |
| OQ-03 | Which Jellyfin API version and authentication flow are available on the user's instance? | Verify official API docs and test against the target instance. | Phase 3 |
| OQ-04 | Can Jellyfin return a suitable HLS master playlist with multiple variants for representative media? | Inspect actual playback responses and test device profiles. | Phase 5 |
| OQ-05 | Can all child HLS resources be safely mapped/proxied through the application gateway? | Build adapter prototype and contract tests. | Phase 5 |
| OQ-06 | Which media types need remux/transcoding for the target browsers? | Build test media matrix; measure actual outcomes. | Phase 4/5 |
| OQ-07 | Does the owner require any upload/ingest UI? | Not in MVP; ask only if scope needs to change. | Future |
| OQ-08 | Is external/remote access required later? | Not in MVP; requires separate threat model and deployment design. | Future |
| OQ-09 | Is offline playback required? | Not in MVP. | Future |

## Decisions that must not be invented

- Exact target Jellyfin server version/API endpoint behavior.
- Actual available HLS resolutions/bitrates.
- Hardware acceleration availability.
- Browser support for a particular source codec.
- Exact TTFF/buffering guarantees.
- File upload requirements.
- Remote access requirements.

## Change control

When an open question is resolved, record:

- evidence/source or test result;
- selected option;
- alternatives considered;
- implications for API, database, UI, security, performance, and tests;
- relevant ADR update.
