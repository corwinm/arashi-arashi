## Context

Protocol 2 in pingdotgg/t3code v0.1.15 separates project mutation from orchestration. The thread CLI can resolve an ancestor and lacks the full permission and retry contract.

## Goals / Non-Goals

Support native launch and reconciliation on protocol 2 with stable matching versions >=0.1.15. Limit live provider tests to disposable workspaces. Exclude new checkout strategies, UI integration and lifecycle management.

## Decisions

- Pin the public integer protocol to the verified environment. Recheck before session issuance and compare authenticated config. Preview stops at public metadata. Doctor uses only owned short-lived sessions and read APIs.
- Read `/api/projects` for identity and defaults. Create missing projects through `/api/projects/mutate`. An unacknowledged mutation requires positive exact-project evidence before launch. Verify project creation by ID and canonical root. Send an Effect JSON Request over a ticketed socket with explicit root, runtime mode, model options and initial message. Reject the managed scratch root because T3 assigns a new folder there even for root launches. Honor explicit session permissions over scopes, enforce managed runtime ceilings and reject agent mode overrides that can bypass approvals. Validate model and option identifiers against receipt constraints before mutation. Never enable reuse or pass a branch that could move the checkout.
- Persist identifiers and submitting phase before launch. Derive command IDs from saved IDs. Bind new receipts to the wire version and block older receipts pending manual reconciliation. Require matching projection thread, project, null worktree path and user message ID for acceptance. A missing launch response permits only reconciliation through `/api/orchestration/threads/:threadId`. Both shell and detail reads use `x-t3-orchestration-protocol: 2`. Ticketed sockets use `orchestrationProtocol=2` and a matching Effect RPC exit ID.

## Risks / Trade-offs

A truncated history or changed protocol may require manual reconciliation. This conservative failure avoids duplicate provider work. Bound response sizes and deadlines, redact transport data and revoke owned sessions even on failure.
