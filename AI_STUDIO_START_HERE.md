# AI Studio — Start Here

This is the entry point for the coding agent. Read this document and `PROJECT_GUIDE.md` before changing files.

## 1. Project objective

Build **Local Video Hub**, a private, single-owner web application for browsing and playing video files stored on the user's own homelab. The application must provide a responsive desktop/mobile experience, secure login, a media library, reliable playback for large files, HLS playback when supported by the media engine, adaptive quality only when actual multi-variant streams are available, and playback resume.

The user owns all deployment and homelab operations. Do not spend implementation effort on Docker, reverse-proxy configuration, host installation, network configuration, or production deployment scripts unless explicitly requested. Build the application and its clean integration boundaries.

## 2. Read order

1. `PROJECT_GUIDE.md`
2. `docs/01_PRD.md`
3. `docs/02_SCOPE_AND_FEATURES.md`
4. `docs/03_USER_STORIES_AND_ACCEPTANCE_CRITERIA.md`
5. `docs/04_SYSTEM_ARCHITECTURE.md`
6. `docs/05_MEDIA_PLAYBACK_SPEC.md`
7. `docs/06_API_SPECIFICATION.md`
8. `docs/07_DATABASE_SPECIFICATION.md`
9. `docs/08_UI_UX_SPECIFICATION.md`
10. `docs/09_SECURITY_REQUIREMENTS.md`
11. `docs/10_PERFORMANCE_AND_RELIABILITY.md`
12. `docs/11_TEST_STRATEGY.md`
13. `docs/12_DEVELOPMENT_ROADMAP.md`
14. `docs/13_DEFINITION_OF_DONE.md`
15. `docs/15_ASSUMPTIONS_AND_OPEN_DECISIONS.md`

Read ADRs in `docs/decisions/` whenever the related component is being changed.

## 3. First action — planning only

Do **not** start coding immediately. First inspect all available project files and documentation. Then produce:

- a concise understanding of the product;
- the current AI Studio scaffold and its actual framework/runtime;
- a requirements traceability table mapping P0 requirements to planned modules and tests;
- a proposed source tree that fits the existing scaffold;
- dependency and runtime compatibility risks, especially SQLite native bindings, password hashing, HLS playback, and Jellyfin integration;
- conflicts, missing requirements, or assumptions that need user approval;
- a Phase 0 implementation plan with small tasks.

Do not invent API behavior from Jellyfin. Verify the installed/target Jellyfin API contract against official documentation or isolate uncertain behavior behind an adapter and mark it as an integration test.

Wait for the user to approve the Phase 0 plan before implementing. Do not ask questions that the documentation already answers.

## 4. Architecture constraints

- Preserve the current AI Studio project scaffold where practical. Do not create a second HTTP server if the scaffold already has one.
- Frontend must communicate only with the Local Video Hub backend API.
- Frontend must never call Jellyfin directly using a service credential.
- Implement a `MediaEngineAdapter` boundary. Jellyfin is the first adapter, not a dependency that leaks through all UI components.
- Use application-owned media IDs in the frontend. Do not expose filesystem paths or raw internal Jellyfin credentials.
- Protect both HLS manifests and every HLS child resource/segment, not just the HTML page or initial manifest.
- For progressive streams, implement HTTP Range semantics and stream data without buffering the entire file in memory.
- Do not claim adaptive bitrate unless the actual upstream HLS master playlist contains multiple variants and playback has been verified.
- Keep original media untouched. Media conversion/cache output belongs to the media engine or a separate cache layer.
- Treat all frontend-provided IDs, paths, metadata, and capability claims as untrusted input.

## 5. Coding behavior

Follow `PROJECT_GUIDE.md`. Implement only one approved phase/task at a time. Before each task, inspect the existing code and affected modules. After each task, run the relevant tests, typecheck, lint, and build. Report exact commands and outcomes. Never claim tests passed unless they ran successfully.

## 6. Completion report format

For every task, report:

1. **Implemented** — behavior delivered.
2. **Files changed** — file paths and purpose.
3. **Verification** — commands executed and actual results.
4. **Security notes** — relevant access-control and secret-handling implications.
5. **Known limitations** — what remains unimplemented or unverified.
6. **Documentation updates** — specs/ADRs updated.

A UI mock or stub is not a completed backend feature. A mocked media adapter is acceptable for isolated frontend development, but it must be clearly labelled and must not be confused with a real Jellyfin integration.

## 7. First prompt to paste into Build mode

> Read `AI_STUDIO_START_HERE.md`, `PROJECT_GUIDE.md`, and every referenced document in `docs/`. Do not write or modify application code yet. Inspect the existing project scaffold and report the current frontend, backend, build system, runtime, and test setup. Produce a requirements traceability table for all P0 requirements, identify technical compatibility risks, and propose a Phase 0 plan that preserves the existing scaffold. Explicitly identify which Jellyfin/HLS behaviors require validation. Do not invent or silently decide missing requirements. Stop after presenting the plan and wait for approval.
