# Local Video Hub — Consolidated AI Studio Context Pack

This file combines the permanent agent guide, product and engineering specifications, and architecture decisions. The individual source documents remain authoritative; keep them in sync when an approved change is made.


---

# PROJECT_GUIDE.md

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

---

# docs/01_PRD.md

# 01 — Product Requirements Document (PRD)

**Product:** Local Video Hub  
**Version:** Draft 1.0  
**Status:** Baseline for technical planning  
**Primary user:** One owner / personal use

## 1. Product summary

Local Video Hub is a private, self-hosted video-library web application. The user stores original video files on local homelab storage and accesses them through a browser on desktop, tablet, or mobile. The application provides a secure login, library browsing, and reliable playback for varied file sizes and network conditions.

The application is a user-facing product layer. The initial media engine is Jellyfin, which is responsible for media discovery/metadata and playback preparation such as Direct Play, remuxing, and transcoding. The application must isolate that integration behind an adapter.

## 2. Problem statement

A browser that simply opens large video files may encounter codec/container incompatibility, slow startup, poor seeking behavior, or interruption on unstable connections. A personal media library also needs a real authentication boundary: hiding the UI behind a login form is insufficient if media endpoints or internal media-engine credentials remain public.

The product needs to:

- browse locally stored media without uploading it to a third-party cloud;
- use segmented streaming when available and useful;
- adapt quality only when the media engine provides valid adaptive renditions;
- preserve Direct Play for compatible media to avoid unnecessary transcoding;
- support large-file seeking using HTTP Range when progressive streaming is selected;
- protect application APIs and all media resources with backend authorization;
- provide a simple, responsive, personal streaming experience.

## 3. Product goals

1. Provide a reliable private video playback experience in modern desktop and mobile browsers.
2. Support original media files ranging from hundreds of megabytes to multiple gigabytes without loading the complete file into browser or backend memory.
3. Select an appropriate playback strategy: Direct Play, remux, HLS/transcode, or progressive Range fallback.
4. Provide adaptive quality when actual multi-variant HLS is available.
5. Secure all login, library, playback, and media-resource requests.
6. Resume playback from the last saved position.
7. Keep the codebase modular, testable, and independent of Jellyfin-specific details outside the media adapter.

## 4. Non-goals

The MVP is not intended to be a public streaming service or a multi-tenant product. It does not include public registration, payment, social features, cloud upload/storage, media editing, DRM, public share links, native mobile apps, or a general-purpose transcoding management console.

Host installation, Docker Compose, Caddy/reverse-proxy configuration, DNS, TLS provisioning, storage mounting, hardware driver setup, and production deployment are explicitly outside this application-build scope.

## 5. Target user and operating context

- One owner uses the application.
- Access is intended for a private local network initially.
- The client may be a desktop browser, Android browser, iPhone/iPad Safari, or tablet browser.
- The media library lives outside the frontend and is managed by the media engine or the owner's filesystem workflow.
- The application must not assume all media is MP4/H.264/AAC.
- The application must not assume every browser supports the same codecs or HLS mode.

## 6. Product principles

- **Privacy first:** authentication and authorization are server-side.
- **Original preservation:** original files are never modified by playback processing.
- **Playback efficiency:** Direct Play when possible; transcode only when needed.
- **Graceful degradation:** use a supported fallback rather than crashing when a format or playback mode is unavailable.
- **Truthful quality controls:** do not show selectable quality levels that do not exist upstream.
- **Progressive enhancement:** core browse/play flow works on supported mobile and desktop browsers.
- **Maintainability:** UI is not coupled to Jellyfin response formats.

## 7. MVP outcomes

A successful MVP allows the owner to:

1. authenticate with a locally provisioned account;
2. see a media library and basic metadata/artwork;
3. search and sort items;
4. open a media detail or playback view;
5. play a compatible item through Direct Play or progressive Range;
6. play a supported HLS stream;
7. use Auto quality only where the actual HLS stream supports multiple variants;
8. seek, pause, resume, and save playback progress;
9. continue playback after a page refresh or return visit;
10. receive clear errors for unsupported or unavailable media.

## 8. Product success measures

Measure at minimum:

- successful login rate in functional tests;
- successful library load rate;
- successful playback start rate by playback mode;
- time to first frame (TTFF) under a documented test network and media fixture;
- rebuffer ratio and count for test sessions;
- successful seek rate on progressive and HLS streams;
- playback resume accuracy;
- unauthorized media request rejection rate;
- JavaScript runtime errors and failed media requests.

Do not use one universal startup-time promise for all file sizes, codecs, devices, or network conditions. Establish a repeatable test fixture and report performance by browser, media type, playback mode, and network profile.

## 9. Product constraints

- The first media engine is Jellyfin.
- Frontend: React + TypeScript, respecting the existing AI Studio scaffold.
- Backend: Node.js + TypeScript, using the existing scaffold server or Express if a framework is needed.
- Application data: SQLite.
- Password hashing: Argon2id when runtime-compatible.
- Player: HTML5 video, HLS.js for MSE-compatible browsers, native HLS where suitable.
- The app must remain same-origin by default so cookie-based authentication can protect native video requests.

## 10. MVP release definition

The MVP is not complete until all P0 acceptance criteria in `03_USER_STORIES_AND_ACCEPTANCE_CRITERIA.md` pass, the end-to-end login-to-playback journey works against a real media-engine integration, and security tests prove that unauthorized users cannot fetch manifests, segments, direct streams, subtitles, or metadata.

