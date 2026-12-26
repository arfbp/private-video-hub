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
