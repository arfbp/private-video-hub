# 09 — Security Requirements

Security is a release blocker, not a later polish item. The MVP has one owner, but private media and server credentials still require strong access control.

## 1. Threat model

Protect against:

- unauthenticated users requesting private APIs or media;
- a logged-in browser guessing another playback resource ID;
- exposed Jellyfin API credentials or tokens;
- playlist rewriting becoming an open proxy;
- path traversal or arbitrary upstream URL resolution;
- session theft/replay and fixation;
- CSRF against cookie-authenticated state-changing routes;
- brute-force login attempts;
- accidental exposure through logs, errors, source maps, or browser bundles;
- malformed media-engine responses and untrusted metadata.

This is not a substitute for network-layer protection by the deployment owner. Application security must still hold even if an API endpoint is reached directly.

## 2. Credential storage

- Store password hashes only.
- Prefer Argon2id with parameters reviewed against current OWASP guidance and practical server resources.
- If Argon2id cannot run in the target Node runtime, document the constraint and use a reviewed Node `crypto.scrypt` configuration as an approved fallback. Do not silently downgrade to plain SHA-256, MD5, or reversible encryption.
- Use a one-time server-side owner-provisioning command/process. Do not ship a default password.
- Do not add public registration in MVP.
- Never place the owner password or Jellyfin service credential in frontend code, Vite `VITE_*` variables, HTML, query strings, or source-controlled files.

## 3. Session management

- Use maintained server-side session middleware and a persistent session store for the intended runtime.
- Set a high-entropy session identifier.
- Rotate the session ID after successful login and other privilege changes.
- Invalidate the server session on logout.
- Enforce idle and absolute expiration server-side.
- Cookie: HttpOnly; Secure in HTTPS environments; deliberate SameSite policy; Path `/`; omit Domain when using a host-only cookie.
- Consider a `__Host-` cookie name when HTTPS/host requirements are satisfied.
- Never store the authoritative session token in localStorage or sessionStorage.
- Do not use in-memory session storage as a production implementation.

## 4. CSRF and browser origin controls

- Cookie-authenticated state-changing requests require CSRF protection (token or a validated equivalent pattern).
- Validate Origin/Host for state-changing browser requests where practical.
- SameSite is defense-in-depth, not the only CSRF defense.
- Keep API same-origin by default; avoid permissive CORS.
- If CORS is ever required, allowlist exact origins and credentials deliberately; never combine wildcard origins with credentials.

## 5. Authorization

- Backend middleware protects every private API route.
- Route-level resource authorization is required for each media item and playback session.
- HLS master playlist, nested playlists, segments, subtitles, and keys each require authorization.
- Progressive stream GET/HEAD requests require authorization on every request.
- An app playback-session ID does not replace a valid authenticated user session.
- Verify the requested media item belongs to the configured library/owner scope.

## 6. Media gateway hardening

- No endpoint may accept an arbitrary URL to fetch.
- Only configured media-engine origins may be contacted.
- Child-resource references must map to resources discovered from a valid engine response and bound to a playback session.
- Reject unexpected schemes, hosts, ports, and traversal segments.
- Do not include private service tokens in browser-visible playlist URLs.
- Use opaque, unguessable resource handles and short lifetimes.
- Avoid logging full upstream URLs if they contain sensitive query parameters.
- Set safe content types and prevent content sniffing where applicable.
- Do not cache private streams in shared caches.

## 7. Input and output safety

- Validate route params, query strings, JSON bodies, and headers.
- Bound string lengths and page sizes.
- Allowlist sorting fields and preference keys.
- Use parameterized database queries.
- Treat media metadata/title/subtitle names as untrusted display data; render as text, not raw HTML.
- Prevent header injection in forwarded/re-written resource values.
- Apply request body size limits.

## 8. Login protections

- Rate-limit by account and source signals appropriate to the deployment.
- Use generic authentication failure messages.
- Apply a sensible delay/backoff without enabling trivial denial of service.
- Do not lock the only owner out indefinitely; provide a documented server-side recovery path owned by the operator.
- Avoid verbose auth logs.

## 9. Secrets and configuration

- Validate required secrets at backend startup.
- Never print secrets during startup or exception handling.
- Separate public build-time configuration from server-only environment variables.
- Never use `VITE_` or other client-exposed prefixes for secrets.
- Rotate service credentials if they may have been exposed.

## 10. Logging and privacy

- Use structured logs with request IDs.
- Redact password, cookie, Authorization header, API token, and sensitive URL query parameters.
- Do not log media contents or full local file paths.
- Avoid collecting IP/device fingerprint data unless explicitly necessary.
- Return generic external errors; retain safe diagnostic detail only in server logs.

## 11. Security verification checklist

- [ ] Login rejects invalid credentials generically.
- [ ] Session ID rotates after login.
- [ ] Logout invalidates the server-side session.
- [ ] Expired session is rejected.
- [ ] CSRF/origin checks protect mutations.
- [ ] Unauthenticated library API is rejected.
- [ ] Unauthenticated HLS manifest is rejected.
- [ ] Unauthenticated HLS segment is rejected.
- [ ] Unauthenticated progressive Range request is rejected.
- [ ] Session A cannot reuse a playback resource from session B.
- [ ] Arbitrary URL/open-proxy attempts are rejected.
- [ ] Path traversal attempts are rejected.
- [ ] Frontend build contains no Jellyfin credential or password hash.
- [ ] Logs contain no session cookies or service tokens.

## 12. References

- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