---

# docs/02_SCOPE_AND_FEATURES.md

# 02 — Scope and Feature Catalogue

## Priority definitions

- **P0:** Required for the first usable MVP.
- **P1:** Important follow-up feature; not a blocker for the first end-to-end MVP unless it affects playback correctness/security.
- **P2:** Optional enhancement; defer until core reliability is established.

## P0 — MVP

| ID | Feature | Expected behavior |
|---|---|---|
| AUTH-01 | Login | Single owner can authenticate using backend-validated credentials. |
| AUTH-02 | Session | Session persists across refresh and is invalidated on logout/expiry. |
| AUTH-03 | Route/API protection | Unauthenticated users cannot access private app APIs or media. |
| LIB-01 | Library home | Show available media from the media engine. |
| LIB-02 | Search | Search titles using server-side query parameters and bounded results. |
| LIB-03 | Media detail | Display title, duration, artwork, and available media metadata. |
| PLAY-01 | Playback decision | Backend/media engine chooses Direct Play, remux, HLS, or unsupported. |
| PLAY-02 | Progressive stream | Support HTTP Range correctly when a progressive source is selected. |
| PLAY-03 | HLS playback | Play a valid HLS manifest and its protected child resources. |
| PLAY-04 | Quality selection | Show Auto and only quality choices actually available from the source. |
| PLAY-05 | Seeking | Support seeking appropriate to selected playback mode. |
| PROG-01 | Playback progress | Save position periodically and on pause/exit/end. |
| PROG-02 | Resume | Offer resume from saved position, with restart option. |
| UI-01 | Responsive UI | Core browse and playback flows work on desktop and mobile layouts. |
| UX-01 | Error states | Show actionable but non-sensitive playback/auth/library errors. |

## P1 — Post-MVP

| ID | Feature | Notes |
|---|---|---|
| META-01 | Subtitle selection | Select embedded or external subtitle tracks exposed by the media engine. |
| META-02 | Audio track selection | Select available audio tracks. |
| LIB-04 | Continue watching row | Resume items with saved progress below completion threshold. |
| LIB-05 | Recently added row | If reliable sort metadata is available. |
| LIB-06 | Favorites | Personal favorite flag stored by the app. |
| UI-02 | Keyboard shortcuts | Space/K, arrows, M, F where not conflicting with browser defaults. |
| UI-03 | Playback speed | Standard speed options if supported by browser/media. |
| UI-04 | Picture-in-Picture | Use browser capability detection and graceful fallback. |
| META-03 | Thumbnail scrubbing | Optional; only if media engine exposes timestamp images efficiently. |

## P2 — Later / optional

- Collections and custom playlists.
- Detailed playback statistics.
- User-configurable quality defaults.
- Multiple libraries and custom categories.
- Advanced media diagnostics view.
- Multiple owner profiles or household users (requires a new security/product review).

## Explicitly excluded from MVP

- Public sign-up or password reset by email.
- Multiple users/roles.
- Browser-based media upload.
- Editing/deleting original media.
- In-browser transcoding.
- DRM or protected commercial media.
- Public links or unauthenticated embeds.
- Third-party cloud media storage.
- Remote-access and reverse-proxy setup.
- Deployment and homelab host automation.

## Scope guard

If the coding agent proposes a feature not listed here, it must explain why the feature is required for a P0 journey. Otherwise, record it as a proposed P1/P2 item and do not implement it without approval.

---

# docs/03_USER_STORIES_AND_ACCEPTANCE_CRITERIA.md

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

---

# docs/04_SYSTEM_ARCHITECTURE.md

# 04 — System Architecture

## 1. Architecture overview

Use a same-origin web application with a clear separation between browser UI, Local Video Hub backend, application database, and media engine.

```text
Desktop / Mobile Browser
        |
        | HTTPS, same-origin cookie session
        v
Local Video Hub Web App
  - React + TypeScript UI
  - HTML5 Video + HLS.js / native HLS
        |
        | /api/* (application contract only)
        v
Node.js + TypeScript Backend
  - Auth / session middleware
  - Library and playback services
  - API validation and error handling
  - Playback gateway / Range proxy
  - MediaEngineAdapter interface
        |                         |
        |                         v
        |                    SQLite database
        |                    - owner account
        |                    - sessions
        |                    - media cache (optional)
        |                    - playback progress
        |                    - preferences/favorites
        v
Jellyfin Media Engine (server-side integration)
  - Library metadata
  - Playback information
  - Direct Play / remux / transcode
  - HLS and media resources
        |
        v
Original media storage (read-only from app perspective)
```

This is a logical architecture. The application must fit the actual AI Studio scaffold; do not create two HTTP servers or duplicate frontend build systems.

## 2. Recommended application stack

| Layer | Baseline | Notes |
|---|---|---|
| Frontend | React + TypeScript | Use AI Studio's generated scaffold. |
| Build | Existing scaffold (Vite if present) | Do not replace without evidence. |
| Styling | Tailwind CSS or existing styling system | Use design tokens and reusable primitives. |
| Player | HTML5 Video + HLS.js | Native HLS path where suitable. |
| Backend | Node.js + TypeScript | Reuse current server runtime. |
| HTTP framework | Express if needed | Preserve scaffold's equivalent server if already provided. |
| Validation | Zod or equivalent schema validator | Validate requests and external adapter responses. |
| Database | SQLite | Small, single-owner application state. |
| Data access | Repository layer + SQL migrations | Prefer prepared statements. |
| Password hashing | Argon2id | Verify package/runtime compatibility. |
| Testing | Vitest or existing runner; Playwright E2E | Preserve existing tooling if adequate. |

