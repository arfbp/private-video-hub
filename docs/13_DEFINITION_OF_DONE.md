# 13 — Definition of Done (DoD)

A feature/task is **Done** only when all applicable items below are satisfied.

## Requirement and design

- [ ] Task references an approved requirement/user-story ID.
- [ ] Scope is explicit and bounded.
- [ ] Acceptance criteria are testable.
- [ ] Existing architecture and dependencies were inspected first.
- [ ] Relevant API/database/UX/security docs were consulted.

## Implementation

- [ ] Real functionality is implemented; no unlabelled placeholder or mock is treated as production behavior.
- [ ] Types and validation are defined at boundaries.
- [ ] Error and loading states are handled.
- [ ] Authorization is enforced server-side where relevant.
- [ ] Secrets and private identifiers are not exposed.
- [ ] No unrelated working behavior was removed.
- [ ] New dependencies are justified and compatible.

## Verification

- [ ] Type checking passes.
- [ ] Lint/format checks pass where configured.
- [ ] Relevant unit tests pass.
- [ ] Relevant integration tests pass.
- [ ] E2E/manual criteria are verified where required.
- [ ] Regression checks pass.
- [ ] Actual commands and results are recorded.
- [ ] Tests were not claimed as passed without execution.

## Documentation and maintenance

- [ ] README/project docs reflect the implementation.
- [ ] API/database contracts are updated if changed.
- [ ] ADR is updated for significant design decisions.
- [ ] Known limitations are recorded.
- [ ] No debug logs, test secrets, or temporary code remain.

## Playback-specific DoD

- [ ] Correct playback mode is reported.
- [ ] Source change tears down old HLS/player/session resources.
- [ ] Range behavior is verified for progressive playback.
- [ ] Manifest and all child resources are protected for HLS.
- [ ] ABR claims are supported by actual multi-variant playback.
- [ ] Browser console/network errors are reviewed.
- [ ] Progress persistence does not interrupt playback.

## Security-specific DoD

- [ ] Unauthenticated and unauthorized access tests pass.
- [ ] Session handling and CSRF controls are verified.
- [ ] Media proxy cannot fetch arbitrary URLs.
- [ ] Sensitive values are redacted from logs and responses.
