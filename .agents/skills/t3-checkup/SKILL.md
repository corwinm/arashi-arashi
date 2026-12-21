---
name: t3-checkup
description: Check Arashi work in T3 Code, update behind branches, retry transient CI failures and report progress, PR readiness and outstanding feedback.
---

Perform routine maintenance by default, even for drafts and work awaiting review. If the user requests a report only or another skill calls for a read-only inventory, skip all maintenance.

## Inspect

Use the supplied scope or infer it from the current thread, linked issues and PRs, aw list and local branches. Cross-check companion links, issue references and matching branches across repositories. Include work without a PR. Compare acceptance criteria and OpenSpec tasks with actual diffs, commits and remaining local changes.

Use T3 pull_request_read and ci_logs for current heads, drafts, mergeability, approvals, requested changes and checks. Inspect review threads, inline comments and conversation comments, including paginated results. For each outstanding item give the author, permalink, request and evidence of any reply or later fix. Distinguish unresolved discussions, fixes awaiting confirmation and unanswered questions. Check outdated comments against current code. Flag incomplete visibility.

Fetch origin without changing checkouts. In each repo run `git rev-list --left-right --count origin/main...HEAD` for the local branch and repeat with the fetched PR head verified against its SHA. Left counts commits behind, right counts ahead. Also compare the actual PR base if different. Report unpushed commits, divergent heads and missing refs explicitly. Use remote comparisons when no local checkout exists.

## Maintain each task branch

Act without asking when the action is unambiguous and preserves current work. Continue with independent repos when one is blocked.

1. Fetch the latest refs. Confirm the task owns the branch and identify its actual PR base or documented integration branch. Skip completed PRs, shared base branches and uncertain targets. Never merge main directly into a stacked PR based on another feature.
2. In a clean task checkout, fast-forward to the verified remote head if behind it. If local and remote diverge or local commits are unpublished on a published branch, preserve both and report the discrepancy. For a dirty checkout, leave it untouched and use a temporary detached worktree at the verified PR head for an independent remote update when safe.
3. If behind the base, integrate it using a fast-forward where possible or a clean merge allowed by repository policy. Preview conflicts with `git merge-tree --write-tree HEAD <base-ref>` before merging. Stop that update on conflicts, required history rewrites, known approval dismissal or a merge queue. Never force-push or discard edits.
4. Run applicable repository checks on the updated tree. Push successful updates to existing task PR branches with a normal push after confirming the remote head is unchanged. Keep unpublished work local. Remove only temporary worktrees created here after verifying they contain no unique work.
5. Refresh checks on the resulting SHA. Use ci_logs to diagnose failures and ci_rerun once per failed job and SHA for clear transient infrastructure failures. Skip superseded runs, intentional cancellations and jobs with deployment or release side effects. Investigate reproducible failures and identify the specific fix. Leave product changes, public replies, thread resolution and PR merges for separate instructions.

## Report

Refresh branch comparisons, approvals and CI after maintenance. Lead with overall readiness and blockers. Give one row per repo with branch, PR link or local state, behind/ahead, CI and review status. Separate completed actions from skipped actions and explain why. Include outstanding feedback and prioritized next actions. Mark unavailable evidence unknown and newly triggered checks pending until verified.
