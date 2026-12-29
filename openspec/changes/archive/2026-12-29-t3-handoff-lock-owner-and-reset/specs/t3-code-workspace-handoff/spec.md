## ADDED Requirements

### Requirement: Persist non-secret lock owner metadata with crash-safe exclusion

Arashi SHALL protect every T3 handoff checkout using a two-layer exclusion protocol shared by `create`, `switch`, and `t3 reset`: (1) a kernel-enforced, crash-released, non-inheritable exclusive lock (`flock(2)` with `O_CLOEXEC` on macOS/Linux; exclusive non-shared `CreateFileW` or `LockFileEx` with `bInheritHandle = FALSE` on Windows) on a permanent, never-unlinked, 0-byte, plain owner-only, same-device coordination lock file at `<git-common-dir>/.arashi-t3-handoffs.coord/<checkoutHash>.coord`, paired with a separate checkout generation file `<git-common-dir>/.arashi-t3-handoffs.coord/<checkoutHash>.gen.json` (`{ "version": 1, "generation": <non-negative integer> }`, absent = `0`) updated only under Layer 1 via atomic stage, `fsync`, and `rename` from `.arashi-t3-handoffs.staging/` (so a partial write or crash can never corrupt the permanent lock inode or expose a lower valid generation), and (2) a durable, visible, private (`0o600` and UID-owned on POSIX; protected owner-only DACL and non-reparse-point on Windows), non-secret v1 JSON owner record at `<git-common-dir>/.arashi-t3-handoffs/<checkoutHash>.json.lock` published atomically via stage-and-hard-link from a verified same-device, plain owner-only sibling staging directory (`<git-common-dir>/.arashi-t3-handoffs.staging/`). The lock record SHALL validate against a closed v1 schema containing only `version` (`1`), `lockId` (UUID v4), `pid`, `processStartTime` (`null` or unit-tagged timezone-independent numeric platform start identifier: `linux-ticks:<ticks>`, `darwin-usec:<sec>:<usec>`, `darwin-ps-sec:<sec>`, or `win32-filetime:<filetime>`), `hostId` (SHA-256 of platform, host name, and Linux PID-namespace identity), `bootId` (SHA-256 of immutable Linux `/proc/sys/kernel/random/boot_id` or `null` on macOS/Windows), `command` (`create`, `switch`, or `reset`), `intentId` (`null` or validated switch intent), `checkoutHash`, and `createdAt` (ISO-8601 UTC timestamp), and MUST exclude prompt text, credentials, tokens, raw host names, and transport output. Arashi SHALL stage receipt temporary files in `.arashi-t3-handoffs.staging/`, SHALL close the staged lock handle after `fsync` and permission enforcement before linking, SHALL fail closed with `T3_LOCK_UNSUPPORTED` or `T3_RECEIPT_UNSAFE` when kernel locking, same-device coordination/staging storage, ownership, or directory safety cannot be verified, SHALL NEVER fall back to overwrite-capable `rename` for lock acquisition, SHALL NEVER treat incomparable `processStartTime` unit prefixes or sampled clock estimates as dead-owner proof, and SHALL release `<checkoutHash>.json.lock` only while holding the kernel coordination lock after verifying matching `(dev, ino)` and `lockId`.

#### Scenario: Concurrent handoffs and recovery serialize through non-inheritable kernel exclusion

- **WHEN** independent processes contend concurrently for the same checkout across `create`, `switch`, lock release, and `t3 reset`
- **THEN** the kernel coordination lock guarantees at most one active critical section at a time, is not inherited by spawned child processes, and releases automatically if any holder crashes
- **AND** Layer 2 lock publication succeeds atomically via hard link with complete, fsync'd, owner-only v1 JSON metadata without any 0-byte or half-written window

#### Scenario: Staged lock publication crashes before linking

- **WHEN** a process terminates after writing a staged lock file in `.arashi-t3-handoffs.staging/` but before linking it to `<checkoutHash>.json.lock`
- **THEN** the kernel releases the coordination lock, the checkout remains unlocked, and `.arashi-t3-handoffs/` contains no unknown or orphan temporary entry

#### Scenario: Stalled lock holder refuses to unlink a foreign replacement lock

- **WHEN** a lock holder attempts to release `<checkoutHash>.json.lock` while holding the kernel lock and finds a mismatched `(dev, ino)` or `lockId`
- **THEN** Arashi does not unlink the replacement file
- **AND** reports `T3_LOCK_CLEANUP_FAILED` while preserving any already-proven remote outcome

#### Scenario: Filesystem or OS cannot guarantee crash-safe exclusion

