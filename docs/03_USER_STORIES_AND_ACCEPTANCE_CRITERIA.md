# 03 — User Stories and Acceptance Criteria

Acceptance criteria are observable and testable. Use IDs in commits, tests, and task reports.

## Authentication

### AUTH-01 — Secure login (P0)

**Story:** As the owner, I want to log in so that only an authenticated browser can access my media library.

**Acceptance criteria:**

- Valid credentials create a server-side session.
- Invalid credentials are rejected with a generic message that does not reveal whether the username exists.
- Password verification occurs only on the backend.
- Passwords are stored only as a strong one-way hash; plaintext is never persisted or logged.
- The session identifier is rotated after successful authentication.
- Session cookie is HttpOnly; Secure is enabled in HTTPS environments; SameSite is configured deliberately.
- Login attempts are rate-limited.
- No public registration endpoint exists in the MVP.

### AUTH-02 — Session lifecycle (P0)

**Story:** As the owner, I want my authenticated session to survive refresh but expire or end safely.

**Acceptance criteria:**

- Reloading an authenticated page restores session state from the backend.
- Logout invalidates the session server-side and clears the cookie.
- Expired/revoked sessions cannot access protected APIs or media.
- Idle and absolute expiration are enforced server-side.
- The frontend does not treat a local storage value as proof of authentication.

### AUTH-03 — Protected resources (P0)

**Story:** As the owner, I want every private API and media resource to require authorization.

**Acceptance criteria:**

- Unauthenticated requests to library, metadata, playback-session, stream, HLS manifest, HLS child-resource, and subtitle routes return an authentication error.
- An authenticated user cannot use a guessed playback-session ID belonging to another session/user.
- Logout or session expiry prevents further segment/stream requests.
- Authorization is checked for every media resource request, not only when creating a playback session.

## Library

### LIB-01 — Browse library (P0)

**Story:** As the owner, I want to browse available videos so that I can choose what to watch.

**Acceptance criteria:**

- Library items come from the backend API, not from direct frontend calls to Jellyfin.
- The UI supports loading, empty, error, and populated states.
- Each card uses an opaque application media ID.
- Missing artwork or metadata does not crash the page.
- Results are paginated or bounded; the app does not fetch an unlimited library into memory.

### LIB-02 — Search and sort (P0)

**Acceptance criteria:**

- Search input is validated and bounded server-side.
- Search does not expose filesystem paths or raw media-engine URLs.
- Empty search returns a predictable default library view.
- Sort fields are allowlisted; raw user-provided SQL/order expressions are never accepted.

### LIB-03 — Media detail (P0)

**Acceptance criteria:**

- Detail view shows the fields available from the media engine.
- Unknown metadata is omitted or represented with a neutral placeholder.
- The page provides a clear Play action.

## Playback

### PLAY-01 — Playback decision (P0)

**Story:** As the owner, I want the application to choose a compatible playback mode without unnecessary transcoding.

**Acceptance criteria:**

- The backend obtains playback information from the media engine using its server-side credential.
- The decision is represented as a typed result: direct/progressive, HLS, or unsupported/error.
- Direct Play is preferred when compatible.
- Remuxing is preferred over video transcoding when only a container/streaming-format adaptation is needed.
- Transcoding is delegated to the media engine and used only when required.
- The app does not claim a mode that has not been verified from the media-engine response.

### PLAY-02 — Progressive Range playback (P0)

**Acceptance criteria:**

- The backend forwards valid `Range` requests to the media engine/source.
- Correct `206 Partial Content`, `Content-Range`, `Accept-Ranges`, and `Content-Length` behavior is preserved when supplied by upstream.
- Unsatisfiable ranges return `416` with appropriate range information when applicable.
- Full-file requests are streamed with backpressure and cancellation; the backend never buffers a multi-gigabyte file in full.
- Seeking works in supported browsers.
- Client disconnect cancels or closes upstream work where supported.

### PLAY-03 — HLS playback (P0)

**Acceptance criteria:**

- A valid HLS playlist loads and plays in a supported browser.
- HLS.js is used when needed and supported by MSE; native HLS is selected where supported and appropriate.
- Master/media playlists, nested playlists, segments, subtitles, and encryption-key resources (if used by the configured media engine) are protected by the authenticated application gateway.
- Relative and absolute upstream playlist URIs are safely rewritten or mapped to application-owned resource URLs.
- The gateway is not an open proxy: it only resolves resources associated with a valid playback session and trusted media-engine origin.
- Segment delivery is streamed rather than buffered unnecessarily.
- Network errors are surfaced and retried according to bounded retry policy.

### PLAY-04 — Adaptive quality (P0, conditional capability)

**Acceptance criteria:**

- Auto mode is displayed when the stream contains multiple valid variants and the player can select them.
- Manual choices are derived from actual available variants, not hardcoded labels.
- If the upstream stream is a single rendition, the UI does not claim ABR. It may show the actual available fixed quality, or no quality menu.
- HLS.js/native-HLS differences are handled without breaking playback.
- The player reports the active level where the selected playback implementation exposes it.

### PLAY-05 — Seeking (P0)

**Acceptance criteria:**

- The seek bar reflects duration and current playback time where known.
- Seeking is disabled or appropriately constrained when duration/seekability is unknown.
- Seeking does not create a new playback session for every seek.
- Errors during seek do not leave the UI permanently loading.

## Playback progress

### PROG-01 — Save progress (P0)

**Acceptance criteria:**

- Progress is saved periodically (default target: about every 10–15 seconds) and on pause, ended, and safe page-exit events.
- Updates are throttled/debounced to avoid excessive writes.
- Progress is associated with the authenticated owner and media ID.
- Duration and position are validated server-side.
- A failed progress save does not interrupt playback.

### PROG-02 — Resume playback (P0)

**Acceptance criteria:**

- When a saved position is meaningful and the item is not completed, the user can resume or restart.
- Near-complete items use a configurable completion threshold rather than being endlessly resumed near the end.
- Resume position is clamped to a valid range when duration is known.

## Responsive UI

### UI-01 — Desktop and mobile (P0)

**Acceptance criteria:**

- Login, library, detail, and playback layouts work at narrow mobile widths and desktop widths.
- Touch targets are usable on mobile.
- Playback controls do not overlap critical video content unnecessarily.
- Fullscreen/orientation changes do not break player state.
- Keyboard operation is available for core desktop controls.
- Text and controls maintain adequate contrast and visible focus.

## Error handling

### UX-01 — Actionable errors (P0)

**Acceptance criteria:**

- Authentication, library, and playback errors are distinct.
- User-facing errors never include stack traces, passwords, service tokens, filesystem paths, or raw upstream URLs.
- Retry is offered only for transient errors; unsupported codecs/formats explain that the source cannot currently be played.
- A failed playback start cleans up any partially-created playback session when possible.