Dependency versions must be selected from the current supported versions available in the AI Studio runtime. Do not hardcode outdated versions into docs or install a dependency before checking compatibility.

## 3. Major modules

### Frontend

- `auth`: login form, session bootstrap, logout.
- `library`: browse, search, sorting, pagination, cards.
- `media-detail`: metadata and play action.
- `player`: video element, HLS.js/native selection, controls, quality menu, subtitle/audio selection when supported.
- `progress`: resume prompt and progress synchronization.
- `settings`: minimal playback preferences and diagnostics (P1).
- `shared`: typed API client, route guards for UX only, design system, errors.

Frontend route guards are not security controls. The backend must authorize every private request.

### Backend

- `auth`: login, logout, current session, rate limiting, CSRF.
- `library`: normalized library API and item mapping.
- `playback`: session creation/close, decision mapping, progress.
- `media-gateway`: authenticated HLS resource proxy and progressive Range proxy.
- `media-engine`: adapter interface and Jellyfin adapter.
- `persistence`: database, migrations, repositories.
- `config`: validated server-only settings.
- `observability`: structured logs with sensitive data redacted.

## 4. MediaEngineAdapter boundary

Define an application-owned interface. UI and business services must not import Jellyfin SDK types directly.

Suggested capabilities:

```ts
interface MediaEngineAdapter {
  healthCheck(): Promise<EngineHealth>;
  listLibraries(query: LibraryQuery): Promise<LibraryPage>;
  getMediaItem(engineItemId: string): Promise<EngineMediaItem | null>;
  searchMedia(query: MediaSearchQuery): Promise<MediaPage>;
  getPlaybackInfo(input: PlaybackInfoInput): Promise<PlaybackDecision>;
  createPlaybackSession(input: CreateEnginePlaybackInput): Promise<EnginePlaybackSession>;
  openProgressiveStream(input: ProgressiveStreamInput): Promise<UpstreamStream>;
  resolveHlsResource(input: HlsResourceInput): Promise<UpstreamStreamOrManifest>;
  getArtwork(input: ArtworkInput): Promise<UpstreamStream>;
  getSubtitleTracks(input: SubtitleQuery): Promise<SubtitleTrack[]>;
  closePlaybackSession(input: ClosePlaybackInput): Promise<void>;
}
```

This is a design contract, not a claim that Jellyfin exposes every operation through one exact endpoint. The adapter maps verified Jellyfin APIs into this interface. Any unsupported adapter capability must return an explicit `not_supported` result.

## 5. Playback gateway design

The browser must receive Local Video Hub URLs, not a Jellyfin API key or internal credential. The backend creates a playback session after authenticating the owner and validating the application media ID.

For Direct/Progressive playback:

1. Browser requests a playback session.
2. Backend asks the adapter for playback information.
3. Backend creates an opaque application playback session.
4. Browser receives an application-owned stream URL.
5. Browser sends Range requests to the application gateway.
6. Gateway authorizes the app session and forwards Range/conditional headers to the trusted upstream.
7. Gateway streams response bytes with backpressure; it does not buffer the whole video.

For HLS playback:

1. Backend asks the adapter/media engine for a real HLS source.
2. Backend stores a session-bound mapping of upstream manifest/resources.
3. Browser receives an application-owned manifest URL.
4. Gateway parses the playlist and rewrites resource references to opaque application resource URLs.
5. Every child playlist, segment, subtitle, or key request is authenticated and resolved only through that playback session's mapping.
6. The gateway streams the resource from the trusted media engine.

Do not accept arbitrary upstream URLs from the client. Do not implement an unrestricted proxy endpoint. Resource mappings should be unguessable, session-bound, expiring, and invalidated when the playback session closes.

## 6. Server-side secrets

Jellyfin service credentials and all private configuration exist only in server-side environment/configuration. They must never be returned in an API response, embedded in HTML, inserted into HLS URLs sent to the browser, or logged.

## 7. Application database boundary

Use a repository layer so routes and services do not execute ad hoc SQL. SQLite stores application-owned state; media files and heavy transcode outputs are not stored in SQLite.

## 8. Failure isolation

- If Jellyfin is unavailable, show a media-service unavailable state; login can still work.
- If library metadata fails, do not crash the entire application shell.
- If progress persistence fails, playback continues and the failure is logged safely.
- If a stream fails, clean up the playback session where possible.
- If a resource is not supported, return a typed error instead of silently guessing.

## 9. Deployment boundary

The user owns deployment. Build only configuration interfaces, environment-variable documentation, health checks, and runtime assumptions required by the application. Do not add homelab installation scripts, Docker Compose, reverse-proxy setup, or hardware-driver instructions unless separately requested.

---

# docs/05_MEDIA_PLAYBACK_SPEC.md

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

---

# docs/06_API_SPECIFICATION.md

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

---

# docs/07_DATABASE_SPECIFICATION.md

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

---

# docs/08_UI_UX_SPECIFICATION.md

# 08 — UI/UX Specification

## 1. Product experience

