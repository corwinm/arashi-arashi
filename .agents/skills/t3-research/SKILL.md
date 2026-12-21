---
name: t3-research
description: Investigate an Arashi problem in T3 Code, fix a small verified bug locally or file a focused meta-repo issue. Use for triage before committing to implementation.
---

Read AGENTS.md and the owning child's rules. Search open and closed issues in corwinm/arashi-arashi using symptoms, command names and errors. Check linked PRs and recent changes for an existing fix. Reproduce safely in a disposable fixture. Separate observed behavior from hypotheses and compare with the documented contract.

- If already fixed or tracked, show the evidence and link the relevant work. Avoid duplicate reports. A matching open bug can still qualify for a local fix.
- Fix locally only when expected behavior is clear, the cause is isolated and a regression test can demonstrate the correction. Record starting state, preserve unrelated edits, add the failing test first, make the minimal change and rerun it plus applicable checks from docs/implementation-workflow.md. Review the diff. Leave the fix local and report files, tests and remaining uncertainty.
- For broader, risky, ambiguous or unresolved work, capture the smallest useful reproducer, environment, expected and actual results, evidence, affected repos, unknowns and testable acceptance criteria. Use T3 create_issue in corwinm/arashi-arashi when filing is authorized. Otherwise present the draft for approval. Redact secrets. If evidence is too thin for a useful report, ask for the specific missing observation.

Use link_issue for issues taken on or filed. Respect investigation-only requests. End with the diagnosis and outcome. Leave workspace creation and PR publication to a separate work request.
