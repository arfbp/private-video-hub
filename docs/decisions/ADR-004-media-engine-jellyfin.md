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
