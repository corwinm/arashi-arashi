# t3-code-workspace-handoff Specification

## Purpose

Define optional T3 Code handoff from coordinated workspace creation, including prompt validation, native official T3 transport and authentication, negotiated version/capability compatibility, model preferences, explicit permissions, exact-checkout dispatch, outcome reporting, and safe recovery with retained legacy receipt protection.
## Requirements
### Requirement: Validate exactly one T3 prompt source before mutation

`aw create <branch> --t3 [task]` SHALL require exactly one nonempty prompt source: the optional inline `--t3` value or a readable UTF-8 file supplied by `--prompt-file`. `--prompt-file` SHALL require `--t3`. Arashi MUST reject missing, conflicting, empty, whitespace-only, unreadable, or invalidly encoded prompt input before hooks, managed-ignore changes, Git refs, worktrees, or external handoff dispatch.

#### Scenario: Inline prompt is accepted

- **WHEN** a user runs `aw create feature/example --t3 "Implement the accepted design"`
- **THEN** Arashi validates that inline task before workspace mutation
- **AND** uses it as the only handoff prompt source

#### Scenario: Prompt file is accepted

- **WHEN** a user runs `aw create feature/example --t3 --prompt-file task.md` and the file contains non-whitespace UTF-8 text
- **THEN** Arashi reads and validates the file before workspace mutation
- **AND** preserves its multiline content for dispatch

#### Scenario: Invalid prompt source fails early

- **WHEN** prompt sources are missing, both supplied, whitespace-only, unreadable, invalid UTF-8, or `--prompt-file` appears without `--t3`
- **THEN** Arashi returns an actionable validation error
- **AND** does not mutate workspace, Git, hook, managed-ignore, receipt, project, or thread state

### Requirement: Dispatch to the exact created parent checkout

After successful coordinated creation and required setup, Arashi SHALL dispatch through official interfaces with the exact created parent worktree as folder workspace, the current checkout, no UI opening during native dispatch, the validated prompt, and the effective permission mode. It SHALL NOT dispatch when creation fails or ask T3 to create another worktree.

#### Scenario: Coordinated workspace handoff succeeds

- **WHEN** all selected parent and child worktrees are successfully prepared
- **THEN** Arashi uses the exact canonical parent path as project workspaceRoot
- **AND** selects the root workspace strategy, opens no UI by default, submits the validated task and verifies a null thread worktree path

#### Scenario: Existing project uses an equivalent physical path

- **WHEN** a live project root identifies the exact parent checkout through different casing, separators, or a filesystem alias
- **THEN** Arashi reuses the physical matching project instead of creating another
- **AND** refuses ambiguous multiple matches

#### Scenario: Workspace preparation fails

- **WHEN** coordinated creation or required setup fails or rolls back
- **THEN** Arashi reports the creation failure
- **AND** does not dispatch to T3 or create a handoff receipt

#### Scenario: Paths and prompts contain platform-sensitive content

- **WHEN** the exact checkout path contains spaces or the task contains multiline or shell-significant text on macOS, Linux, or Windows
- **THEN** Arashi uses direct official CLI arguments for authentication and a ticketed WebSocket RPC payload for task text without shell interpolation

#### Scenario: Explicit browser navigation after acceptance

- **WHEN** the user requests `--t3-open` and coordinated dispatch succeeds
- **THEN** Arashi requests the hosted link in the default browser after dispatch and reports the outcome independently
- **AND** a failed browser request leaves acceptance intact

### Requirement: Apply explicit permission modes

T3 handoff SHALL accept exactly `approval-required`, `auto-accept-edits`, and `full-access` for `--permission`. The effective mode SHALL be `full-access` when omitted, SHALL always be passed explicitly to T3, and SHALL be reported in human, JSON, and receipt results.

#### Scenario: Permission defaults to full access

- **WHEN** a user requests T3 handoff without `--permission`
- **THEN** Arashi sets runtimeMode to full-access
- **AND** reports `full-access` as the effective mode

#### Scenario: Explicit permission is honored

