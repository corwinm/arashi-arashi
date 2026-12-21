## ADDED Requirements

### Requirement: Human finish reports distinguish decisions from evidence

The default human report SHALL identify the target, preview mode, readiness, participating repositories and branches, risks, warnings, and remaining decisions. It SHALL summarize planned worktree removal, branch retention or deletion and hook previews when available. The full per-repository evidence and exact ordered plan SHALL remain available through `-v` or `--verbose` and JSON. Presentation MUST NOT change authorization, redaction, JSON or exit behavior.

#### Scenario: Preview requires judgment

- **WHEN** a dry run finds missing base information and dirty work
- **THEN** the summary identifies the affected repositories and required decisions without prompting or implying consent

#### Scenario: Inspect detailed evidence

- **WHEN** a user requests a verbose dry run with a valid plan
- **THEN** the report includes screened integration evidence and ordered worktree and branch operations

#### Scenario: Interactive outcome

- **WHEN** the plan has already been displayed before consent
- **THEN** finish reports the outcome without repeating the assessment and distinguishes a declined cleanup from partial failure
