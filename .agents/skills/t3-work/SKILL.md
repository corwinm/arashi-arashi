---
name: t3-work
description: Take an issue or direct task through an Arashi workspace, T3 implementation, review and approved PR publication.
---

## Start or resume

Read AGENTS.md and docs/implementation-workflow.md. Confirm scope, acceptance criteria and affected repos. Search the meta-repo and link any issue taken on. Check `aw list` and T3 threads before creating anything. Resume matching work at implementation.

For new multi-repo work or any child change, verify the official `t3` CLI is available on PATH or via `--t3-cli`. Follow the [handoff guide](../../../repos/arashi-docs/docs/workflows/t3-code.md) for setup and retries. Dry-run first. Include the parent and each affected child, preserving permission restrictions.

```sh
aw create issue-123-example --only arashi-arashi,arashi --t3 --prompt-file "$prompt" --permission approval-required
```

Pass the task, decisions, original checkout, repo list and instructions to resume this skill at implementation without creating another workspace. Confirm acceptance, share the thread link and leave implementation there. For new meta-only work skip the CLI and use `t3_worktree_handoff` with the same continuation.

## Implement and publish

1. Follow the guide and child rules for OpenSpec, tests, companion changes and separate commits. Preserve unrelated work.
2. Run all applicable checks and builds. Self-review every base-to-head diff and obtain independent review. Fix findings and revalidate.
3. Present reviewed SHAs, checks, risks and proposed PRs. Wait for explicit approval of the set before pushing.
4. Push only approved heads. Reuse existing PRs. Use `pull_request_create` only in verified repo context. For other repos use GitHub’s repository-targeted create tool and immediately link each PR in T3. Verify repo, base, head SHA and URL. Cross-link companions, reference the issue and report CI or partial failures.
