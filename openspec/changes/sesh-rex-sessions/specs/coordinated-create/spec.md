## ADDED Requirements

### Requirement: Local Rex sessions through sesh

Explicit and configured sesh SHALL use switch backend rules for the primary worktree. Before hooks or mutation check executable, version, routing, pane, client and advertised selection support. Dry runs SHALL require no live session.

#### Scenario: Resolve sesh launch intent

- **WHEN** Remote Control denies selection after sesh creates a session
- **THEN** preserve worktrees, report the existing session and selection-only recovery, and never retry creation or change permissions