The interface should feel like a focused personal media library, not a public social platform. Prefer a calm, dark-first visual system with readable typography, clear artwork, restrained motion, and low-friction playback. A light theme is optional P2.

## 2. Information architecture

MVP routes:

- `/login` — login form.
- `/` — library home / continue watching (continue row may be P1).
- `/library/:mediaId` — media detail.
- `/watch/:mediaId` — playback page.

Optional P1:

- `/settings` — playback preferences and app diagnostics.

Navigation must not imply authorization. Private route redirects are UX behavior; backend protection is mandatory.

## 3. Login screen

- Minimal username/password form.
- Show/hide password control.
- Submit loading state and disabled duplicate submission.
- Generic authentication error.
- No public registration, forgotten-password link, or provider login in MVP.
- Accessible labels, keyboard submission, and visible focus.

## 4. Library home

- Responsive grid or list of media cards.
- Each card: artwork, title, optional year, optional duration.
- Search field and small allowlisted sort control.
- Loading skeleton, empty-library state, service-unavailable state, and retry.
- Lazy-load images and use bounded/paginated data.
- Avoid automatically fetching every item's full metadata.

## 5. Media detail

- Poster/artwork area.
- Title and available metadata.
- Play button.
- Resume action if a valid saved position exists.
- Restart action when resume prompt is relevant.
- Do not invent missing metadata or display raw engine identifiers.

## 6. Player page

- Video area maintains correct aspect ratio and supports fullscreen.
- Controls include play/pause, timeline, elapsed/duration, volume/mute, fullscreen.
- Show a loading/buffering indicator without blocking the whole page unnecessarily.
- Quality menu reflects actual available renditions only.
- Show playback mode/diagnostics only in a restrained optional panel (P1).
- If an error occurs, show a concise message and a retry action only where retry is reasonable.
- On mobile, controls must be touch-friendly and account for safe areas/orientation changes.

## 7. Responsive behavior

Test at minimum:

- narrow phone: 360 CSS px wide;
- larger phone: 390–430 CSS px wide;
- tablet portrait and landscape;
- desktop: 1280 CSS px and wider.

Do not rely on hover for essential controls. Use touch interaction on mobile and keyboard navigation on desktop.

## 8. Design system

Define reusable tokens for:

- background/surface/elevated surface;
- primary/secondary text and muted text;
- accent and focus ring;
- border and divider;
- spacing scale;
- radii;
- typography scale;
- responsive breakpoints;
- z-index layers for player controls, overlays, and dialogs.

Avoid one-off styling values scattered throughout the app. Keep contrast and focus states accessible.

## 9. Accessibility

- Semantic landmarks and headings.
- Form labels and input error association.
- Keyboard access to navigation and player controls.
- Visible focus indicators.
- Appropriate ARIA only where native semantics are insufficient.
- Do not use color alone to communicate errors or active quality.
- Respect reduced-motion preference.

## 10. UI state model

Every data-driven page should explicitly handle:

- loading;
- success with data;
- success but empty;
- recoverable error;
- authentication expired;
- unavailable media service.

Avoid ambiguous endless spinners. Use stable error boundaries so player failures do not crash the library shell.

## 11. Mobile playback notes

- Test iOS Safari native HLS behavior separately from Android Chrome/HLS.js.
- Do not assume autoplay with sound is allowed.
- Ensure the video element can enter native fullscreen where supported.
- Handle page visibility and orientation transitions without creating duplicate playback sessions.
- Avoid placing custom controls in areas obscured by browser/system UI.

---

# docs/09_SECURITY_REQUIREMENTS.md

# 09 — Security Requirements

Security is a release blocker, not a later polish item. The MVP has one owner, but private media and server credentials still require strong access control.

## 1. Threat model

Protect against:

- unauthenticated users requesting private APIs or media;
- a logged-in browser guessing another playback resource ID;
- exposed Jellyfin API credentials or tokens;
- playlist rewriting becoming an open proxy;
- path traversal or arbitrary upstream URL resolution;
- session theft/replay and fixation;
- CSRF against cookie-authenticated state-changing routes;
- brute-force login attempts;
- accidental exposure through logs, errors, source maps, or browser bundles;
- malformed media-engine responses and untrusted metadata.

This is not a substitute for network-layer protection by the deployment owner. Application security must still hold even if an API endpoint is reached directly.

## 2. Credential storage

- Store password hashes only.
- Prefer Argon2id with parameters reviewed against current OWASP guidance and practical server resources.
- If Argon2id cannot run in the target Node runtime, document the constraint and use a reviewed Node `crypto.scrypt` configuration as an approved fallback. Do not silently downgrade to plain SHA-256, MD5, or reversible encryption.
- Use a one-time server-side owner-provisioning command/process. Do not ship a default password.
- Do not add public registration in MVP.
- Never place the owner password or Jellyfin service credential in frontend code, Vite `VITE_*` variables, HTML, query strings, or source-controlled files.

## 3. Session management

- Use maintained server-side session middleware and a persistent session store for the intended runtime.
- Set a high-entropy session identifier.
- Rotate the session ID after successful login and other privilege changes.
- Invalidate the server session on logout.
- Enforce idle and absolute expiration server-side.
- Cookie: HttpOnly; Secure in HTTPS environments; deliberate SameSite policy; Path `/`; omit Domain when using a host-only cookie.
- Consider a `__Host-` cookie name when HTTPS/host requirements are satisfied.
- Never store the authoritative session token in localStorage or sessionStorage.
- Do not use in-memory session storage as a production implementation.

