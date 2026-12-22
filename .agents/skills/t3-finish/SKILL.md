---
name: t3-finish
description: Merge remaining Arashi PRs, confirm release needs, verify builds, retire the workspace and settle its T3 thread.
---

1. Run `t3-checkup` read-only. Confirm the complete PR set, task thread and checkout paths. Resume from verified merges.
2. Preflight every remaining PR. Stop on missing work, drafts, conflicts, blocking feedback, unmet review or check requirements, or uncertain eligibility. Explain the blocker. Use `watch_pull_request` for pending checks or reviews.
3. Follow [Review and Deliver](../../../docs/implementation-workflow.md#5-review-and-deliver) for merge order, OpenSpec archival and issue closure. Recheck eligibility before each merge and pass the reviewed `expectedHeadSha` to `pull_request_merge`. Record merge SHAs and report partial progress on failure.

## Verify and release

After all merges, ask about release needs unless already answered. Verify push builds at each merge SHA. If no workflow applies, including path exclusions, run the documented build at that revision and disclose the substitution. Pending, missing expected or failed builds block completion.

Only release on explicit approval. Follow the repo process, dry-run before publishing and verify the published version and release checks. For Arashi confirm GitHub, npm and platform verification. Update the local CLI only on request.

## Clean up and settle

Once release decisions and requested releases are complete, fast-forward clean affected main checkouts. Report skipped branches.

From the original checkout run `aw finish <task-path> --dry-run --json`. Inspect readiness even on exit 0. Verify targets and clean trees. Stop on blocked or unexplained risk. For unknown squash integration, confirm delivery only when the merged PR head matches the local tip and all commits are accounted for.

Run `aw finish <task-path>` interactively. Review prompts, never force or discard work. For standalone worktrees use safe Git removal. Verify removal and report any survivors. Leave the thread active on partial failure. Otherwise report results, clear watches and call `t3_thread_organize` with action `settle` last.
