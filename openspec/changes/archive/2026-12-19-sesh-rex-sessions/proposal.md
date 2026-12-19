## Why

Issue #400 covers Rex users who want to return to a worktree session through sesh. The tmux-only launcher rejects these users outside tmux.

## What Changes

- Support explicit and configured sesh on local Rex for switch and create.
- Verify the pane, app and worktree. Preserve nested tmux and native tabs.
- Explain how to recover if the app cannot display a session.

## Capabilities

### Modified Capabilities

- `switch-command` selects the sesh backend and verifies the destination.
- `coordinated-create` checks prerequisites before mutation and preserves completed work.
- `launch-disposition` distinguishes Rex sessions from tabs.

## Impact

The CLI, documentation and agent skill change together. No configuration migration is required.
