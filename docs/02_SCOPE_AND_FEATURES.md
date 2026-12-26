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
