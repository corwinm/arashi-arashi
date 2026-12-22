---
name: t3-work
description: Take an issue or direct task through an Arashi workspace, T3 implementation, review and approved PR publication.
---

## Start or resume

Read AGENTS.md and docs/implementation-workflow.md. Confirm scope, acceptance criteria and affected repos. Search the meta-repo and link any issue taken on. Check `aw list` and T3 threads before creating anything. Resume matching work at implementation.

For child changes include the parent and every affected child. Preview with `--dry-run`, then create once.

```sh
aw create issue-123-example --only arashi-arashi,arashi --no-launch --no-switch
```

Verify checkout paths and branches. Use `t3_thread_launch` with `workspaceStrategy: {type: "existing_worktree", worktreePath: "<absolute parent worktree>"}`. Inherit model and permissions unless directed otherwise. For meta-only changes use `t3_worktree_handoff`.

Pass the task, decisions, original checkout, repo list and instructions to resume at implementation. Verify acceptance and share the returned link. On uncertainty check existing threads before retrying. Alternatively use [aw create --t3](../../../repos/arashi-docs/docs/workflows/t3-code.md) instead of both steps with a compatible CLI and matching permissions.

## Implement and publish

1. Follow the guide and child rules for OpenSpec, tests, companion changes and separate commits. Preserve unrelated work.
2. Run all applicable checks and builds. Self-review every base-to-head diff and obtain independent review. Fix findings and revalidate.
3. Present reviewed SHAs, checks, risks and proposed PRs. Wait for explicit approval of the set before pushing.
4. Push only approved heads. Reuse existing PRs. Use `pull_request_create` only in verified repo context. For other repos use GitHub’s repository-targeted create tool and immediately link each PR in T3. Verify repo, base, head SHA and URL. Cross-link companions, reference the issue and report CI or partial failures.
