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
