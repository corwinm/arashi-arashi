## Context

Rex calls tabs windows. The invoking block identifies its containing session even when another client has focus.

## Goals / Non-Goals

Preserve the original pane and exact directory for switch and create. Exclude session creation, selectors, settings and GUI control.

## Decisions

Resolve TERM_PROGRAM=rex only for tabs after explicit and managed choices. Require a full block UUID and inspect the session with autostart disabled. Verify membership across window layers including unfocused blocks, since labels and suffixes can also resolve. Carry the checked selector through create preflight. Invoke window new once with the selector and absolute cwd as separate arguments. Require a nonblank window_id.

## Risks / Trade-offs

A block can disappear after inspection. Report launch failure and recommend checking existing tabs before retrying because creation may have succeeded. Reject unknown inspection formats before mutation. Dry-run skips runtime checks.