## 4. CSRF and browser origin controls

- Cookie-authenticated state-changing requests require CSRF protection (token or a validated equivalent pattern).
- Validate Origin/Host for state-changing browser requests where practical.
- SameSite is defense-in-depth, not the only CSRF defense.
- Keep API same-origin by default; avoid permissive CORS.
- If CORS is ever required, allowlist exact origins and credentials deliberately; never combine wildcard origins with credentials.

## 5. Authorization

- Backend middleware protects every private API route.
- Route-level resource authorization is required for each media item and playback session.
- HLS master playlist, nested playlists, segments, subtitles, and keys each require authorization.
- Progressive stream GET/HEAD requests require authorization on every request.
- An app playback-session ID does not replace a valid authenticated user session.
- Verify the requested media item belongs to the configured library/owner scope.

## 6. Media gateway hardening

- No endpoint may accept an arbitrary URL to fetch.
- Only configured media-engine origins may be contacted.
- Child-resource references must map to resources discovered from a valid engine response and bound to a playback session.
- Reject unexpected schemes, hosts, ports, and traversal segments.
- Do not include private service tokens in browser-visible playlist URLs.
- Use opaque, unguessable resource handles and short lifetimes.
- Avoid logging full upstream URLs if they contain sensitive query parameters.
- Set safe content types and prevent content sniffing where applicable.
- Do not cache private streams in shared caches.

## 7. Input and output safety

- Validate route params, query strings, JSON bodies, and headers.
- Bound string lengths and page sizes.
- Allowlist sorting fields and preference keys.
- Use parameterized database queries.
- Treat media metadata/title/subtitle names as untrusted display data; render as text, not raw HTML.
- Prevent header injection in forwarded/re-written resource values.
- Apply request body size limits.

## 8. Login protections

- Rate-limit by account and source signals appropriate to the deployment.
- Use generic authentication failure messages.
- Apply a sensible delay/backoff without enabling trivial denial of service.
- Do not lock the only owner out indefinitely; provide a documented server-side recovery path owned by the operator.
- Avoid verbose auth logs.

## 9. Secrets and configuration

- Validate required secrets at backend startup.
- Never print secrets during startup or exception handling.
- Separate public build-time configuration from server-only environment variables.
- Never use `VITE_` or other client-exposed prefixes for secrets.
- Rotate service credentials if they may have been exposed.

## 10. Logging and privacy

- Use structured logs with request IDs.
- Redact password, cookie, Authorization header, API token, and sensitive URL query parameters.
- Do not log media contents or full local file paths.
- Avoid collecting IP/device fingerprint data unless explicitly necessary.
- Return generic external errors; retain safe diagnostic detail only in server logs.

## 11. Security verification checklist

- [ ] Login rejects invalid credentials generically.
- [ ] Session ID rotates after login.
- [ ] Logout invalidates the server-side session.
- [ ] Expired session is rejected.
- [ ] CSRF/origin checks protect mutations.
- [ ] Unauthenticated library API is rejected.
- [ ] Unauthenticated HLS manifest is rejected.
- [ ] Unauthenticated HLS segment is rejected.
- [ ] Unauthenticated progressive Range request is rejected.
- [ ] Session A cannot reuse a playback resource from session B.
- [ ] Arbitrary URL/open-proxy attempts are rejected.
- [ ] Path traversal attempts are rejected.
- [ ] Frontend build contains no Jellyfin credential or password hash.
- [ ] Logs contain no session cookies or service tokens.

## 12. References

- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

---

# docs/10_PERFORMANCE_AND_RELIABILITY.md

# 10 — Performance and Reliability Requirements

## 1. Performance philosophy

Measure real user-visible behavior. Do not equate file size alone with playback difficulty: bitrate, codec, resolution, frame rate, container, client decoding support, transcoding mode, storage throughput, and network conditions all matter.

## 2. Core performance indicators

Collect/test:

- app shell load time;
- library API latency and render time;
- time to first frame (TTFF);
- rebuffer count and rebuffer ratio;
- segment request latency and error rate;
- seek completion time;
- playback recovery after a network interruption;
- backend memory under large progressive streams;
- CPU and transcode behavior (reported by the engine, if available).

## 3. Test profiles

Use repeatable test fixtures and record browser/device details.

| Profile | Suggested network | Purpose |
|---|---|---|
| LAN baseline | Stable local network, low RTT | Establish normal TTFF and seek baseline. |
| Moderate bandwidth | 5 Mbps down, 100 ms RTT | Verify startup and quality selection. |
| Constrained | 1–2 Mbps down, 150–250 ms RTT | Verify low-bitrate behavior and recovery. |
| Variable | Bandwidth changes during playback | Verify ABR, buffering, and retry. |
| Interrupted | Brief disconnect then restore | Verify recovery without app crash. |

These profiles are test targets, not guarantees that every video will start within a fixed time.

## 4. Suggested acceptance targets

Targets must be measured and adjusted after a baseline exists:

- API library page for a normal bounded result: p95 under 500 ms in the local test environment, excluding media-engine outage.
- App shell should become interactive without waiting for media artwork or full library metadata.
- Backend memory should remain approximately constant during a large progressive transfer; memory must not grow proportionally to the entire file size.
- Progress writes should be throttled to approximately one write every 10–15 seconds during playback plus pause/end events.
- HLS retry policy must be bounded and recover from a transient interruption without a full page reload where the player supports recovery.
- No unbounded retries, polling loops, or background transcoding initiated merely by opening the library.

