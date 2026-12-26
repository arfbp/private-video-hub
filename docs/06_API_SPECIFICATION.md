# 06 — API Specification

**Status:** Application-owned contract draft. Exact Jellyfin endpoint mapping belongs inside `JellyfinMediaEngineAdapter` and must be verified against the target Jellyfin version.

## 1. General conventions

- Base path: `/api`.
- Same-origin requests by default.
- JSON request/response except stream and HLS resource endpoints.
- Use opaque application IDs, never filesystem paths.
- Require authentication for all endpoints except login and explicitly public health status (if any).
- Validate query, params, headers, and body with schemas.
- Use bounded pagination (`limit` default 24; maximum 100 unless justified).
- Return consistent errors; never expose stack traces or upstream secrets.

## 2. Error shape

```json
{
  "error": {
    "code": "AUTH_REQUIRED",
    "message": "Authentication required.",
    "requestId": "opaque-request-id"
  }
}
```

Suggested codes: `VALIDATION_ERROR`, `AUTH_REQUIRED`, `AUTH_INVALID`, `FORBIDDEN`, `NOT_FOUND`, `RATE_LIMITED`, `MEDIA_ENGINE_UNAVAILABLE`, `PLAYBACK_UNSUPPORTED`, `PLAYBACK_SESSION_EXPIRED`, `UPSTREAM_MEDIA_ERROR`, `INTERNAL_ERROR`.

Use appropriate HTTP status codes: 400, 401, 403, 404, 409, 422, 429, 502/503, and 500 as applicable. Do not return 200 with an error object for failed requests.

## 3. Authentication endpoints

### `POST /api/auth/login`

Request:

```json
{ "username": "owner", "password": "user supplied password" }
```

Success: `200` with a minimal user/session summary. Set the session cookie in the response; do not return the raw session identifier in JSON.

Failure: generic `401` response. Apply rate limits. Do not reveal account existence.

### `POST /api/auth/logout`

Authenticated, CSRF-protected. Invalidate server-side session, clear cookie, return `204`.

### `GET /api/auth/session`

Returns `200` with minimal authenticated user state or `401`. Do not return password hash, session secret, service credentials, or internal configuration.

No registration or public password-reset endpoint in MVP.

## 4. Library endpoints

### `GET /api/library`

Query parameters:

- `page` or `cursor` (choose one pagination model and document consistently);
- `limit` (bounded);
- `sort` from an allowlist (e.g. `title`, `dateAdded`, `lastPlayed` where supported);
- `order` (`asc`/`desc`);
- optional `libraryId` if multiple libraries are exposed.

Response shape:

```json
{
  "items": [
    {
      "id": "app-media-id",
      "title": "Example title",
      "durationSeconds": 5400,
      "year": 2024,
      "imageUrl": "/api/media/app-media-id/artwork",
      "mediaType": "video"
    }
  ],
  "nextCursor": null
}
```

Fields may be null/omitted when unavailable. No internal path or upstream token.

### `GET /api/library/:mediaId`

Returns normalized detail metadata for one item. Validate opaque ID and enforce owner session.

### `GET /api/library/search?q=...`

Validate query length and result limit; apply server-side search. Do not pass raw query text into SQL fragments.

### `GET /api/media/:mediaId/artwork`

Authenticated artwork proxy. Restrict the upstream resource to the selected item's known artwork. Set safe cache headers appropriate for private media.

## 5. Playback endpoints

### `POST /api/playback-sessions`

Request:

```json
{
  "mediaId": "app-media-id",
  "clientCapabilities": {
    "mse": true,
    "nativeHls": false,
    "canPlayTypes": ["video/mp4; codecs=\"avc1.42E01E, mp4a.40.2\""],
    "preferredMode": "auto"
  }
}
```

The browser capability data is advisory and untrusted. The backend validates `mediaId`, checks session authorization, calls the media adapter, and creates an application playback session.

Example HLS response:

```json
{
  "playbackSessionId": "opaque-session-id",
  "mode": "hls",
  "streamUrl": "/api/playback-sessions/opaque-session-id/master.m3u8",
  "durationSeconds": 5400,
  "availableQualities": [
    { "id": "variant-a", "label": "720p", "height": 720, "bitrate": 2200000 },
    { "id": "variant-b", "label": "480p", "height": 480, "bitrate": 1000000 }
  ],
  "adaptive": true
}
```

Quality data must reflect actual source variants. For a single rendition, `adaptive` must be false and the list must not invent alternatives.

Example progressive response:

```json
{
  "playbackSessionId": "opaque-session-id",
  "mode": "progressive",
  "streamUrl": "/api/playback-sessions/opaque-session-id/file",
  "mimeType": "video/mp4",
  "supportsRange": true,
  "durationSeconds": 5400
}
```

### `GET /api/playback-sessions/:sessionId/master.m3u8`

Authenticated HLS manifest gateway. Fetch and safely rewrite the upstream playlist to application-owned child-resource URLs. Return the appropriate HLS content type and cache policy.

### `GET /api/playback-sessions/:sessionId/resources/:resourceToken`

Authenticated HLS child-resource gateway. Resolve the opaque token only from the server-side mapping for the active session. Support nested playlists, segments, subtitles, and keys as applicable. Never accept an arbitrary upstream URL.

### `GET` or `HEAD /api/playback-sessions/:sessionId/file`

Authenticated progressive stream gateway. Preserve Range semantics, HEAD behavior, status codes, and relevant headers. Stream with backpressure.

### `DELETE /api/playback-sessions/:sessionId`

Close application playback session and attempt to stop/close upstream playback/transcoding resources. Return `204` for a successful close or already-closed session.

## 6. Progress endpoints

### `GET /api/playback-progress`

Returns a bounded list of resume items for the authenticated owner.

### `PUT /api/playback-progress/:mediaId`

Request:

```json
{
  "positionSeconds": 1234.5,
  "durationSeconds": 5400,
  "completed": false
}
```

Server validates values, clamps position where duration is known, and associates it with the authenticated owner. Use an upsert.

## 7. Preferences endpoints (P1)

- `GET /api/preferences`
- `PATCH /api/preferences`

Allowlist preference keys and validate value schemas. Do not accept arbitrary settings objects.

## 8. API security requirements

- Cookie-authenticated write methods require CSRF protection.
- Validate Origin/Host for browser state-changing requests where practical.
- Rate-limit login and sensitive actions.
- Check authorization at every endpoint.
- Use request size limits.
- Set safe content types and prevent MIME confusion.
- Never reflect untrusted values into headers without validation.
- Avoid open redirects and open-proxy behavior.
- Do not leak upstream IDs/tokens unless explicitly normalized and safe.

## 9. API versioning

The MVP may begin at `/api` without a version prefix. If an incompatible contract change is required after client use begins, introduce `/api/v2` or a documented migration instead of silently breaking existing behavior.
