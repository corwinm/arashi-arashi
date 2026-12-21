---
name: t3-checkup
description: Check Arashi progress in T3 Code, update behind branches, retry transient CI failures and report unresolved feedback.
---

## Inspect

Identify task repos from the thread, issue, workspace and companion PRs. Include unpublished work. Fetch refs and compare local and remote heads with main and the actual PR base. Check acceptance criteria, approvals, mergeability, CI and all review threads and comments.

## Maintain

Act by default, including on drafts. Skip maintenance for report-only requests and finish preflight. Continue independent repos when one is blocked.

- Fast-forward clean local branches to verified upstreams when possible. Preserve dirty, divergent and unpublished work.
- For a behind, task-owned open PR, prepare a clean merge of its actual base in a temporary detached worktree at the verified remote PR SHA. Skip conflicts, prohibited merges, approval dismissal and queued PRs.
- Run repo checks there. Recheck both refs and push only a validated result to the explicit PR remote and branch without force. On failure leave the task branch unchanged. Remove only your disposable worktree after checking for unexpected edits. Retry from fresh remote state next time.
- After success fast-forward a clean matching checkout if possible. For clean unpublished task branches, integrate the base locally under the same checks and fast-forward only after success.
- Inspect CI logs. Retry only confirmed transient, side-effect-free failures once per job and SHA.

## Report

Refresh status. Lead with blockers, then list each repo’s progress, PR, drift, checks, approvals and actions taken or skipped. Link unanswered feedback and distinguish fixes awaiting confirmation. Flag unknowns. Leave replies, resolutions and PR merges to the user’s direction.
