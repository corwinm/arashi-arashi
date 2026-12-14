## 1. Contract and tests

- [x] 1.1 Validate the compatibility delta and record failing negotiation tests.
- [x] 1.2 Cover v2 reads, exact-root launch, cleanup and uncertain recovery with fixtures.

## 2. Implementation

- [x] 2.1 Share negotiation, capability checks and bounded reads across doctor and handoff.
- [x] 2.2 Implement project creation, launch and durable evidence checks.

## 3. Delivery

- [x] 3.1 Update compatibility and recovery in docs and skills.
- [x] 3.2 Validate CLI, companion repositories and read-only preview. Record test limits.
- [x] 3.3 After [CLI implementation and tests](https://github.com/corwinm/arashi/pull/230), [docs](https://github.com/corwinm/arashi-docs/pull/141) and [skills](https://github.com/corwinm/arashi-skills/pull/89) merge in order, archive and validate the approved delta before closing [#402](https://github.com/corwinm/arashi-arashi/issues/402).

## Validation notes

- Negotiation and uncertain-outcome regression tests failed before implementation. The fixtures exercise the v2 ticket, RPC frames, exact project selection, permission, lost replies and restart reconciliation.
- On macOS, the rebuilt CLI passed doctor preview and create dry-run against matching installed 0.1.15 components. Checks on the installed server stopped before authentication.
- A disposable 0.1.15 server verified session issuance and revocation, scopes, shell and project reads, project creation and ticketed `server.getConfig`. With Codex available, authenticated doctor passed. Live `switch` and `create` tasks completed with `approval-required`. Both projections matched the saved user message and exact project root with no extra worktree. Reusing the accepted switch intent kept the same thread and one run. Fixtures covered lost replies. The updated live smoke script also passed on disposable T3 0.1.16 with Codex, including duplicate protection, exact-root verification and project cleanup.
- After the Rex merge, doctor preview and create dry-run passed. Create and switch tests cover suppression of configured Rex launch and rejection of explicit `--rex` with `--t3`.
- CLI build, type checking, formatting and CLI contracts, documentation validation, skill checks and meta-repo tests passed. The full CLI run overlapped adapter edits. The 37-file post-review run passed 2,281 tests with one skip and one legacy guidance failure during edits. The three review suites passed 198 tests with one skip on the final CLI commit, including the corrected guidance. Standalone completion and Markdown warning tests also failed at the original CLI revision.
- After merging the Rex changes, command contracts agree across repositories. Hook, inline hook, materialization and naming checks still report identical diagnostics on main and the updated branches with companion inputs supplied in a temporary copy.
