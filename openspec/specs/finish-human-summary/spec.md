# finish-human-summary Specification

## Purpose
Help operators identify work at risk and understand the scope of coordinated cleanup before giving consent.
## Requirements
### Requirement: Human finish reports distinguish decisions from evidence

The default human assessment SHALL lead with the target, mode, readiness and next action. It SHALL distinguish pending decisions from recorded approvals and identify participating repositories, branches, risks and warnings. It SHALL group identical planned operations and hook previews with counts, preserve exceptions, state whether local branches will be kept or deleted, and omit empty sections and irrelevant placeholders.

Before the first prompt for manual completion, discard or removal consent, interactive finish SHALL show the cleanup plan and identify each affected repository and its branch.

The full per-repository evidence and exact ordered plan SHALL remain available through `-v` or `--verbose` and JSON. Presentation MUST NOT change prompts, safety checks, authorization, redaction, JSON or exit behavior.

The outcome SHALL report changed conditions that invalidate the plan, explicitly state when nothing was removed if known, and identify failed or skipped operations after partial cleanup. It MUST NOT repeat an assessment already displayed.

#### Scenario: Ready multi-repository dry run with retained branches

- **WHEN** a ready workspace has multiple participating repositories with identical hook previews and the user requests `--dry-run --keep-branches`
- **THEN** the summary names each repository and branch, counts planned worktree removals and matching hooks, and states that local branches will be kept

#### Scenario: Blocked cleanup

- **WHEN** the workspace has no valid cleanup plan
- **THEN** the summary identifies the blockers and directs the user to resolve them without displaying an empty plan

#### Scenario: Preview requires judgment

- **WHEN** a dry run finds missing base information and dirty work
- **THEN** the summary identifies the affected repositories and required decisions without prompting or implying consent

#### Scenario: Inspect detailed evidence

- **WHEN** a user requests a verbose dry run with a valid plan
- **THEN** the report includes screened integration evidence and ordered worktree and branch operations

#### Scenario: Interactive cleanup across different branches

- **WHEN** a child worktree uses a different branch from its parent and finish requires consent
- **THEN** finish shows both repositories and their respective branches before the first consent prompt
- **AND** after the decision, finish reports the outcome once and distinguishes a declined cleanup from partial failure

#### Scenario: Conditions change before removal

- **WHEN** revalidation detects a change and stops cleanup before any removal
- **THEN** the outcome explains that the assessment is stale, states that nothing was removed and directs the user to reassess
