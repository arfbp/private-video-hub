# Local Video Hub — AI Studio Build Pack

**Document pack:** v1.0-draft  
**Created:** 2026-12-26  
**Purpose:** Product and engineering specifications for building a personal, local-network video streaming web application with Google AI Studio Build.

## What this package contains

This archive contains Markdown documentation and task prompts only. It is **not** the application source code and it does not contain deployment manifests. It defines the product, architecture, API contracts, security rules, playback behavior, testing strategy, roadmap, and working instructions for the coding agent.

## Start here

1. Read `AI_STUDIO_START_HERE.md`.
2. Put `PROJECT_GUIDE.md` and the `docs/` directory into the project workspace (or attach the archive and ask the agent to inspect/extract it, if that workflow is available in your AI Studio workspace).
3. Paste the first prompt from `AI_STUDIO_START_HERE.md` into Build mode.
4. Do not ask the agent to implement all phases in one request. Use the prompts in `prompts/` sequentially.
5. Treat `docs/` as the source of truth. Changes to product scope or architecture must be recorded in the relevant document and ADR.

## Important AI Studio import note

Google's current Build documentation describes importing an existing project from GitHub and exporting an app as ZIP. It does not document a guaranteed one-click workflow for importing an arbitrary documentation ZIP as a project. You can try attaching this ZIP through the Add files control and asking the agent to inspect it. If AI Studio does not unpack or index the archive reliably, extract it first and add the Markdown files, or place the docs in a GitHub repository and use **Import from GitHub**.

Official guide: <https://ai.google.dev/gemini-api/docs/aistudio-build-mode>

## Product direction at a glance

- Single-owner, private video library; no public registration or multi-user support in MVP.
- Responsive web application for desktop and mobile browsers.
- React + TypeScript frontend; use the AI Studio-generated app scaffold and avoid replacing its runtime without a strong reason.
- Node.js + TypeScript backend, with Express as the preferred HTTP framework if the scaffold does not already provide an equivalent server.
- SQLite for application-owned state.
- Jellyfin as the initial media-engine integration; isolate it behind a `MediaEngineAdapter` so it can be replaced later.
- FFmpeg/FFprobe are media-engine responsibilities, not ad hoc processes started by the frontend.
- HTML5 video with HLS.js where Media Source Extensions are supported; use native HLS where supported and appropriate.
- Direct Play when compatible, remux when only container adaptation is required, and transcode only when necessary.
- Backend-owned authentication and session management. No media-engine credentials or API tokens in browser code.
- Keep original media immutable. Processing/cache outputs are separate from originals.

## Scope boundary

This package covers the **application build** and its integration contracts. It does not ask AI Studio to deploy, configure the user's homelab, configure Docker/Caddy, provision storage, or tune server hardware. Those activities are owned by the user and are intentionally outside the build tasks.
