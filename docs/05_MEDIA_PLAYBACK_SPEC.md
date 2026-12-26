# 05 — Media and Playback Specification

## 1. Playback strategy order

The media engine should choose the least expensive compatible strategy:

1. **Direct Play:** source container, codecs, tracks, and browser capability are compatible.
2. **Remux:** video/audio streams can remain encoded as-is, but the container/transport needs adaptation.
3. **Transcode:** the browser cannot decode the source or the required streaming output cannot be produced through remuxing.
4. **Unsupported:** the media engine cannot produce a valid playable source.

The application requests/consumes the media engine's playback decision. It must not guess that every MP4 file is compatible or that every MKV requires transcoding.

## 2. HLS and adaptive bitrate

HLS divides playback into playlist-described resources. It improves resilience and seeking behavior when the source is correctly packaged and the player can request segments independently. **Segmentation alone does not guarantee adaptive bitrate.** ABR requires a master playlist with multiple valid variants (or another verified adaptive mechanism).

Rules:

- Parse actual master/media playlist capabilities or rely on verified media-engine playback metadata.
- Populate quality choices from real available variants.
- Auto mode is available only when the player/source supports automatic variant selection.
- Do not create a hardcoded 360p/480p/720p/1080p menu unless those renditions exist.
- If the engine returns one HLS rendition only, describe playback as single-rendition HLS, not ABR.
- Any future custom FFmpeg rendition ladder requires a separate ADR, CPU/storage evaluation, and media-compatibility test plan. It is not an MVP assumption.

## 3. HLS.js and native HLS

- Use HLS.js when the browser supports Media Source Extensions and HLS.js reports support.
- Use the browser's native HLS implementation where available and appropriate (notably Safari/iOS behavior).
- Use a single HTMLVideoElement as the playback surface.
- Keep player state independent from library/detail components.
- Destroy HLS.js instances and detach listeners on source change/unmount.
- Do not run both HLS.js and native HLS against the same video element simultaneously.
- Handle fatal and non-fatal HLS errors deliberately; retry only transient network/timeout failures with bounded retry.
- Avoid infinite retry loops and repeated automatic source resets.

## 4. Authentication for video requests

Native HLS and HTML video requests do not offer the same flexible custom-header behavior as arbitrary fetch calls. The default architecture therefore uses same-origin application URLs and an authenticated HttpOnly cookie. The gateway must authorize the cookie on every playlist, segment, and stream request.

Do not place bearer tokens, Jellyfin tokens, passwords, or long-lived secrets in query strings. If a signed resource reference is needed for routing, it must be short-lived, opaque, bound to the authenticated playback session, and must not replace normal session authorization.

## 5. HLS gateway requirements

- Support master playlists and media playlists.
- Support relative child playlist/segment URIs.
- Safely rewrite child URIs to app-owned URLs.
- Preserve relevant playlist directives and metadata.
- Handle nested playlist requests.
- Support subtitle resources where provided.
- Support key URI resources if the engine uses HLS encryption; do not expose private upstream key URLs.
- Restrict upstream resolution to the configured media-engine origin and resources associated with the playback session.
- Reject traversal, unexpected schemes, unexpected hosts, and unrecognized resource identifiers.
- Set appropriate content types and cache behavior.
- Stream segment bodies with backpressure.
- Invalidate mappings when the playback session expires or closes.

A production-grade playlist parser should be used where practical; do not rewrite arbitrary playlists with fragile regular-expression substitutions.

## 6. Progressive HTTP Range requirements

For large-file playback, the backend gateway must preserve HTTP semantics:

- Forward `Range` and, where applicable, `If-Range`.
- Preserve upstream `206`, `200`, and `416` behavior.
- Preserve `Content-Range`, `Content-Length`, `Accept-Ranges`, `ETag`, and `Last-Modified` where valid.
- Do not claim `Accept-Ranges: bytes` unless range behavior is actually supported.
- Support browser cancellation and abort upstream work when safe.
- Use streaming pipes/backpressure; do not convert the response to a large in-memory buffer.
- Avoid caching private media in shared/public caches.

Range handling must be integration-tested with a file fixture larger than the test runtime's small memory budget.

## 7. Playback-session lifecycle

Application playback-session states:

- `creating`
- `ready`
- `playing` (client-reported state; best-effort)
- `closing`
- `closed`
- `failed`
- `expired`

Rules:

- Create a session only after checking user session and media ownership/library availability.
- Use a cryptographically random opaque ID; store only a hash where practical.
- Bind it to the authenticated owner and one media item.
- Set an expiry/idle timeout.
- Close the upstream engine session when playback ends or the app session expires, where supported.
- Do not allow a session ID alone to authorize access if the user session is invalid.
- Avoid creating a new server playback session on every seek or quality change unless the media engine requires it.

## 8. Playback progress

- Default save interval: 10–15 seconds while playing.
- Save immediately on pause and ended events.
- Use `visibilitychange`/page lifecycle events as best-effort supplemental saves, not the only save path.
- Throttle/debounce writes.
- Validate finite non-negative seconds and known duration.
- Store a completion state when the user reaches a configurable near-end threshold (initial suggestion: 90–95%; make it configurable in server/domain logic).
- Resume only if saved position is meaningful and item is not completed.
- Progress failure must not stop playback.

## 9. Player UX requirements

MVP:

- play/pause;
- seek bar and current/duration display;
- loading/buffering state;
- volume/mute;
- fullscreen;
- Auto/available quality selector;
- playback error state and bounded retry;
- resume/restart prompt when a saved position exists.

P1:

- subtitle selection;
- audio-track selection;
- playback speed;
- keyboard shortcuts;
- Picture-in-Picture if supported;
- thumbnail preview while seeking if reliable.

## 10. Device and format compatibility

Do not hardcode a universal codec matrix. Use browser capability APIs as hints and the media engine's authoritative playback decision. Test common fixtures across target browsers, including at least one Direct Play case, one HLS case, one remux/transcode case, subtitle/audio-track cases, and one large progressive Range case.

## 11. Failure and recovery

- Network interruption: bounded retry for transient HLS/resource errors; retain playback position.
- Media-engine outage: stop retries after a bounded policy and show service-unavailable state.
- Unsupported source: provide a clear error; do not loop on retries.
- Manifest parse error: record safe diagnostics and allow explicit retry.
- Session expiry: stop playback and require re-authentication.
- Source change: close old player instance and playback session before creating the next one.
