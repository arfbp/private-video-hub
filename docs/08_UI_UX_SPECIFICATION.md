# 08 — UI/UX Specification

## 1. Product experience

The interface should feel like a focused personal media library, not a public social platform. Prefer a calm, dark-first visual system with readable typography, clear artwork, restrained motion, and low-friction playback. A light theme is optional P2.

## 2. Information architecture

MVP routes:

- `/login` — login form.
- `/` — library home / continue watching (continue row may be P1).
- `/library/:mediaId` — media detail.
- `/watch/:mediaId` — playback page.

Optional P1:

- `/settings` — playback preferences and app diagnostics.

Navigation must not imply authorization. Private route redirects are UX behavior; backend protection is mandatory.

## 3. Login screen

- Minimal username/password form.
- Show/hide password control.
- Submit loading state and disabled duplicate submission.
- Generic authentication error.
- No public registration, forgotten-password link, or provider login in MVP.
- Accessible labels, keyboard submission, and visible focus.

## 4. Library home

- Responsive grid or list of media cards.
- Each card: artwork, title, optional year, optional duration.
- Search field and small allowlisted sort control.
- Loading skeleton, empty-library state, service-unavailable state, and retry.
- Lazy-load images and use bounded/paginated data.
- Avoid automatically fetching every item's full metadata.

## 5. Media detail

- Poster/artwork area.
- Title and available metadata.
- Play button.
- Resume action if a valid saved position exists.
- Restart action when resume prompt is relevant.
- Do not invent missing metadata or display raw engine identifiers.

## 6. Player page

- Video area maintains correct aspect ratio and supports fullscreen.
- Controls include play/pause, timeline, elapsed/duration, volume/mute, fullscreen.
- Show a loading/buffering indicator without blocking the whole page unnecessarily.
- Quality menu reflects actual available renditions only.
- Show playback mode/diagnostics only in a restrained optional panel (P1).
- If an error occurs, show a concise message and a retry action only where retry is reasonable.
- On mobile, controls must be touch-friendly and account for safe areas/orientation changes.

## 7. Responsive behavior

Test at minimum:

- narrow phone: 360 CSS px wide;
- larger phone: 390–430 CSS px wide;
- tablet portrait and landscape;
- desktop: 1280 CSS px and wider.

Do not rely on hover for essential controls. Use touch interaction on mobile and keyboard navigation on desktop.

## 8. Design system

Define reusable tokens for:

- background/surface/elevated surface;
- primary/secondary text and muted text;
- accent and focus ring;
- border and divider;
- spacing scale;
- radii;
- typography scale;
- responsive breakpoints;
- z-index layers for player controls, overlays, and dialogs.

Avoid one-off styling values scattered throughout the app. Keep contrast and focus states accessible.

## 9. Accessibility

- Semantic landmarks and headings.
- Form labels and input error association.
- Keyboard access to navigation and player controls.
- Visible focus indicators.
- Appropriate ARIA only where native semantics are insufficient.
- Do not use color alone to communicate errors or active quality.
- Respect reduced-motion preference.

## 10. UI state model

Every data-driven page should explicitly handle:

- loading;
- success with data;
- success but empty;
- recoverable error;
- authentication expired;
- unavailable media service.

Avoid ambiguous endless spinners. Use stable error boundaries so player failures do not crash the library shell.

## 11. Mobile playback notes

- Test iOS Safari native HLS behavior separately from Android Chrome/HLS.js.
- Do not assume autoplay with sound is allowed.
- Ensure the video element can enter native fullscreen where supported.
- Handle page visibility and orientation transitions without creating duplicate playback sessions.
- Avoid placing custom controls in areas obscured by browser/system UI.
