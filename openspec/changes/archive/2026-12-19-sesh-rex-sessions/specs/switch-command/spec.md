## MODIFIED Requirements

### Requirement: Support tmux sesh mode

The system SHALL provide a `--sesh` flag that uses sesh-based switching when running in tmux and SHALL validate prerequisites before attempting the switch.

#### Scenario: sesh mode succeeds in tmux

- **WHEN** the user runs `arashi switch --sesh` inside tmux and `sesh` is available
- **THEN** the system launches or switches to the selected worktree using sesh integration

#### Scenario: sesh mode requested outside tmux

- **WHEN** the user runs `arashi switch --sesh` outside both tmux and Rex
- **THEN** the system exits non-zero and explains that sesh requires tmux or a live local Rex pane

#### Scenario: sesh binary is unavailable

- **WHEN** the user runs `arashi switch --sesh` in tmux but `sesh` is not found
- **THEN** the system exits with an error indicating sesh is required and suggesting standard switch mode

## ADDED Requirements

### Requirement: Local Rex sessions through sesh

Explicit and configured sesh SHALL preserve older tmux workflows inside tmux, including nested tmux. Outside tmux a live Rex pane SHALL require sesh 2.36+ within 2.x, automatic Rex detection or a matching pin, local-only routing and a verified local app. Conflicting pins SHALL fail for local Rex. Inside tmux the new window resolves its own sesh backend.

#### Scenario: Resolve sesh launch intent

- **WHEN** the user switches with sesh in Rex
- **THEN** reuse one exact directory match or pass the absolute path as one background connect argument, verify the resulting path and select by full client and session IDs without guessing from focus or labels

#### Scenario: Remote Control denies display

- **WHEN** Remote Control denies selection of a new or reused session
- **THEN** switch exits non-zero, identifies the session and offers selection-only recovery without repeating creation or changing permissions
