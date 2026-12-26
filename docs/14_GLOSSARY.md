# 14 — Glossary

| Term | Meaning |
|---|---|
| ABR | Adaptive Bitrate Streaming; playback selects among multiple available renditions based on conditions/player logic. |
| Application media ID | Opaque ID owned by Local Video Hub; distinct from raw path or engine ID. |
| Direct Play | Media engine sends the original encoded media without transcoding when client compatibility permits. |
| HLS | HTTP Live Streaming; playlist-based segmented media delivery. |
| HLS master playlist | Playlist that references one or more media variants/renditions. |
| HLS media playlist | Playlist describing media segments for a rendition. |
| HLS.js | JavaScript HLS client using Media Source Extensions when supported. |
| Media engine | Service responsible for media metadata and playback preparation; Jellyfin is the initial engine. |
| Media gateway | Backend component that protects and proxies application media requests. |
| MSE | Media Source Extensions browser API used by libraries such as HLS.js. |
| Progressive playback | Browser plays a media resource progressively, potentially using HTTP Range requests for seeking. |
| Range request | HTTP request for a byte range of a resource, typically using the `Range` header. |
| Remux | Repackage existing encoded streams into another container/transport without re-encoding the streams. |
| Session cookie | Browser cookie containing an opaque session identifier used by backend session middleware. |
| Transcoding | Decode/re-encode media into another codec, resolution, bitrate, or streaming format. |
| TTFF | Time to first frame; elapsed time from playback start request to first rendered video frame. |
| Variant | A particular HLS rendition, usually with its own bandwidth/resolution characteristics. |