- **WHEN** a user passes one of the three accepted permission values
- **THEN** Arashi passes and reports that exact value

#### Scenario: Invalid permission fails before mutation

- **WHEN** a user supplies any other permission value
- **THEN** Arashi rejects it before workspace mutation or T3 execution

### Requirement: Preserve workspaces and classify handoff outcomes

Arashi SHALL treat workspace creation, T3 project resolution/creation, thread creation, prompt dispatch, and UI opening as distinct outcomes. A post-create handoff failure MUST preserve the successfully created workspace and return nonzero with exact-path recovery guidance. UI outcome MUST NOT redefine a successful thread dispatch.

#### Scenario: Handoff succeeds with no UI

- **WHEN** the adapter creates or resolves the project, creates a thread, and dispatches the prompt with UI mode none
- **THEN** Arashi reports successful workspace, project, thread, and dispatch stages
- **AND** reports UI mode `none` plus manual desktop/mobile selection guidance

#### Scenario: Handoff fails after creation

- **WHEN** the workspace is successfully created but native dispatch fails
- **THEN** Arashi preserves all successfully created worktrees
- **AND** reports creation success separately from handoff failure with an actionable retry or reconciliation path

#### Scenario: Host UI cannot navigate

- **WHEN** a future explicit UI action fails after prompt dispatch
- **THEN** Arashi retains successful project/thread/dispatch outcomes
- **AND** reports only the UI stage as failed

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

### Requirement: Document client and environment boundaries

Canonical documentation SHALL state that the command runs on the repository/T3 host, the initiating conversation remains attached to its original workspace, connected desktop/mobile clients require the same reachable environment, and users manually select the reported project/thread. Documentation MUST label actual platform validation accurately.

#### Scenario: Mobile user initiates host-side work

- **WHEN** a user starts the workflow through a mobile client connected to the host environment
- **THEN** guidance directs host-side Arashi/T3 execution and manual selection of the reported thread
- **AND** does not claim phone-local CLI execution or automatic mobile navigation

#### Scenario: Validation evidence is platform-limited

- **WHEN** only macOS and a particular T3 combination were tested end to end
- **THEN** documentation identifies that evidence exactly
- **AND** does not claim Windows, Linux, or mobile end-to-end validation from unit-level subprocess coverage

### Requirement: Use a compatible native official T3 adapter

T3 handoff SHALL accept stable official T3 releases >=0.1.15 with matching CLI/server versions, negotiated orchestration protocol 2, and required authentication/catalog capabilities through a native adapter. Acceptance SHALL NOT depend on an exact patch whitelist. Prerelease, malformed, older, mismatched, or incompatible components SHALL fail closed. CLI/server identity and versions SHALL be rechecked before dispatch authentication. Arashi SHALL verify the selected local environment and required installed official CLI, authenticate through official session mechanisms, and verify session scopes, provider catalog and project reads before workspace mutation where feasible. Arashi SHALL NOT download runtime components, invoke the third-party bridge, or access private databases or credential stores. Ordinary commands SHALL NOT require T3.

#### Scenario: Official environment is compatible

- **WHEN** the selected local environment and installed official CLI report matching stable versions >=0.1.15 and protocol 2
- **THEN** Arashi verifies authenticated capabilities before workspace mutation

#### Scenario: Newer stable release is compatible

- **WHEN** matching newer stable CLI/server components expose protocol 2 and the required authentication, catalog and project interfaces
- **THEN** Arashi accepts the release without adding it to a patch whitelist

#### Scenario: Component versions change during preparation

- **WHEN** the installed CLI or selected server version changes after preflight
- **THEN** Arashi rechecks compatibility before issuing a dispatch session
- **AND** mismatched or changed components block remote mutation while preserving the prepared workspace

#### Scenario: Prerequisites fail

- **WHEN** discovery, authentication, reachability, or compatibility cannot be verified
- **THEN** Arashi fails before workspace mutation with selection/restart/version guidance
- **AND** does not guess another profile or download a component

#### Scenario: Dry-run avoids authentication mutation

