# AI Studio Upload Guide

## Recommended workflow

1. Open Google AI Studio and enter **Build** mode.
2. Start a new web app project.
3. Try attaching `local-video-hub-ai-studio-pack-v1.0.zip` using the Add files control. If the agent can inspect archive contents, ask it to extract the Markdown files into the project documentation area without changing application code.
4. If ZIP extraction is not supported or reliable, use `AI_STUDIO_CONTEXT_PACK.md` as the single-file specification attachment, then add `PROJECT_GUIDE.md` and the `prompts/` files as separate Markdown files when possible.
5. Paste the first prompt from `AI_STUDIO_START_HERE.md` or `prompts/00_DISCOVERY_AND_PLAN.md`.
6. Do not approve implementation until the agent has inspected the actual scaffold and produced its traceability/risk report.
7. After Phase 0 is approved and completed, use one phase prompt at a time.

## Important

Google's official Build documentation currently documents importing a project from GitHub and exporting an app as ZIP. It does not document a guaranteed one-click import of an arbitrary documentation ZIP. If ZIP attachment does not unpack, use the single-file context pack or store the package in a GitHub repository and choose **Import from GitHub** in Build mode.

Official documentation: https://ai.google.dev/gemini-api/docs/aistudio-build-mode

## Paste this after attaching the documentation

> These files are the approved product and engineering specification for Local Video Hub. Read `AI_STUDIO_START_HERE.md` and `PROJECT_GUIDE.md` first, then review the required documents. Treat them as the source of truth. Do not start coding yet. Inspect the existing AI Studio scaffold, map P0 requirements to modules and tests, identify runtime/dependency and Jellyfin/HLS integration risks, and return a Phase 0 plan. Do not invent undocumented Jellyfin API behavior. Do not work on deployment or homelab configuration. Stop and wait for approval.