TTFF and rebuffer targets should be set after selecting known media fixtures and a reproducible device/network. Do not hardcode a misleading universal threshold.

## 5. Frontend optimization

- Lazy-load artwork and noncritical screens.
- Paginate/bound library results.
- Avoid fetching full media metadata for every card.
- Avoid unnecessary player re-renders during time updates.
- Use refs or appropriately isolated state for high-frequency playback events.
- Destroy HLS.js and media event listeners on unmount/source change.
- Avoid large UI dependencies without measurable value.
- Use responsive image sizes and caching where safe.

## 6. Backend optimization

- Stream media bytes with backpressure.
- Do not read complete video files into memory.
- Use bounded concurrent upstream requests.
- Apply request timeouts appropriately, but do not use a short generic timeout that kills long-lived media streams.
- Separate ordinary API timeout policy from streaming timeout/idle policy.
- Cache small, non-sensitive library metadata only where it improves measured latency.
- Never cache session-protected media across users/sessions in a shared cache.
- Keep database transactions short and never hold them during upstream network I/O.

## 7. Media optimization

- Prefer Direct Play.
- Remux if possible before full video transcode.
- Avoid transcoding at library scan time.
- Do not pre-generate every resolution for every file in the MVP.
- Use engine-provided HLS/ABR where verified.
- If future pre-transcoding is considered, evaluate storage multiplication, processing queue, failure recovery, and cleanup policy in a new ADR.

## 8. Resilience

- Retry transient network errors with exponential backoff and a maximum attempt count.
- Do not retry authentication failures, unsupported formats, or invalid requests automatically.
- Add request cancellation and cleanup.
- Ensure player teardown closes app playback sessions best-effort.
- Expire abandoned playback sessions server-side.
- Handle media-engine unavailable/slow states without crashing the app shell.
- Preserve last known progress even when progress API is temporarily unavailable.

## 9. Observability

Use structured logs and stable error codes. For playback diagnostics, record safe metadata such as app playback ID, mode, duration, and error category; do not log credentials, raw tokens, or sensitive upstream URLs. Include request IDs so frontend error reports can be correlated with server logs.

---

# docs/11_TEST_STRATEGY.md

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

---

# docs/12_DEVELOPMENT_ROADMAP.md

# 12 — Development Roadmap

Build in small, demonstrable increments. Do not implement all phases in one prompt.

## Phase 0 — Repository and engineering foundation

**Goal:** Understand and stabilize the AI Studio scaffold.

Tasks:
- inspect current scaffold and runtime;
- confirm React/TypeScript/build setup;
- establish source structure without unnecessary rewrites;
- add strict TypeScript, lint, formatter, and test commands as needed;
- define API error format and configuration validation;
- create a traceability map from P0 requirements to modules/tests;
- record actual dependency/runtime constraints.

Exit criteria:
- app builds;
- typecheck/lint/test commands run;
- source structure and boundaries are documented;
- no product feature is falsely marked complete.

## Phase 1 — UI shell and design system

**Goal:** Build responsive, accessible UI with mocked data only where necessary.

Tasks:
- design tokens and reusable components;
- login screen;
- library shell with loading/empty/error states;
- media detail shell;
- player page shell;
- responsive desktop/mobile layouts.

Exit criteria:
- route flows work visually;
- keyboard and touch basics work;
- mock data is clearly separated from real API clients;
- no fake authentication presented as secure.

## Phase 2 — Backend authentication and persistence

**Goal:** Implement real server-side owner authentication.

Tasks:
- database migrations/repositories;
- owner provisioning procedure;
- password hashing;
- server-side session middleware and persistent store;
- login/logout/current-session endpoints;
- CSRF/origin/rate-limit controls;
- protected-route tests.

Exit criteria:
- AUTH-01/02/03 pass;
- session survives refresh;
- logout/expiry block private routes;
- no client-side credential/session authority.

## Phase 3 — Media engine adapter and library

**Goal:** Connect to a real Jellyfin test instance through the backend adapter.

Tasks:
- define adapter types and contract tests;
- verify target Jellyfin authentication and library APIs;
- normalize library/item metadata;
- implement library list, search, detail, artwork proxy;
- implement health/error states;
- keep service token server-only.

Exit criteria:
- real library renders;
- no frontend-to-Jellyfin direct calls;
- no raw filesystem paths or service credentials leak;
- adapter errors are handled.

## Phase 4 — Playback session and progressive Range

**Goal:** Deliver a real end-to-end video playback path.

Tasks:
- verify Jellyfin playback-info/stream contract;
- create app playback-session model;
- implement progressive gateway with Range/HEAD/cancellation;
- test Direct Play/remux decision mapping;
- implement player integration and teardown.

Exit criteria:
- real test video plays;
- seeking works;
- Range semantics pass;
- backend memory does not scale with video size;
- media endpoint authorization passes.

## Phase 5 — HLS gateway and adaptive playback

**Goal:** Implement secure HLS playback with truthful quality handling.

Tasks:
- verify media-engine HLS output and variants;
- implement playlist parser and safe URI rewriting;
- implement session-bound child-resource gateway;
- integrate HLS.js and native HLS path;
- implement quality menu from actual variants;
- implement bounded retry and error mapping.

