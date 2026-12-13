## Why

[Issue #397](https://github.com/corwinm/arashi-arashi/issues/397) reports that switch and create reject tabs in Rex even though Rex can target the invoking pane’s session directly.

## What Changes

- Open a focused Rex window (tab) for explicit tab requests after validating the invoking pane.
- Document PATH, failure recovery and targeting. Leave independent sessions, configuration and client control out of scope.

## Capabilities

### New Capabilities

### Modified Capabilities

- `launch-disposition`: Add Rex to terminal tab mappings.

## Impact

Shared CLI planner, preflight, process runner tests and command help in arashi, launch reference in arashi-docs and session guidance in arashi-skills. Requires the Rex CLI only for Rex tabs.
