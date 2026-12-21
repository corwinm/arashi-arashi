---
name: t3-finish
description: Merge remaining Arashi PRs, confirm release needs, verify builds, retire the workspace and settle its T3 thread.
---

1. Run `t3-checkup` read-only. Confirm the complete PR set, task thread and checkout paths. Resume from verified merges.
2. Preflight every remaining PR. Stop on missing work, drafts, conflicts, blocking feedback, unmet review or check requirements, or uncertain eligibility. Explain the blocker. Use `watch_pull_request` for pending checks or reviews.
3. Follow [Review and Deliver](../../../docs/implementation-workflow.md#5-review-and-deliver) for merge order, OpenSpec archival and issue closure. Recheck eligibility before each merge and pass the reviewed `expectedHeadSha` to `pull_request_merge`. Record merge SHAs and report partial progress on failure.
4. After all merges, ask whether a release is needed unless already answered. Verify each destination branch’s push build at its merge SHA. If no workflow exists, run the documented build at that revision and disclose the substitution. Release only on explicit request after successful builds.
5. Keep workspaces active until builds and release decisions or requested releases are complete. From the original checkout run `aw finish <task-path> --dry-run --json`. Verify scope, clean trees and delivery of all commits, including squash merges. Stop on uncertainty. Run `aw finish <task-path>` without force. For standalone Git worktrees use Git’s safe removal instead.
6. Verify removal, report outcomes, clear watches and call `t3_thread_organize` with action `settle` on the task thread last.