Exit criteria:
- master/nested playlist and segments load;
- every child resource is protected;
- cross-session resource access fails;
- no open proxy behavior;
- ABR is only declared when verified multi-variant source exists;
- network-interruption tests pass.

## Phase 6 — Progress, resume, and playback polish

**Goal:** Complete core watch experience.

Tasks:
- progress endpoint and throttled updates;
- resume/restart flow;
- subtitle/audio selection if media engine exposes it reliably;
- mobile controls and fullscreen checks;
- keyboard controls and speed (P1 items only if time/quality allow).

Exit criteria:
- PROG-01/02 pass;
- no excessive write frequency;
- mobile playback flows are verified.

## Phase 7 — Hardening and release candidate

**Goal:** Verify correctness, security, and performance.

Tasks:
- full P0 regression suite;
- browser matrix;
- security checklist;
- network throttling/interruption suite;
- resource/memory checks;
- documentation and known-limitations review.

Exit criteria:
- all P0 criteria pass;
- no critical/high unresolved security issue;
- test report records browser/network/media fixtures;
- release notes list known limitations honestly.

## Phase change policy

A phase advances only after its exit criteria pass or the user explicitly accepts a documented exception. Do not begin a dependent phase while the previous phase has unresolved foundational failures.

---

# docs/13_DEFINITION_OF_DONE.md

# 13 — Definition of Done (DoD)

A feature/task is **Done** only when all applicable items below are satisfied.

## Requirement and design

- [ ] Task references an approved requirement/user-story ID.
- [ ] Scope is explicit and bounded.
- [ ] Acceptance criteria are testable.
- [ ] Existing architecture and dependencies were inspected first.
- [ ] Relevant API/database/UX/security docs were consulted.

## Implementation

- [ ] Real functionality is implemented; no unlabelled placeholder or mock is treated as production behavior.
- [ ] Types and validation are defined at boundaries.
- [ ] Error and loading states are handled.
- [ ] Authorization is enforced server-side where relevant.
- [ ] Secrets and private identifiers are not exposed.
- [ ] No unrelated working behavior was removed.
- [ ] New dependencies are justified and compatible.

## Verification

- [ ] Type checking passes.
- [ ] Lint/format checks pass where configured.
- [ ] Relevant unit tests pass.
- [ ] Relevant integration tests pass.
- [ ] E2E/manual criteria are verified where required.
- [ ] Regression checks pass.
- [ ] Actual commands and results are recorded.
- [ ] Tests were not claimed as passed without execution.

## Documentation and maintenance

- [ ] README/project docs reflect the implementation.
- [ ] API/database contracts are updated if changed.
- [ ] ADR is updated for significant design decisions.
- [ ] Known limitations are recorded.
- [ ] No debug logs, test secrets, or temporary code remain.

## Playback-specific DoD

- [ ] Correct playback mode is reported.
- [ ] Source change tears down old HLS/player/session resources.
- [ ] Range behavior is verified for progressive playback.
- [ ] Manifest and all child resources are protected for HLS.
- [ ] ABR claims are supported by actual multi-variant playback.
- [ ] Browser console/network errors are reviewed.
- [ ] Progress persistence does not interrupt playback.

## Security-specific DoD

- [ ] Unauthenticated and unauthorized access tests pass.
- [ ] Session handling and CSRF controls are verified.
- [ ] Media proxy cannot fetch arbitrary URLs.
- [ ] Sensitive values are redacted from logs and responses.

---

# docs/14_GLOSSARY.md

# 14 — Glossary

| Term | Meaning |
|---|---|
| ABR | Adaptive Bitrate Streaming; playback selects among multiple available renditions based on conditions/player logic. |
| Application media ID | Opaque ID owned by Local Video Hub; distinct from raw path or engine ID. |
| Direct Play | Media engine sends the original encoded media without transcoding when client compatibility permits. |
| HLS | HTTP Live Streaming; playlist-based segmented media delivery. |
| HLS master playlist | Playlist that references one or more media variants/renditions. |
| HLS media playlist | Playlist describing media segments for a rendition. |
| HLS.js | JavaScript HLS client using Media Source Extensions when supported. |
| Media engine | Service responsible for media metadata and playback preparation; Jellyfin is the initial engine. |
| Media gateway | Backend component that protects and proxies application media requests. |
| MSE | Media Source Extensions browser API used by libraries such as HLS.js. |
| Progressive playback | Browser plays a media resource progressively, potentially using HTTP Range requests for seeking. |
| Range request | HTTP request for a byte range of a resource, typically using the `Range` header. |
| Remux | Repackage existing encoded streams into another container/transport without re-encoding the streams. |
| Session cookie | Browser cookie containing an opaque session identifier used by backend session middleware. |
| Transcoding | Decode/re-encode media into another codec, resolution, bitrate, or streaming format. |
| TTFF | Time to first frame; elapsed time from playback start request to first rendered video frame. |
| Variant | A particular HLS rendition, usually with its own bandwidth/resolution characteristics. |

---

# docs/15_ASSUMPTIONS_AND_OPEN_DECISIONS.md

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

---

# docs/decisions/ADR-001-frontend-and-build-stack.md

# ADR-001 — Frontend and Build Stack

- **Status:** Accepted baseline, subject to scaffold inspection
- **Date:** 2026-12-26

## Context

