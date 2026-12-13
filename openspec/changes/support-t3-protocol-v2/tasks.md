## 1. Contract and tests

- [x] 1.1 Validate the compatibility delta and record failing negotiation tests.
- [x] 1.2 Cover v2 reads, exact-root launch, cleanup and uncertain recovery with fixtures.

## 2. Implementation

- [x] 2.1 Share negotiation, capability checks and bounded reads across doctor and handoff.
- [x] 2.2 Implement project creation, launch and durable evidence checks.

## 3. Delivery

- [x] 3.1 Update compatibility and recovery in docs and skills.
- [x] 3.2 Validate CLI, companion repositories and read-only preview. Record test limits.

## Validation notes

- Negotiation and uncertain-outcome regression tests failed before implementation. The fixtures exercise the v2 ticket, RPC frames, exact project selection, permission, lost replies and restart reconciliation.
- On macOS, the rebuilt CLI passed doctor preview and create dry-run against matching installed 0.1.15 components. Live checks stopped before authentication.
- A disposable 0.1.15 server verified session issuance and revocation, scopes, shell and project reads, project creation and ticketed `server.getConfig`. Authenticated doctor stopped at provider selection in that empty profile. No provider task was started. Launch and message reconciliation were tested with fixtures only. Newer compatible releases were simulated.
- CLI build, type checking, formatting and CLI contracts, documentation validation, skill checks and meta-repo tests passed. The full CLI run overlapped adapter edits. The final run across all 37 T3 and changed test files passed 2,264 tests with one skipped. Standalone completion and Markdown warning tests also failed at the original CLI revision.
- Workspace contract checks have existing command, inline hook, materialization and naming discrepancies. Baseline and changed trees produced identical diagnostics with the companion inputs supplied in a temporary copy.
