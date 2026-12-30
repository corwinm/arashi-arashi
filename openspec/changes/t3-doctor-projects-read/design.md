## Context

Checkout-scoped `aw doctor --t3 --t3-authenticated` previously fetched `GET /api/orchestration/shell` and iterated over `shell.threads`, validating each thread's `id` and `projectId` against `identifier()` (`/^[a-zA-Z0-9][a-zA-Z0-9_.:-]{0,199}$/u`) before calling `matchProject(shell, checkout)` — even though `matchProject()` never inspects `threads`.

On T3 Code `v0.1.18`:
- Delegated-task threads use `%`-encoded identifiers (e.g., `thread:delegated-task:command%3Amcp%3A...`), causing `identifier()` to fail with `T3_RESPONSE_INVALID`.
- `/api/orchestration/shell` carries the entire server thread list (~495 KiB at 203 threads on an active host), putting active servers on a collision course with the 1 MiB readiness response cap.
- `GET /api/projects` returns only `{ projects, updatedAt }` (~17 KiB for 24 projects), includes `id`, `workspaceRoot`, `repositoryIdentity`, `defaultModelSelection`, `defaultThreadEnvMode`, and `deletedAt`, and is already the canonical endpoint used by `readT3HandoffState` in `t3-native.ts`.

## Goals / Non-Goals

- **Goals:**
  - Read checkout project metadata and defaults via `GET /api/projects` in `collectT3AuthenticatedReadFoundation`.
  - Keep strict validation of the `/api/projects` envelope (`projects` array and `updatedAt` timestamp), every project entry's identity fields (`id`, `workspaceRoot`, `deletedAt`), and the matched active project's `repositoryIdentity`, `defaultModelSelection`, and `defaultThreadEnvMode`.
  - Preserve bounded 1 MiB response limits, cancellation, session cleanup verification, and protocol 2 negotiation.
- **Non-Goals:**
  - Changing `identifier()` regex rules for Arashi-generated IDs or hosted URL safety.
  - Adding thread inspection or mutation to `aw doctor --t3`.

## Decisions

1. **Use `GET /api/projects` in `t3-readiness.ts`:**
   - Protocol 2 compatibility is already pinned twice before project discovery: public `/.well-known/t3/environment` (`orchestrationProtocolVersion === 2`) and authenticated ticketed WebSocket RPC `server.getConfig` (`?orchestrationProtocol=2` and `config.environment.orchestrationProtocolVersion === 2`).
   - Reading `/api/projects` follows least-data principles (no unrelated thread metadata crosses the HTTP boundary during doctor readiness) and scales with project count instead of thread count.
   - Every project entry must carry `deletedAt: null` or a valid ISO timestamp (matching `readT3HandoffState` in `t3-native.ts` and upstream `/api/projects` contracts); only `deletedAt: null` entries match as active.
   - The `/api/projects` envelope must carry a valid `updatedAt` ISO timestamp passing `t3WireTimestamp`.

## Risks / Trade-offs

- Existing readiness unit/integration test fixtures explicitly allowlisted `GET /api/orchestration/shell` and asserted its presence in the HTTP effect ledger. Updating those fixtures and assertions to `GET /api/projects` keeps strict allowlisting intact while also verifying `/api/orchestration/shell` is no longer requested.
