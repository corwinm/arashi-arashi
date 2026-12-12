## ADDED Requirements

### Requirement: Target Rex tabs by the invoking block

For switch and create with `--tab`, the system SHALL select Rex when TERM_PROGRAM is rex after explicit and managed launchers take precedence. It SHALL preserve ordinary launch and shell cd behavior.

#### Scenario: Multiple sessions are open

- **WHEN** the Rex CLI confirms the full REX_BLOCK belongs to the inspected session
- **THEN** Arashi requests one focused Rex window targeting that block with the absolute worktree directory as one argument
- **AND** the invoking pane and other sessions remain intact

#### Scenario: Rex target cannot be verified

- **WHEN** the CLI is missing or the block is missing, incomplete, stale or absent from inspection
- **THEN** Arashi reports TAB_DISPOSITION_UNSUPPORTED with recovery guidance before hooks or worktree mutation

#### Scenario: Dry-run has no live target

- **WHEN** create previews a Rex tab
- **THEN** no Rex access is required

#### Scenario: Creation fails or is ambiguous

- **WHEN** creation fails or its JSON lacks a nonblank string window_id
- **THEN** Arashi reports LAUNCH_FAILED without retry or fallback
