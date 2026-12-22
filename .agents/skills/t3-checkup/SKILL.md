---
name: t3-checkup
description: Check Arashi progress in T3 Code, update behind branches, fix CI failures and valid CodeRabbit findings and report unresolved feedback.
---

## Inspect

Identify task repos from the thread, issue, workspace and companion PRs. Include unpublished work. Fetch refs and compare local and remote heads with main and the actual PR base. Check acceptance criteria, approvals, mergeability, CI and all review threads and comments.

## Maintain

Act by default, including on drafts. Skip maintenance for report-only requests and finish preflight. Continue independent repos when one is blocked.

- Fast-forward clean local branches to verified upstreams when possible. Preserve dirty, divergent and unpublished work.
- Diagnose failed jobs from logs. Retry transient, side-effect-free failures once per job and SHA. Check CodeRabbit summaries, inline and outside-diff findings against current code. Escalate ambiguous or behavior-changing requests.
- For task-owned open PRs, work in a temporary detached worktree at the verified remote head. Skip queued PRs and changes that would dismiss approvals. Merge the actual base when behind and permitted. Stop on conflicts.
- Fix reproducible CI regressions and valid in-scope feedback, adding regression tests as appropriate. Review the diff and run repo checks. Recheck both refs before pushing validated commits to the explicit PR branch without force.
- On failure preserve local work and any unique fixes. Remove only disposable worktrees. Fast-forward clean matching checkouts after success. For unpublished branches validate base updates locally and keep them local.
- Verify CI and CodeRabbit on the new SHA. Use `watch_pull_request` for pending results. Report stalled or rate-limited reviews. Stop if the same failure recurs.

## Report

Refresh status. Lead with blockers, then list each repo’s progress, PR, drift, checks, approvals and actions taken or skipped. Link unanswered feedback and distinguish fixes awaiting confirmation. Flag unknowns. Leave replies, resolutions and PR merges to the user’s direction.