- **WHEN** create with `--t3` is invoked with `--dry-run`
- **THEN** Arashi checks CLI version and read-only environment metadata without issuing or revoking a session
- **AND** defers authenticated capability checks to actual execution and creates no receipt, project, thread, or task

#### Scenario: Ordinary create has no T3 dependency

- **WHEN** create is invoked without `--t3`
- **THEN** no T3 discovery, authentication, or invocation occurs

#### Scenario: Unsupported protocol

- **WHEN** the descriptor omits the protocol or supplies a malformed or unsupported version
- **THEN** Arashi SHALL reject it before authentication or mutation and report the detected integer or a safe missing/malformed classification and supported versions

#### Scenario: Authenticated doctor

- **WHEN** doctor verifies a compatible protocol 2 checkout with explicit authentication
- **THEN** it SHALL use its own short-lived session, a ticketed catalog read and a protocol 2 shell read, revoke its session and report cleanup independently
- **AND** it SHALL NOT create a project, thread, task or receipt

#### Scenario: Protocol 2 launch

- **WHEN** create or switch hands off to a verified protocol 2 environment
- **THEN** Arashi SHALL verify the exact canonical project through the projects API and use one `orchestration.launchThread` request with explicit root strategy, effective permissions, selected model and options, and the original prompt
- **AND** persist stable identifiers and the submission marker before launch

#### Scenario: The environment cannot honor the exact checkout or requested permissions

- **WHEN** the checkout is T3's managed scratch root, effective session permissions are insufficient, managed policy disallows the requested runtime mode, or an agent mode can bypass required approvals
- **THEN** Arashi SHALL reject handoff before project creation or task submission without changing the requested permission
- **AND** an explicit session permissions list SHALL take precedence over legacy scopes even when empty

#### Scenario: Protocol 2 recovery after restart

- **WHEN** a protocol 2 launch may have reached T3
- **THEN** Arashi SHALL only confirm acceptance from matching thread, project, root checkout and saved user message evidence in the launch or thread projection
- **AND** SHALL NOT resubmit or fall back to protocol 1 when evidence is missing or the environment changes

#### Scenario: Upgrade from legacy T3

- **WHEN** a component is older than 0.1.15 or advertises protocol 1
- **THEN** Arashi SHALL require an upgrade before mutation and SHALL retain duplicate protection for legacy receipts without attempting legacy transport
- **AND** for an older release the diagnostic SHALL include the detected version and the supported minimum of 0.1.15, even if both components match and advertise protocol 2
- **AND** for an unsupported protocol the diagnostic SHALL identify the detected protocol and required protocol 2

### Requirement: Resolve supported model preferences explicitly

Arashi SHALL resolve `defaults.t3` per field using explicit CLI > workspace > user settings, followed by T3 project/server selections and unambiguous catalog defaults. Provider routing SHALL use a configured instance. Model and effort SHALL be validated against the official catalog without hardcoded model fallback. Bridge preferences SHALL require explicit migration and SHALL NOT be silently read.

#### Scenario: Personal choices override T3 defaults

- **WHEN** explicit or authored model/effort choices are supplied
- **THEN** supported choices determine the effective selection and are reported without secrets

#### Scenario: Selection is unsupported or ambiguous

- **WHEN** the selected provider/model/effort cannot be resolved from supported catalog entries
- **THEN** Arashi fails with explicit selection guidance and does not submit a task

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

### Requirement: Standalone T3 creation and navigation
Create SHALL support standalone worktrees without initialization and accepted native handoffs SHALL offer scoped navigation independently of dispatch.
#### Scenario: New standalone checkout
- **WHEN** a standalone handoff succeeds
- **THEN** report the exact checkout and hosted environment/thread link without claiming client selection

#### Scenario: Retry after a lost standalone response
- **WHEN** the caller explicitly reuses the same destination, branch and saved intent
- **THEN** Arashi skips creation hooks and checks the original receipt under lock without repeating uncertain submission

#### Scenario: Browser request fails
- **WHEN** the caller selects --t3-open and the host opener fails
- **THEN** the accepted task and hosted link remain available and browser failure is reported separately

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
