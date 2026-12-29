## ADDED Requirements

### Requirement: T3 reset JSON results

The Arashi CLI SHALL provide structured JSON results for `aw t3 reset --json` and `aw t3 reset --dry-run --json` using the standard single-document JSON envelope (`command: "t3 reset"`, `schemaVersion: 1`, `warnings` array) and strict stdout isolation. Combining canonical boolean short/long aliases (`-j --json`, `-n --dry-run`, `-y --yes`) SHALL remain compatible, while repeated target selectors (`--lock`, `--create`, `--intent`) or repeated single-valued options SHALL fail with `INVALID_OPTIONS` (exit `2`). Non-interactive JSON mode SHALL NEVER trigger interactive prompts and SHALL enforce deterministic precedence:

- Invalid, missing, repeated, or conflicting CLI options (including `--expected-lock-id` without `--lock`) SHALL fail first with `INVALID_OPTIONS` (exit `2`) in both dry-run and execution before target inspection.
- Checkout/storage/kernel-lock failures, failed valid `--expected-digest`/`--expected-lock-id` pins (evaluated before live-lock preview, absent-target no-op, and target-dependent acknowledgment/confirmation checks, including when the target is absent or replaced), and `--t3-reconcile` / cleanup failures SHALL fail with exit `1` in both dry-run and execution.
- Dry-run (`-n/--dry-run`) SHALL never prompt, never require `-y/--yes`, and never create coordination files or acquire exclusive write locks; after option, storage, and pin checks pass, an absent target with no expected pin (and `kernelLockHeld === false` for `--lock`) SHALL succeed idempotently with `data.action: "noop-absent"` (`exit 0`) before applying a visible checkout-lock blocker, and for present targets (or a held kernel lock on `--lock`) after reconciliation checks pass, dry-run SHALL return blocked previews (`action: "blocked"`, `exit 0`) when a blocker exists, and for targets without a blocker SHALL fail with `INVALID_OPTIONS` (exit `2`) only if an unexpected `--acknowledge` was supplied for a standard-eligible target, otherwise exiting `0` with `ok: true`, `data.dryRun: true`, `data.changed: false`, `data.mutationOutcome: "unchanged"`, and closed `data.target`, `data.classification`, `data.digest`, `data.eligible`, `data.readyToApply`, `data.blocker` (`null | "T3_LOCK_OWNER_LIVE" | "T3_HANDOFF_LOCKED"`), `data.requiredAcknowledge`, `data.requiresExpectedDigest`, `data.action` (`"would-clear" | "noop-absent" | "blocked"`), `data.cleanup`, `data.lock`, `data.receipt`, and `data.survivingReceipts`.
- An absent target with no expected pin (and `kernelLockHeld === false` for `--lock`) SHALL succeed idempotently with `ok: true`, `data.action: "noop-absent"`, `data.changed: false`, `data.mutationOutcome: "unchanged"`, and exit `0` without requiring `-y/--yes`, preceding the visible checkout-lock blocker (`T3_HANDOFF_LOCKED`) for receipt targets.
- Execution against a live-lock blocker on `--lock` or a checkout-lock blocker on an existing receipt target SHALL exit `1` with `T3_LOCK_OWNER_LIVE` or `T3_HANDOFF_LOCKED`.
- After earlier option, storage, pin, reconciliation, and blocker checks pass, supplying an unexpected `--acknowledge <reason>` against a standard-eligible target (`requiredAcknowledge === null`) SHALL fail with `INVALID_OPTIONS` (exit `2`) in both dry-run and execution; otherwise, mutating JSON execution SHALL require `-y/--yes` (`T3_RESET_CONFIRMATION_REQUIRED`, exit `2`) for all non-absent eligible targets, and for all elevated-risk targets SHALL additionally require both exact matching `--acknowledge <reason>` (`T3_RESET_ACKNOWLEDGE_REQUIRED`, exit `2`) and matching `--expected-digest <sha256>` (`T3_RESET_DIGEST_REQUIRED`, exit `2`).
- Every execution success and failure envelope SHALL report `mutationOutcome` (`"unchanged" | "committed" | "indeterminate"`), `changed` (`false` for `unchanged`, `true` for `committed`, `null` for `indeterminate`), and `cleanup` (`coordLockReleased`, `visibleLockReleased`, `dirSynced`, `sessionCleaned`, where lock-release fields are `null` if never acquired, `true` if released cleanly, and `false` only if release failed—with `retainedResetLockPath` populated only when `visibleLockReleased === false`), and MUST NEVER include secrets, prompt text, authenticated URLs, raw `processStartTime`, raw transport output, or raw unreadable lock/receipt bytes.

