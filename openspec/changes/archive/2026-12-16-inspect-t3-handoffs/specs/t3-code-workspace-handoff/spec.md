## ADDED Requirements
### Requirement: Independent handoff evidence
Doctor SHALL inspect only the selected checkout and SHALL keep authenticated evidence reads separate from dispatch and readiness.
#### Scenario: Uncertain submission
- **WHEN** a submitting receipt lacks exact user message evidence
- **THEN** inspection preserves uncertainty and sends no task
#### Scenario: Locked checkout
- **WHEN** a lock exists
- **THEN** report it without removal or retry authorization

### Requirement: Standalone T3 creation and navigation
Create SHALL support standalone worktrees without initialization and accepted native handoffs SHALL offer scoped navigation independently of dispatch.
#### Scenario: New standalone checkout
- **WHEN** a standalone handoff succeeds
- **THEN** report the exact checkout and hosted environment/thread link without claiming client selection

#### Scenario: Retry after a lost standalone response
- **WHEN** the caller explicitly reuses the same destination, branch and saved intent
- **THEN** Arashi skips creation hooks and checks the original receipt under lock without repeating uncertain submission

#### Scenario: Browser request fails
- **WHEN** the caller selects --t3-open and the host opener fails
- **THEN** the accepted task and hosted link remain available and browser failure is reported separately

## MODIFIED Requirements

### Requirement: Dispatch to the exact created parent checkout

After successful coordinated creation and required setup, Arashi SHALL dispatch through official interfaces with the exact created parent worktree as folder workspace, the current checkout, no UI opening during native dispatch, the validated prompt, and the effective permission mode. It SHALL NOT dispatch when creation fails or ask T3 to create another worktree.

#### Scenario: Coordinated workspace handoff succeeds

- **WHEN** all selected parent and child worktrees are successfully prepared
- **THEN** Arashi uses the exact canonical parent path as project workspaceRoot
- **AND** selects the root workspace strategy, opens no UI by default, submits the validated task and verifies a null thread worktree path

#### Scenario: Existing project uses an equivalent physical path

- **WHEN** a live project root identifies the exact parent checkout through different casing, separators, or a filesystem alias
- **THEN** Arashi reuses the physical matching project instead of creating another
- **AND** refuses ambiguous multiple matches

#### Scenario: Workspace preparation fails

- **WHEN** coordinated creation or required setup fails or rolls back
- **THEN** Arashi reports the creation failure
- **AND** does not dispatch to T3 or create a handoff receipt

#### Scenario: Paths and prompts contain platform-sensitive content

- **WHEN** the exact checkout path contains spaces or the task contains multiline or shell-significant text on macOS, Linux, or Windows
- **THEN** Arashi uses direct official CLI arguments for authentication and a ticketed WebSocket RPC payload for task text without shell interpolation

#### Scenario: Explicit browser navigation after acceptance

- **WHEN** the user requests `--t3-open` and coordinated dispatch succeeds
- **THEN** Arashi requests the hosted link in the default browser after dispatch and reports the outcome independently
- **AND** a failed browser request leaves acceptance intact
