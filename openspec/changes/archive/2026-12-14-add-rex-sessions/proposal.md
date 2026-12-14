## Why

[Issue #401](https://github.com/corwinm/arashi-arashi/issues/401) lets a Rex user isolate a worktree's tabs and panes while keeping the source session available.

## What Changes

- Add --rex and named switch and create defaults. Keep automatic launch precedence and native tabs.
- Validate the invoking app before mutation and report recoverable partial success.

## Capabilities

### New Capabilities

### Modified Capabilities

- launch-disposition: Opt in to a fresh Rex session.
- switch-command: Accept `rex` as a switch mode and keep explicit tmux authoritative.
- create-command-defaults: Accept `rex` in terminal and editor create defaults.

## Impact

CLI, completion and command contracts, config schemas, docs and skill guidance change together. Remote hosts, session cleanup and sesh changes are out of scope.