- **WHEN** kernel locking fails as unsupported, `.arashi-t3-handoffs.coord/` or `.arashi-t3-handoffs.staging/` is on a different device than `.arashi-t3-handoffs/`, or hard-link publication fails with `ENOTSUP`/`ENOSYS`/`EOPNOTSUPP`/`EXDEV`
- **THEN** Arashi cleans up its own staged file and fails closed with `T3_LOCK_UNSUPPORTED`
- **AND** does not fall back to overwrite-capable `rename` or uncoordinated lock removal

#### Scenario: Unsafe storage ownership, permissions, reparse points, or corrupt coordination state fail closed

- **WHEN** `.arashi-t3-handoffs/`, `.arashi-t3-handoffs.coord/`, `.arashi-t3-handoffs.staging/`, `<checkoutHash>.switch/`, or a target file is a symbolic link or Windows reparse point, lacks owner-only permissions/DACL, is not owned by the effective POSIX UID, or `<checkoutHash>.gen.json` contains invalid generation JSON
- **THEN** Arashi fails closed with `T3_RECEIPT_UNSAFE` without repairing permissions or mutating any state

### Requirement: Explicit targeted recovery reset of selected T3 handoff state

Arashi SHALL provide `aw t3 reset --path <existing-checkout>` as a dedicated, explicit, single-target recovery command while keeping `aw doctor` strictly non-mutating. Each invocation SHALL require `--path <existing-checkout>` and exactly one non-repeated target selector (`--lock`, `--create`, or `--intent <id>`), rejecting repeated target selectors or repeated single-valued options while preserving canonical combined boolean aliases (`-j`/`--json`, `-n`/`--dry-run`, `-y`/`--yes`). It SHALL support `-n/--dry-run` preview without mutation, file creation, or exclusive write-lock acquisition, `-j/--json` non-interactive output, `-y/--yes` confirmation, state-specific `--acknowledge <reason>` guards (`no-live-owner`, `duplicate-risk`, `reconciled-uncertain`, `legacy-reconciled`, `invalid-receipt`), `--expected-digest <sha256>` (required in non-interactive and JSON modes for all elevated-risk resets), `--expected-lock-id <uuid>` (for `--lock` only), and receipt-only `--t3-reconcile` (with optional `--t3-cli` and `--t3-base-dir`, requiring verified session cleanup before any mutation). Reset MUST NEVER clear a proven-live lock (`owner-live`, including when Layer 1 `kernelLockHeld` is true with an absent `.json.lock`), MUST NEVER remove a lock by age alone, MUST NEVER auto-clear a lock as a side effect of clearing a receipt, MUST classify unparseable, truncated, oversized, or invalid-UTF-8 receipt files as `corrupt-uncertain` (`reconciled-uncertain`) and preserve highest-risk precedence (`uncertain` > `legacy` > `accepted` > `invalid-receipt`) for malformed JSON objects, MUST reject unexpected or mismatched `--acknowledge` values, MUST increment and `fsync` checkout `generation` on committed receipt deletion, MUST warn operators about mixed-version quiescence when clearing receipts alongside pre-v1.46 binaries, MUST NEVER expose secrets, prompt text, raw `processStartTime`, or raw unreadable bytes, and MUST NEVER mutate sibling receipts or unrelated checkouts.

#### Scenario: Dry-run previews targeted reset without mutation or coordination file creation

- **WHEN** a user runs `aw t3 reset --path ROOT --lock --dry-run` or `aw t3 reset --path ROOT --intent <id> --dry-run`
- **THEN** Arashi inspects only the selected checkout and target using a non-creating read-only Layer 1 probe, classifies eligibility, blockers, and any required `--acknowledge` or `--expected-digest` inputs, and reports the plan without creating `.coord` files, acquiring an exclusive write lock, mutating files, prompting, or authenticating to T3 unless `--t3-reconcile` was explicitly requested for a receipt target

#### Scenario: Proven-live lock is refused unconditionally

- **WHEN** explicit `--expected-digest`/`--expected-lock-id` pin checks (if supplied) pass, and either the kernel coordination lock is currently held (`kernelLockHeld: true`, including when `<checkoutHash>.json.lock` is momentarily absent with no expected pin) or `<checkoutHash>.json.lock` matches a live process with matching host, applicable boot provenance, and comparable numeric `processStartTime`
- **THEN** `aw t3 reset --path ROOT --lock` fails closed with `T3_LOCK_OWNER_LIVE` even if `--acknowledge`, a matching `--expected-digest`, and `--yes` are supplied (while any mismatched or stale pin fails closed first with `T3_RESET_STATE_CHANGED`)
- **AND** leaves the lock and all receipts untouched

