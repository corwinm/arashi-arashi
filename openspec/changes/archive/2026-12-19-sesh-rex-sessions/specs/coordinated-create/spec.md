## MODIFIED Requirements

### Requirement: Coordinated create reports and rolls back invocation-owned work
Configured create SHALL return ordered per-repository outcomes with repository identity, branch, worktree destination, status, warnings, and failure details. If repository creation fails, it SHALL roll back invocation-created worktrees and branches in reverse dependency order, continue bounded cleanup after an individual rollback failure, preserve pre-existing state, and report both the originating failure and any residual cleanup failures.

#### Scenario: Coordinated create succeeds
- **WHEN** every selected repository is created successfully
- **THEN** output reports each resulting worktree path and a successful overall outcome in deterministic plan order

#### Scenario: A later repository fails
- **WHEN** mutation succeeds for earlier selected repositories and a later repository fails
- **THEN** Arashi removes only invocation-created state in reverse dependency order
- **AND** the final result identifies the failed repository plus any state that could not be rolled back

#### Scenario: Post-create launch fails

- **WHEN** repository creation succeeds but a subsequent launch fails
- **THEN** retain the completed worktrees and branches and report the launch failure separately

## ADDED Requirements

### Requirement: Local Rex sessions through sesh

Explicit and configured sesh SHALL use switch backend rules for the primary worktree. Before hooks or mutation check executable, version, routing, pane, client and advertised selection support. Dry runs SHALL require no live session.

#### Scenario: Resolve sesh launch intent

- **WHEN** Remote Control denies selection for a newly created or reused session
- **THEN** preserve worktrees, report the existing session and selection-only recovery, and never retry creation or change permissions