#### Scenario: Dry-run T3 reset JSON previews eligible and blocked targets with exit 0

- **WHEN** a user runs `aw t3 reset --path ROOT <target> --dry-run --json` (or `-n -j --json`) without `-y/--yes`, including against a blocked target (`T3_LOCK_OWNER_LIVE` or `T3_HANDOFF_LOCKED`)
- **THEN** stdout contains exactly one valid JSON envelope with `ok: true`, `command: "t3 reset"`, `schemaVersion: 1`, `warnings`, and exit code `0`
- **AND** `data` contains the closed target, classification, digest, eligibility, blocker, required-flag, action (`"would-clear"`, `"noop-absent"`, or `"blocked"`), `mutationOutcome: "unchanged"`, `changed: false`, cleanup, lock, receipt, and surviving-receipt fields
- **AND** no human prose, prompt, raw `processStartTime`, or raw unreadable file content appears on stdout

#### Scenario: Mutating T3 reset JSON enforces acknowledgment, digest pin, and confirmation precedence

- **WHEN** a user runs `aw t3 reset --path ROOT <target> --json` against an elevated-risk target and earlier option, storage, pin (if supplied), reconciliation, and blocker checks pass, but the invocation is missing matching `--acknowledge`, missing `--expected-digest`, or missing `-y/--yes`
- **THEN** stdout contains exactly one valid JSON error envelope with `ok: false`, `command: "t3 reset"`, and error code `T3_RESET_ACKNOWLEDGE_REQUIRED`, `T3_RESET_DIGEST_REQUIRED`, or `T3_RESET_CONFIRMATION_REQUIRED`
- **AND** `error.details` identifies `classification`, `requiredAcknowledge`, `digest`, `changed: false`, `mutationOutcome: "unchanged"`, and `cleanup`
- **AND** the process exits with code `2` without mutating any lock or receipt

#### Scenario: Mutating T3 reset JSON rejects unexpected acknowledgment or repeated selectors

- **WHEN** a user repeats a target selector or single-valued option, or supplies `--acknowledge <reason>` against a standard-eligible target (`requiredAcknowledge === null`) after earlier option, storage, pin, reconciliation, and blocker checks pass
- **THEN** stdout contains one valid JSON error envelope with `code: "INVALID_OPTIONS"` and the process exits with code `2` without mutating any file

#### Scenario: Mutating T3 reset JSON succeeds after required flags

- **WHEN** a user runs `aw t3 reset --path ROOT <target> --json --yes` (plus matching `--acknowledge <reason>` and `--expected-digest <sha256>` when elevated) and the target is safely cleared under exclusion
- **THEN** stdout contains exactly one valid JSON envelope with `ok: true`, `command: "t3 reset"`, `data.changed: true`, `data.mutationOutcome: "committed"`, `data.action: "cleared"`, `data.cleanup`, `data.survivingReceipts`, and `warnings`
- **AND** if a corrupt sibling receipt prevents reading `survivingReceipts` after a committed `--lock` reset, `ok` remains `true`, `data.survivingReceipts` is `null`, and `warnings` records `T3_SURVIVING_RECEIPTS_UNREADABLE` without raw bytes

#### Scenario: Absent target in JSON mode distinguishes unpinned no-op from stale pin

- **WHEN** a user runs `aw t3 reset --path ROOT <target> --json` with valid options for `<target>` and the targeted lock or receipt does not exist (with `kernelLockHeld === false`)
- **THEN** without a target pin, stdout contains `ok: true`, `data.action: "noop-absent"`, `data.changed: false`, `data.mutationOutcome: "unchanged"`, and exit code `0`
- **AND** with a valid pin for that target (`--expected-digest` for any target, or `--expected-lock-id` for `--lock`), stdout contains `ok: false`, `error.code: "T3_RESET_STATE_CHANGED"`, `error.details.changed: false`, `error.details.mutationOutcome: "unchanged"`, and exit code `1` (whereas `--expected-lock-id` without `--lock` fails at option validation with `INVALID_OPTIONS` and exit code `2`)

#### Scenario: Pre-unlink, failed-unlink, and post-unlink failures report exact outcome accounting

- **WHEN** a pre-unlink abort leaves reset's own Layer 2 lock behind, `unlink` fails with unprovable state, or post-unlink sync/lock release fails in JSON mode
- **THEN** stdout contains one JSON error envelope with `ok: false` and exit code `1`
- **AND** `error.details` reports `mutationOutcome: "unchanged"` (`changed: false`, `retainedResetLockPath`), `mutationOutcome: "indeterminate"` (`changed: null`), or `mutationOutcome: "committed"` (`changed: true`) respectively alongside exact `cleanup` flags
