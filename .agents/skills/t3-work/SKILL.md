---
name: t3-work
description: Work an Arashi GitHub issue or direct task in a dedicated Arashi workspace and T3 Code thread, through checks, review and approval to publish companion PRs.
---

## Start or resume

Read AGENTS.md and docs/implementation-workflow.md. Resolve the issue and comments or restate the direct task as acceptance criteria. Search corwinm/arashi-arashi for related issues, link the issue taken on with link_issue and preserve any external source URL. A direct task can proceed without a ticket. Determine affected repositories, including contract consumers, docs and skills.

Check the current checkout, aw list and T3 threads first. In the assigned task workspace, skip creation and continue below. Reuse matching work on retry. For a new workspace, run from the coordinating checkout with a unique issue-NNN-short-name or task slug. Check aw create --help and preview with --dry-run. For example, substitute the real branch and prompt path.

```sh
aw create issue-123-example --only arashi --t3 --prompt-file "$prompt"
```

Repeat --only for affected children and verify the parent is included. Preserve the user's permission level with --permission where needed. For meta-only work use T3's current-thread worktree handoff per the workspace guide. Supply a self-contained continuation with the original request, decisions, issue, repos, original checkout path, checks and publication gate. Explicitly instruct the receiving thread to resume t3-work here without creating another workspace. Verify acceptance and share the returned thread link. Leave implementation to that thread. If delivery fails, inspect the created checkout and thread before retrying via aw switch --path with --t3 and the prompt file.

## Implement and review

1. Verify workspace paths, branches, fetched bases, starting heads and dirty state per repo. Read each AGENTS.md. Apply the guide's OpenSpec criteria and validation. Write regression tests before behavior changes. Implement across all owners and commit separately.
2. Run every applicable check in the guide and child instructions, including builds and contracts. Review each full base-to-head diff and working tree against acceptance criteria. Obtain the guide's independent repository-aware review as well. Fix findings, repeat affected checks and reviews, and record reviewed SHAs. Report blockers before requesting publication.
3. Present the proposed PR set, tests and review outcomes, risks and issue references. Ask once whether to push and open all listed PRs. Wait for explicit approval. Keep work local if declined.
4. On approval verify heads and scope still match. Push reviewed commits and use T3 pull_request_create for every changed repo, including meta when changed. Reuse existing PRs on retry. Follow the guide's issue references and update all bodies with reciprocal links. Verify thread links and CI for each pushed SHA. Report URLs, pending checks and any partial failures. Leave merging to finish.
