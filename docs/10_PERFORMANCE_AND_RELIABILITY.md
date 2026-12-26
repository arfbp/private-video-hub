# 10 — Performance and Reliability Requirements

## 1. Performance philosophy

Measure real user-visible behavior. Do not equate file size alone with playback difficulty: bitrate, codec, resolution, frame rate, container, client decoding support, transcoding mode, storage throughput, and network conditions all matter.

## 2. Core performance indicators

Collect/test:

- app shell load time;
- library API latency and render time;
- time to first frame (TTFF);
- rebuffer count and rebuffer ratio;
- segment request latency and error rate;
- seek completion time;
- playback recovery after a network interruption;
- backend memory under large progressive streams;
- CPU and transcode behavior (reported by the engine, if available).

## 3. Test profiles

Use repeatable test fixtures and record browser/device details.

| Profile | Suggested network | Purpose |
|---|---|---|
| LAN baseline | Stable local network, low RTT | Establish normal TTFF and seek baseline. |
| Moderate bandwidth | 5 Mbps down, 100 ms RTT | Verify startup and quality selection. |
| Constrained | 1–2 Mbps down, 150–250 ms RTT | Verify low-bitrate behavior and recovery. |
| Variable | Bandwidth changes during playback | Verify ABR, buffering, and retry. |
| Interrupted | Brief disconnect then restore | Verify recovery without app crash. |

These profiles are test targets, not guarantees that every video will start within a fixed time.

## 4. Suggested acceptance targets

Targets must be measured and adjusted after a baseline exists:

- API library page for a normal bounded result: p95 under 500 ms in the local test environment, excluding media-engine outage.
- App shell should become interactive without waiting for media artwork or full library metadata.
- Backend memory should remain approximately constant during a large progressive transfer; memory must not grow proportionally to the entire file size.
- Progress writes should be throttled to approximately one write every 10–15 seconds during playback plus pause/end events.
- HLS retry policy must be bounded and recover from a transient interruption without a full page reload where the player supports recovery.
- No unbounded retries, polling loops, or background transcoding initiated merely by opening the library.

TTFF and rebuffer targets should be set after selecting known media fixtures and a reproducible device/network. Do not hardcode a misleading universal threshold.

## 5. Frontend optimization

- Lazy-load artwork and noncritical screens.
- Paginate/bound library results.
- Avoid fetching full media metadata for every card.
- Avoid unnecessary player re-renders during time updates.
- Use refs or appropriately isolated state for high-frequency playback events.
- Destroy HLS.js and media event listeners on unmount/source change.
- Avoid large UI dependencies without measurable value.
- Use responsive image sizes and caching where safe.

## 6. Backend optimization

- Stream media bytes with backpressure.
- Do not read complete video files into memory.
- Use bounded concurrent upstream requests.
- Apply request timeouts appropriately, but do not use a short generic timeout that kills long-lived media streams.
- Separate ordinary API timeout policy from streaming timeout/idle policy.
- Cache small, non-sensitive library metadata only where it improves measured latency.
- Never cache session-protected media across users/sessions in a shared cache.
- Keep database transactions short and never hold them during upstream network I/O.

## 7. Media optimization

- Prefer Direct Play.
- Remux if possible before full video transcode.
- Avoid transcoding at library scan time.
- Do not pre-generate every resolution for every file in the MVP.
- Use engine-provided HLS/ABR where verified.
- If future pre-transcoding is considered, evaluate storage multiplication, processing queue, failure recovery, and cleanup policy in a new ADR.

## 8. Resilience

- Retry transient network errors with exponential backoff and a maximum attempt count.
- Do not retry authentication failures, unsupported formats, or invalid requests automatically.
- Add request cancellation and cleanup.
- Ensure player teardown closes app playback sessions best-effort.
- Expire abandoned playback sessions server-side.
- Handle media-engine unavailable/slow states without crashing the app shell.
- Preserve last known progress even when progress API is temporarily unavailable.

## 9. Observability

Use structured logs and stable error codes. For playback diagnostics, record safe metadata such as app playback ID, mode, duration, and error category; do not log credentials, raw tokens, or sensitive upstream URLs. Include request IDs so frontend error reports can be correlated with server logs.
