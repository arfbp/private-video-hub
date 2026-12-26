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