The application will be built primarily in Google AI Studio Build. A React web-app scaffold is the documented default for web applications. The project needs a responsive browser UI and HLS playback integration.

## Decision

Use React + TypeScript and the build system already generated by AI Studio (Vite if present). Use Tailwind CSS only if it is already available or can be added without fighting the scaffold. Do not replace a working scaffold solely to match a preferred tool.

## Consequences

- Strong ecosystem for responsive interfaces and HLS.js.
- TypeScript contracts can be shared between browser and backend where the project structure permits.
- UI state and media lifecycle need explicit separation.
- Agent must inspect actual scaffold before adding dependencies.

## Revisit when

The generated scaffold cannot support the required same-origin backend, build/test tooling, or player behavior without substantial work.

---

# docs/decisions/ADR-002-backend-and-api.md

# ADR-002 — Backend Runtime and API Layer

- **Status:** Accepted baseline, subject to scaffold inspection
- **Date:** 2026-12-26

## Context

AI Studio Build provides a Node.js server-side runtime for web apps. The app needs authentication, a media adapter, session-protected streaming gateway, and SQLite persistence.

## Decision

Use Node.js + TypeScript and reuse the scaffold's server runtime. If the scaffold does not provide an appropriate HTTP framework, use Express. Do not create a second server. Validate request/response schemas at boundaries (Zod or an equivalent already available).

## Consequences

- One language and type system across frontend/backend.
- Easy integration with npm-based packages.
- Streaming proxy behavior and backpressure must be implemented and tested carefully.
- Keep media-engine-specific types isolated.

## Revisit when

The actual runtime imposes constraints that prevent streaming responses, persistent sessions, or supported dependencies.

---

# docs/decisions/ADR-003-database-and-authentication.md

# ADR-003 — SQLite and Owner Authentication

- **Status:** Accepted baseline, implementation details require compatibility check
- **Date:** 2026-12-26

## Context

MVP is single-owner and needs only small application data: owner credential hash, sessions, progress, and preferences. A relational embedded database is sufficient.

## Decision

Use SQLite with migrations and a repository layer. Use server-side sessions with a maintained session middleware/store. Use Argon2id for password hashing where compatible with the target Node runtime. If the package or runtime is incompatible, stop and propose a secure fallback such as Node `crypto.scrypt`; do not silently weaken hashing.

## Consequences

- Low operational complexity.
- Database concurrency and file persistence need validation in the eventual runtime.
- Session storage must not use the in-memory development store as a production implementation.
- Initial owner provisioning must be server-side and must not ship default credentials.

## Revisit when

Multiple users, concurrent writes, remote access, or a runtime constraint justifies another database/session design.

---

# docs/decisions/ADR-004-media-engine-jellyfin.md

# ADR-004 — Jellyfin as Initial Media Engine

- **Status:** Accepted baseline; API capability verification required
- **Date:** 2026-12-26

## Context

Implementing media scanning, codec negotiation, remuxing, transcoding, thumbnailing, and playback endpoints from scratch would expand scope and create maintenance burden. Jellyfin already provides a media-server engine based on FFmpeg.

## Decision

Use Jellyfin as the initial media engine. Build a Local Video Hub `MediaEngineAdapter` so no UI component or domain service depends directly on Jellyfin-specific payloads. The application owns its login/session model; Jellyfin remains an internal service credentialed only by the backend.

## Consequences

- Faster MVP path and less custom media-processing code.
- The adapter must verify actual Jellyfin API responses and version-specific behavior.
- The app must not assume all HLS outputs are multi-variant ABR.
- Media gateway must protect and proxy resources without exposing service credentials.

## Alternatives considered

- Fully custom FFmpeg orchestration: more control but substantially more implementation and maintenance.
- Full Jellyfin UI: less custom application work but does not meet the full-custom product direction.

## Revisit when

Jellyfin cannot provide required media behavior or integration constraints make the gateway unsafe/unmaintainable.

---

# docs/decisions/ADR-005-streaming-and-gateway.md

# ADR-005 — HLS, Progressive Range, and Authenticated Media Gateway

- **Status:** Accepted architectural direction; implementation requires integration proof
- **Date:** 2026-12-26

## Context

The app must support large local files, browser/mobile playback, and authenticated access. HLS can provide segmented playback and ABR where multiple variants exist. Progressive HTTP Range can support seeking without a full download. Native HTML video requests and native HLS need cookie-compatible URLs.

## Decision

Use HTML5 video, HLS.js where MSE is supported, and native HLS where appropriate. The backend provides application-owned same-origin stream URLs and proxies media-engine resources. HLS manifests are parsed and child resources are rewritten/mapped to session-bound application URLs. Progressive streams use a Range-aware proxy with backpressure.

## Non-negotiable safeguards

- Every resource request is authenticated.
- No arbitrary URL proxying.
- No Jellyfin service tokens in browser-visible URLs.
- No full-file buffering in backend memory.
- ABR is claimed only when actual multi-variant behavior is verified.

## Consequences

- Strong security boundary and consistent browser behavior.
- Gateway implementation is nontrivial and must have dedicated unit/integration tests.
- Proxy bandwidth/throughput and cancellation must be measured.
- Any inability to safely proxy HLS resources must be reported before a workaround is implemented.

## Revisit when

A proven alternative provides equivalent access control without exposing media-engine credentials and without making native HLS/mobile playback unreliable.
