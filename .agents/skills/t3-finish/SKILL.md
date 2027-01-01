---
name: t3-finish
description: Merge remaining Arashi PRs, confirm release needs, verify builds, retire the workspace and settle its T3 thread.
---

1. Run `t3-checkup` read-only. Confirm the complete PR set, implementation thread ID, original checkout and task paths. Resume from verified merges.
2. Preflight every remaining PR. Stop on missing work, drafts, conflicts, blocking feedback, unmet review or check requirements, or uncertain eligibility. Explain the blocker. Use `watch_pull_request` for pending checks or reviews.
3. Follow [Review and Deliver](../../../docs/implementation-workflow.md#5-review-and-deliver) for merge order, OpenSpec archival and issue closure. Recheck eligibility before each merge and pass the reviewed `expectedHeadSha` to `pull_request_merge`. Record merge SHAs and report partial progress on failure.

## Verify and release

After all merges, ask about release needs unless already answered. Verify push builds at each merge SHA. If no workflow applies, including path exclusions, run the documented build at that revision and disclose the substitution. Pending, missing expected or failed builds block completion.

Only release on explicit approval. Follow the repo process, dry-run before publishing and verify the published version and release checks. For Arashi confirm GitHub, npm and platform verification. Update the local CLI only on request.

## Choose the cleanup thread

After build verification and any requested releases, use `t3_worktree_status` to resolve this thread's workspace (`worktreePath` or `projectWorkspaceRoot`). Only a thread on the original checkout outside all removal targets may run cleanup. Changing directories with `cd` leaves T3 bound to the same workspace.

If already on that checkout, proceed to cleanup. From a task worktree, hand off before removal.

1. Find the originating thread with `t3_thread_list`. Use `t3_thread_read` and `t3_project_read` to verify it started this task and its effective workspace is the original checkout. A project root can itself be a task worktree.
2. Only for a verified destination, use `t3_thread_send` in `queue` mode to request cleanup and settlement only. Include the implementation thread ID and link, absolute checkout paths, repos and branches, PR URLs and head/merge SHAs, build results, release decision and outcomes.
3. Share the returned link and end this turn without waiting for cleanup. If the destination or delivery is uncertain, provide the handoff details for resumption from the original checkout and stop. Never send duplicates or fall back to local removal.

## Clean up and settle

Confirm with `t3_worktree_status` that this thread is on the original checkout outside every removal target. Verify the task and any handoff evidence with `t3_thread_read`. If the implementation thread is separate, wait for its turn and background work to finish with `t3_thread_wait` and `untilDelegatedWorkSettled: true`. Stop if identity, workspace or inactivity is uncertain.

Fast-forward clean affected main checkouts and report skipped branches.

For coordinated workspaces run `aw finish <task-path> --dry-run --json` from the original checkout. Inspect readiness even on exit 0. Verify targets and clean trees. Stop on blocked or unexplained risk. For unknown squash integration, confirm delivery only when the merged PR head matches the local tip and all commits are accounted for.

Recheck that no work has resumed before removal. Review prompts, never force or discard work.

- For coordinated workspaces, run `aw finish <task-path>` interactively.
- For each standalone worktree, after waiting for background work and immediately before `git worktree remove`, verify the tree is clean and read its current `HEAD`. Require an exact match with the merged PR's head SHA or prove the verified merged base contains that commit with `git merge-base --is-ancestor <head> <merged-base>`. If delivery is missing or uncertain, preserve the worktree, report the blocker and leave the implementation thread unsettled.

Verify removal across all affected repos. On partial failure report survivors and leave the implementation thread unsettled. On success report results, clear its PR watches and call `t3_thread_organize` last with `action: "settle"` and the explicit implementation `threadId`. Keep the separate cleanup thread open.
