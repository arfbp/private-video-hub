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
