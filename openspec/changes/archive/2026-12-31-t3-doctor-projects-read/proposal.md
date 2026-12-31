## Why

Live validation for [issue #393](https://github.com/corwinm/arashi-arashi/issues/393) on T3 Code `v0.1.18` reproduced a failure in checkout-scoped `aw doctor --t3 --t3-authenticated`: the `project` stage failed with `T3_RESPONSE_INVALID` (`descriptor_invalid`) whenever the T3 server contained delegated-task threads whose IDs include `%`-encoded segments (such as `thread:delegated-task:command%3Amcp%3A...`). In addition, `GET /api/orchestration/shell` returns every thread on the server (~495 KiB at ~200 threads), approaching the 1 MiB readiness response cap even though doctor only reads project metadata and defaults.

## What Changes

- Switch checkout-scoped authenticated `aw doctor --t3 --t3-authenticated` project discovery from `GET /api/orchestration/shell` to `GET /api/projects`, matching `create --t3`, `switch --t3`, and `doctor --t3-handoffs --t3-reconcile`.
- Keep protocol 2 verification on `/.well-known/t3/environment` and the ticketed `server.getConfig` WebSocket RPC, keep `matchProject()` and `projectDefaults()` strict validation, and add regression coverage proving delegated-task threads do not break checkout-scoped readiness.
- Update the `t3-code-workspace-handoff` canonical requirement scenario for authenticated doctor and update the T3 workflow compatibility and validation matrix documentation.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `t3-code-workspace-handoff`: Authenticated checkout-scoped doctor reads project metadata and defaults through the projects API (`/api/projects`) instead of `/api/orchestration/shell`.

## Impact

- `repos/arashi`: `src/lib/t3-readiness.ts` and readiness test fixtures/suites. No CLI flags, JSON schema, or command contracts change.
- `repos/arashi-docs`: `docs/workflows/t3-code.md` compatibility and validation matrix updated with live `v0.1.18` and Windows CI evidence.
- `arashi-arashi`: OpenSpec delta in `openspec/changes/t3-doctor-projects-read/`.
