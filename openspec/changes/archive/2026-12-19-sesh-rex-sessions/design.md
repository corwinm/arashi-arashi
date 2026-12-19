## Context

sesh 2.36 supports background session creation. Its Rex window adapter splits targets at a colon, so it cannot reliably accept a full Rex session ID for tab creation.

## Decisions

Keep the tmux window flow when TMUX is active. For local Rex, check the backend pin and verify the invoking pane and local app before creating worktrees. Require sesh 2.36 or newer within 2.x.

Use an exact directory match in the local session inventory. If there is no match, pass the absolute path as one argument to sesh connect --background. Verify the resulting directory and select by full client and session IDs. Reject ambiguous matches.

## Risks and recovery

Remote Control can deny display after creation. Preserve the session and worktrees, report selection instructions and never repeat creation. Only read-only inventory checks may repeat while a new shell starts.
