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