#### Scenario: Verified dead lock is cleared under kernel exclusion

- **WHEN** the kernel coordination lock is free and `<checkoutHash>.json.lock` has valid v1 metadata on the same host and PID namespace whose Linux `bootId` changed, PID is absent with complete provenance, or comparable numeric `processStartTime` proves PID recycling, and the user confirms (or supplies `-y/--yes`)
- **THEN** Arashi acquires the kernel coordination lock, re-verifies inside its own held lock that the target lock's `(dev, ino)`, `digest`, `lockId`, and dead-owner state are unchanged, unlinks only `<checkoutHash>.json.lock`, syncs the directory, releases the kernel lock, and leaves all receipts untouched

#### Scenario: Legacy, unreadable, foreign-host, or unverified lock requires explicit acknowledgment

- **WHEN** the kernel coordination lock is free (`kernelLockHeld: false`) and `<checkoutHash>.json.lock` is 0-byte (`legacy-empty`), oversized/corrupt/mismatched (`unreadable`), from a different host or Linux PID namespace (`foreign-host`), or lacks comparable/provable liveness (`owner-unverified`)
- **THEN** `aw t3 reset --path ROOT --lock` refuses without `--acknowledge no-live-owner` (emitting `T3_RESET_ACKNOWLEDGE_REQUIRED`) and, in non-interactive/JSON mode, without matching `--expected-digest <sha256>` (emitting `T3_RESET_DIGEST_REQUIRED`)
- **AND** never echoes raw unreadable lock bytes
- **AND** clears the lock only under the kernel coordination lock after re-verifying `(dev, ino)` and `digest` unchanged

#### Scenario: Definite pre-dispatch receipt failure is cleared surgically

- **WHEN** a targeted protocol 2 `--create` or `--intent <id>` receipt is in phase `preparing` with `preparation.project` not equal to `requesting`, `preparation.thread` equal to `not-attempted`, affirmative `checkoutMatches === true`, affirmative `branchMatches === true`, and no checkout lock exists
- **THEN** `aw t3 reset` allows clearing only that receipt after standard confirmation (or `-y/--yes`) while holding both the kernel coordination lock and Layer 2 reset lock, re-verifying `(dev, ino)`, `digest`, checkout identity, and symbolic branch inside its own held lock, incrementing and `fsync`ing checkout `generation` before unlinking the receipt
- **AND** preserves all sibling receipts and unrelated checkouts unchanged

#### Scenario: Unverified checkout identity or changed branch retains elevated protection

- **WHEN** a targeted `preparing` receipt has missing checkout identity (`checkoutMatches === null`, such as a pre-identity configured create receipt), replaced checkout identity (`checkoutMatches === false`), or a changed symbolic branch (`branchMatches === false`)
- **THEN** `aw t3 reset` refuses ordinary standard-eligible clearing and requires `--acknowledge reconciled-uncertain` (plus `--expected-digest` in non-interactive/JSON mode) and confirmation

#### Scenario: Accepted or reconciled-accepted receipt requires duplicate-risk acknowledgment

- **WHEN** a targeted receipt is `accepted`, or is `submitting` and `--t3-reconcile` positively proves `message-confirmed` with verified session cleanup
- **THEN** `aw t3 reset` refuses without `--acknowledge duplicate-risk` (and `--expected-digest` in non-interactive/JSON mode)
- **AND** clears only that receipt after required acknowledgment and confirmation under checkout exclusion

#### Scenario: Submitting or unverified uncertain receipt requires reconciliation evidence or explicit attestation

- **WHEN** a targeted protocol 2 receipt is `submitting` without `message-confirmed` reconciliation evidence, or `preparing` with `preparation.project === "requesting"` without both `project-confirmed` evidence and affirmative checkout and branch matches
- **THEN** `aw t3 reset` refuses without `--acknowledge reconciled-uncertain` (and `--expected-digest` in non-interactive/JSON mode)
- **AND** if `--t3-reconcile` session cleanup fails, aborts with `T3_AUTH_CLEANUP_FAILED` before prompting or mutating any file

#### Scenario: Unparseable, legacy, or malformed receipts preserve conservative risk floor

