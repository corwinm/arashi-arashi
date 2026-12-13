## ADDED Requirements

### Requirement: Target Rex tabs by the invoking block

For switch and create with `--tab`, the system SHALL select Rex when TERM_PROGRAM is rex after explicit and managed launchers take precedence. It SHALL preserve ordinary launch and shell cd behavior.

For a live Rex launch, Arashi SHALL require a full `block:<UUID>` in `REX_BLOCK` and verify an exact block ID match across all windows and layers of the inspected session, including unfocused layers. Labels and partial IDs SHALL NOT satisfy this check.

#### Scenario: Multiple sessions are open

- **WHEN** the Rex CLI confirms the full REX_BLOCK belongs to the inspected session
- **THEN** Arashi requests one focused Rex window targeting that block with the absolute worktree directory as one argument
- **AND** the invoking pane and other sessions remain intact

#### Scenario: Rex target cannot be verified

- **GIVEN** switch or create is performing a live Rex tab launch
- **WHEN** the Rex CLI is missing, the block ID is missing or incomplete, session inspection fails or returns malformed or unparseable output, or the inspected session does not contain the exact block ID
- **THEN** Arashi reports TAB_DISPOSITION_UNSUPPORTED with recovery guidance before hooks or worktree mutation

#### Scenario: Dry-run has no live target

- **WHEN** create previews a Rex tab
- **THEN** no Rex access is required

#### Scenario: Creation fails or is ambiguous

- **WHEN** creation fails or its JSON lacks a nonblank string window_id
- **THEN** Arashi reports LAUNCH_FAILED without retry or fallback
- **AND** advises the user to check for an existing Rex tab before retrying
