## Context

Rex apps can attach to many sessions. Labels and attachment cannot identify the invoking client.

## Goals / Non-Goals

Share switch and create launch planning. Keep automatic behavior, shell navigation and native tabs unchanged. No permission changes or session reuse across invocations.

## Decisions

- Resolve rex like other named launchers. Explicit --rex --tab requests the existing pane-scoped tab path even in tmux.
- Require exact block membership and an attached app matching the owner or explicit full REX_CLIENT. Check session.select support before hooks and recheck identity before acting.
- Send a structured session.create request with a fresh UUID per launch and one shell at the absolute primary path. Reuse the key for bounded transport recovery. Never match by label.
- Use client.perform for session.select with an exact client ID. Require its performed_by acknowledgement. A client can still deny Remote Control after advertising support.

## Risks / Trade-offs

Fail closed without client evidence. Selection acknowledges the app action, not persistent focus. On uncertain creation advise inspection. After confirmed creation retain the session and worktrees and provide selection-only recovery.

## Verification

The installed Rex CLI created disposable sessions with a shell at a path containing spaces, an apostrophe, an ampersand and Unicode. Replaying the same keyed request returned identical session, window and block IDs. Two deliberate launches with the same label produced distinct destinations. All disposable sessions were removed.

No isolated app client was available. The smoke test substituted client discovery, action inspection and selection. Tests cover denied Remote Control and missing or incorrect acknowledgements. Live app visibility remains unverified. No existing session, client or setting was changed.