- **WHEN** a targeted receipt is oversized, truncated, invalid UTF-8, non-object JSON, v1 bridge / protocol 1 native, or a schema-invalid JSON object containing recognizable uncertain, legacy, or accepted markers (including `preparation.thread === "confirmed"`)
- **THEN** unparseable files classify as `corrupt-uncertain` (`--acknowledge reconciled-uncertain`), and schema-invalid JSON objects follow strict `uncertain > legacy > accepted > invalid-receipt` precedence
- **AND** only valid UTF-8 JSON objects within 1 MiB affirmatively containing zero uncertain, legacy, or accepted markers use `--acknowledge invalid-receipt`
- **AND** raw bytes and legacy error/guidance prose are never echoed

#### Scenario: Pre-unlink and post-unlink failures report exact mutation outcomes

- **WHEN** `unlink` throws, a pre-unlink abort leaves reset's own Layer 2 lock behind, or post-unlink `fsync`/lock-release/summary fails
- **THEN** a failed `unlink` re-verifies exact `(dev, ino)` and `digest` to report `unchanged` (`changed: false`), `committed` (`changed: true`), or `indeterminate` (`changed: null`)
- **AND** pre-unlink lock-release failures report `mutationOutcome: "unchanged"`, `changed: false`, and `retainedResetLockPath`
- **AND** post-unlink cleanup failures report `mutationOutcome: "committed"` and `changed: true`, while an unreadable sibling receipt during post-lock-reset summary preserves `ok: true` with `survivingReceipts: null` and a structured `T3_SURVIVING_RECEIPTS_UNREADABLE` warning

## MODIFIED Requirements

### Requirement: Prevent blind duplicate handoff retries

Arashi SHALL persist a private, credential-free receipt before native dispatch. Create receipts identify the exact canonical parent checkout. Switch receipts identify the exact selected checkout and a local intent ID supplied by `--t3-intent`, which defaults to `default`. Arashi SHALL reconcile saved identifiers on retry and SHALL NOT resubmit an accepted or potentially submitted task. Both configured and standalone `create` (after resolving the deterministic planned parent destination before native preflight) and `switch` SHALL capture the checkout's read-only monotonic `generation` BEFORE the first receipt-dependent admission read, SHALL bind the target receipt snapshot (`exists`, `(dev, ino)`, and SHA-256 `digest`) to that exact same initial observation, and SHALL verify both unchanged under the dispatch lock (incrementing and `fsync`ing `generation` on committed receipt mutations) so neither a concurrent `aw t3 reset` nor an absent-to-absent ABA interleaving can convert an in-flight handoff into an unauthorized fresh dispatch. Explicit targeted removal of a receipt SHALL occur only through `aw t3 reset` after its required verification or manual-reconciliation attestation.

#### Scenario: Definite failure is retried against the same workspace

- **WHEN** a matching receipt records a definite failed dispatch and the user reruns create for the same branch with `--conflict REUSE_EXISTING` and the same handoff intent
- **THEN** Arashi reuses the exact workspace and may attempt dispatch again without recreating it

#### Scenario: Successful dispatch is not duplicated

- **WHEN** create encounters a successful create receipt for the same parent checkout
- **THEN** Arashi SHALL refuse another automatic create handoff and report the saved identifiers and manual navigation guidance

#### Scenario: Accepted switch intent is retried

- **WHEN** switch receives the same task and settings for an accepted protocol 2 intent on the same checkout
- **THEN** Arashi SHALL verify the saved thread against the original project and checkout before returning saved success and navigation guidance without submitting another task
- **AND** if verification fails, Arashi SHALL report the unavailable thread separately, preserve the historical acceptance and never resubmit
- **AND** changing the task under that intent SHALL fail without launching

#### Scenario: A deliberate new switch intent follows a successful handoff

- **WHEN** the checkout has an accepted create or switch receipt and the user selects an unused switch intent ID
- **THEN** Arashi MAY start one new task after verifying the checkout and prerequisites and confirming that all prior handoffs on that checkout are resolved
- **AND** a fresh ID SHALL NOT bypass an unresolved receipt or active handoff

#### Scenario: Uncertain dispatch requires reconciliation

- **WHEN** a native request is interrupted, returns malformed output, or otherwise might have succeeded server-side without a trustworthy response
- **THEN** Arashi records and reports an indeterminate outcome
- **AND** refuses blind retry until the user reconciles the exact workspace/project/thread in T3

#### Scenario: Concurrent reset or absent-to-absent ABA during preflight cannot trigger a fresh dispatch

- **WHEN** `create` (configured or standalone, for an existing or planned nonexistent destination) or `switch` captures checkout `generation` and target receipt snapshot before native preflight, and before dispatch acquires the checkout lock another invocation dispatches and/or `aw t3 reset` deletes or replaces the receipt
- **THEN** dispatch detects the `generation` or receipt-snapshot mismatch under the lock and aborts with `T3_RECEIPT_CHANGED_CONCURRENTLY`
- **AND** generates no new identifiers and submits no task to T3

