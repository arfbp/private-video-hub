# Prompt 05 — Phase 4: Playback Session and Progressive Range

Implement only Phase 4 from `docs/12_DEVELOPMENT_ROADMAP.md`.

Verify the target Jellyfin playback-info and progressive-stream contract before coding the adapter mapping. Implement application playback-session lifecycle and an authenticated progressive stream gateway.

Required:
- same-origin application stream URL;
- Range and HEAD behavior;
- correct forwarding/preservation of 206, 416, Content-Range, Content-Length, Accept-Ranges, ETag, and relevant headers when supported upstream;
- streaming with backpressure and cancellation;
- no whole-file buffering;
- per-request user and playback-session authorization;
- teardown/expiry cleanup;
- actual player integration and seek test.

Add tests for byte ranges, invalid ranges, HEAD, unauthenticated access, cross-session access, client disconnect, and large-file memory behavior. Do not implement HLS in this phase unless required for a shared type only. Stop after Phase 4.
