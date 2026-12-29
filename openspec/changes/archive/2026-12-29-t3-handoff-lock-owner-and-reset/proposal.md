## Why

Issue [#393](https://github.com/corwinm/arashi-arashi/issues/393) tracks safe T3 Code handoff recovery. Arashi already persists protocol 2 create/switch receipts and provides read-only inspection and authenticated reconciliation (`aw doctor --t3-handoffs --path ROOT [--t3-reconcile]`), but `acquireReceiptLock` still writes an empty 0-byte `.lock` file and releases it unconditionally, and Arashi provides no supported way to clear a stale lock or an explicitly targeted receipt.

Because the lock file carries no owner metadata and has no crash-released kernel exclusion layer, inspection cannot distinguish a live concurrent handoff from a crashed owner, and operators are forced into manual filesystem deletion under `.git/.arashi-t3-handoffs/`—which risks breaking mutual exclusion against a racing handoff, deleting sibling switch receipts, or discarding an uncertain submission without reconciliation. As deferred in `openspec/changes/archive/2026-12-16-inspect-t3-handoffs/design.md`, targeted reset requires verifiable owner proof and crash-safe exclusion.

## What Changes

- Introduce a **two-layer crash-safe exclusion protocol** shared by `create`, `switch`, and `t3 reset`:
  1. A kernel-enforced, crash-released, non-inheritable exclusive lock (`flock(2)` with `O_CLOEXEC` on macOS/Linux; exclusive non-shared `CreateFileW` / `LockFileEx` with `bInheritHandle = FALSE` on Windows) on a permanent, never-unlinked, 0-byte, plain owner-only, same-device coordination lock file (`<git-common-dir>/.arashi-t3-handoffs.coord/<checkoutHash>.coord`), paired with a separate checkout generation file (`<git-common-dir>/.arashi-t3-handoffs.coord/<checkoutHash>.gen.json`) updated atomically via stage + `fsync` + `rename` under Layer 1 (`{ version: 1, generation }`), eliminating stale recovery-lock recursion, quarantine-restore races, short-write corruption, and absent-to-absent ABA races.
  2. A durable, visible, private (`0o600` and UID-owned on POSIX; protected owner-only DACL and non-reparse-point on Windows), non-secret v1 JSON owner record at `<checkoutHash>.json.lock` published atomically via stage-and-hard-link from `<git-common-dir>/.arashi-t3-handoffs.staging/` and released only under Layer 1 after verifying `(dev, ino)` and `lockId`.
- Resolve planned parent destinations before native preflight in both configured and standalone `create`, bind `create` and `switch` preflight admission to BOTH the checkout's monotonic `generation` and observed target receipt snapshot (`exists`, `(dev, ino)`, SHA-256 `digest`), and verify both unchanged under the dispatch lock so neither concurrent receipt resets nor absent-to-absent ABA interleavings can trigger duplicate dispatch (documenting mixed-version quiescence for pre-v1.46 binaries).
- Extend read-only `aw doctor --t3-handoffs --path ROOT` to probe Layer 1 non-creating/non-mutatingly (`O_RDONLY` + `LOCK_SH | LOCK_NB` on POSIX; non-creating read probe on Windows) and classify lock state (`absent`, `owner-live`, `owner-dead`, `foreign-host`, `legacy-empty`, `unreadable`, `owner-unverified`) using unit-tagged, timezone-independent numeric process identities and exact provenance (immutable Linux `boot_id` + PID namespace; never sampled clock estimates) without auto-removing locks by age or leaking raw bytes.
- Add a dedicated mutating recovery command `aw t3 reset --path <checkout> (--lock | --create | --intent <id>)`—keeping `aw doctor` strictly non-mutating—with `-n/--dry-run` preview, `-j/--json` closed single-document schema, `-y/--yes` confirmation, state-specific `--acknowledge <reason>` guards (`no-live-owner`, `duplicate-risk`, `reconciled-uncertain`, `legacy-reconciled`, `invalid-receipt`), mandatory `--expected-digest <sha256>` pinning for non-interactive elevated resets, optional `--t3-reconcile` (with verified session cleanup before mutation), conservative risk-floor handling for unparseable/truncated/malformed receipts, affirmative checkout-and-branch match for standard pre-dispatch clearing, and explicit `mutationOutcome` / `changed` / `cleanup` / `warnings` accounting.

## Capabilities

### Modified Capabilities

- `t3-code-workspace-handoff`: Add two-layer crash-safe exclusion with persistent checkout mutation generation and non-secret v1 lock owner metadata, bind `create` and `switch` preflight admission to checkout generation and receipt snapshot against concurrent reset and ABA races, extend read-only handoff inspection while preserving existing lock guarantees, and add explicit targeted recovery/reset (`aw t3 reset`) with strict per-state safety gates.
- `machine-readable-cli-output`: Add the closed single-document JSON success/error schema, exact option/guard precedence, canonical boolean alias compatibility, non-interactive confirmation/acknowledgment/digest-pin enforcement, and post-mutation outcome accounting for `aw t3 reset --json`.

## Impact

- `repos/arashi` (future child PR): Kernel coordination lock and monotonic checkout generation store, atomic stage-and-hard-link lock metadata and verified release, preflight destination planning and generation/snapshot binding for configured and standalone `create` and `switch`, cross-platform numeric process/boot/namespace probes, updated `t3-inspection.ts` and `doctor.ts`, new `aw t3 reset` command and recovery engine, regenerated `contracts/cli-commands.json` and shell completions, and unit/integration/3-process-concurrency/ABA/Windows CI tests.
- `repos/arashi-docs` (future child PR): `aw t3 reset` command reference, updated `aw doctor --t3-handoffs` documentation, mixed-version quiescence note, and updated T3 recovery runbook in `docs/workflows/t3-code.md`.
- `repos/arashi-skills` (future child PR): Updated T3 handoff inspection and targeted recovery/reset workflow guidance.
- `repos/arashi-vscode`: No VS Code command consumes `aw t3 reset`; record explicit reasoned exclusion in command-contract parity policy when the CLI command is registered.
- This proposal is **meta-repo design only** and makes no changes to child repositories. Companion child PRs will reference `corwinm/arashi-arashi#393` and cross-link before this change is archived.

## Non-goals

- Automatic or age-based stale lock expiration or self-healing during `aw create`, `aw switch`, or `aw doctor`.
- Bulk or wildcard reset (`--all`), automatic retry/resubmission of prompts, or mutating remote T3 projects/threads.
- Making `aw doctor` mutate any local file, lock, or receipt.
- Existing-thread continuation (`aw switch --t3-thread`, still blocked upstream in T3 Code) or direct desktop/mobile thread selection.