#### Scenario: Receipt protects prompt content and credentials

- **WHEN** any handoff state is persisted or returned
- **THEN** it contains only a prompt digest and allowlisted identifiers/outcomes
- **AND** excludes prompt text, tokens, credentials, authenticated URLs, and raw transport commands/output

### Requirement: Reconcile native partial success and retain legacy receipt protection

Before sending `project.create`, Arashi SHALL persist the client-generated project ID, exact checkout, environment ID and pending project mutation in the private receipt. Before sending `orchestration.launchThread`, Arashi SHALL persist the confirmed project ID, thread ID, message ID and submission marker. If either save fails, Arashi SHALL NOT send the corresponding request. Retries SHALL reconcile these identifiers. An uncertain submission SHALL only confirm acceptance, never blindly repeat it. Bridge-era and protocol 1 receipts SHALL block redispatch of the same task until manually reconciled (and optionally cleared afterward via explicit targeted `aw t3 reset --acknowledge legacy-reconciled`). Cleanup and receipt failure SHALL retain proven remote success.

#### Scenario: Preparation fails before sending a request

- **WHEN** a local checkout recheck fails before project creation or launch, or the launch ticket cannot be obtained
- **THEN** Arashi SHALL retain confirmed project evidence and allow the same intent to retry the unsent operation once the problem is corrected
- **AND** any operation that may have reached T3 SHALL remain indeterminate until reconciled

#### Scenario: Task acceptance response is lost

- **WHEN** the server accepts the task but the request times out
- **THEN** a retry reads the saved thread/message identifiers to confirm acceptance
- **AND** no second task is submitted

#### Scenario: Project creation acknowledgement is lost

- **WHEN** the project mutation may have reached T3 before the client lost its response
- **THEN** retries require the saved project ID at the exact checkout before continuing and SHALL NOT create a replacement

#### Scenario: Bridge-era receipt exists

- **WHEN** any valid version-1 receipt belongs to the exact checkout
- **THEN** native dispatch is blocked until manual reconciliation

### Requirement: Independent handoff evidence

Doctor SHALL inspect only the selected checkout and SHALL keep authenticated evidence reads separate from dispatch and readiness. Inspection SHALL remain strictly non-mutating, SHALL probe Layer 1 without creating coordination files or acquiring exclusive write locks, SHALL classify lock state (`absent`, `owner-live`, `owner-dead`, `foreign-host`, `legacy-empty`, `unreadable`, or `owner-unverified`) using kernel-lock liveness plus verified v1 lock owner metadata without auto-removing locks by age alone, SHALL expose only strictly allowlisted non-secret owner fields (excluding raw `processStartTime` and raw unreadable lock bytes), SHALL preserve `locked: true` and receipt `action: "preserve-lock"` whenever any lock exists (including `kernelLockHeld: true` with a momentarily absent `.json.lock`), and SHALL preserve screened `T3_INSPECTION_FAILED` error handling on unsafe or unreadable receipt storage.

#### Scenario: Uncertain submission

- **WHEN** a submitting receipt lacks exact user message evidence
- **THEN** inspection preserves uncertainty and sends no task

#### Scenario: Locked checkout

- **WHEN** a lock exists
- **THEN** report it without removal or retry authorization

#### Scenario: Locked checkout with live or dead owner metadata

- **WHEN** Layer 1 is held or `<checkoutHash>.json.lock` contains valid v1 owner metadata
- **THEN** inspection reports `locked: true`, `lock.kernelLockHeld`, `lock.state` (`owner-live`, `owner-dead`, `foreign-host`, or `owner-unverified`), `lock.digest`, `lock.pidRecycled`, allowlisted `lock.owner` fields (with boolean `processStartTimePresent` instead of raw start strings), and `lock.reset` guidance without removing the lock, creating `.coord` files, or authorizing automatic retry

#### Scenario: Locked checkout with legacy empty, unreadable, or malformed-schema lock

- **WHEN** the kernel coordination lock is free (`kernelLockHeld: false`) and `<checkoutHash>.json.lock` is 0 bytes, oversized, corrupt, or contains schema-invalid/malformed metadata fields
- **THEN** inspection reports `locked: true`, classifies `lock.state` as `legacy-empty` or `unreadable`, sets `lock.owner` to `null`, omits all raw file contents and untrusted field values from human and JSON output, and preserves the lock untouched
