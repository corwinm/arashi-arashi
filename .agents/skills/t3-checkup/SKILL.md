---
name: t3-checkup
description: Give a read-only T3 Code status report for Arashi work, including implementation progress, PR checks, unanswered feedback and branch drift from main.
---

Use the supplied scope or infer it from the current thread, linked issues and PRs, aw list and local branches. Cross-check companion links, issue references and matching branches across repositories. Include work without a PR. Compare acceptance criteria and OpenSpec tasks with actual diffs, commits and remaining local changes.

Use T3 pull_request_read and ci_logs for current heads, drafts, mergeability, approvals, requested changes and checks. Inspect review threads, inline comments and conversation comments, including paginated results. For each outstanding item give the author, permalink, request and evidence of any reply or later fix. Distinguish unresolved discussions, fixes awaiting confirmation and unanswered questions. Check outdated comments against current code. Flag incomplete visibility.

Fetch origin without changing checkouts. In each repo run `git rev-list --left-right --count origin/main...HEAD` for the local branch and repeat with the fetched PR head verified against its SHA. Left counts commits behind, right counts ahead. Also compare the actual PR base if different. Report unpushed commits, divergent heads and missing refs explicitly. Use remote comparisons when no local checkout exists.

Lead with overall readiness and blockers. Give one row per repo with branch, PR link or local state, behind/ahead, CI and review status. Follow with outstanding feedback and prioritized next actions. Mark unavailable evidence unknown. Do not update branches, rerun jobs, post replies, resolve threads or merge.
