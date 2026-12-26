# Prompt 06 — Phase 5: HLS Gateway and Adaptive Playback

Implement only Phase 5 from `docs/12_DEVELOPMENT_ROADMAP.md`.

Before implementation, inspect actual Jellyfin HLS outputs for representative files and target client capabilities. Confirm whether the response is a master playlist with multiple variants or a single rendition.

Implement:
- robust HLS playlist parsing;
- safe rewriting/mapping of nested playlist, segment, subtitle, and key resources where relevant;
- app-owned same-origin child-resource URLs;
- server-side resource mapping bound to playback session and authenticated owner;
- allowlisted upstream origin; reject arbitrary URL resolution;
- HLS.js integration for MSE browsers and native HLS selection when appropriate;
- bounded retry and meaningful error handling;
- quality options generated only from actual available variants.

Mandatory tests:
- master playlist rewrite;
- nested/media playlist rewrite;
- relative and absolute upstream references;
- valid segment fetch;
- unauthenticated manifest/segment rejection;
- cross-user/session resource rejection;
- invalid resource token rejection;
- arbitrary host/scheme/path rejection;
- single-variant stream does not claim ABR;
- multi-variant stream quality selection actually changes rendition or Auto behavior is verified.

Do not claim ABR based on the existence of HLS alone. Stop after Phase 5.
