## Context

Arashi persists per-checkout T3 handoff state under `<git-common-dir>/.arashi-t3-handoffs/`:

- Create receipt: `<checkoutHash>.json` (v1 bridge or v2 native)
- Shared checkout lock: `<checkoutHash>.json.lock`
- Switch receipt namespace: `<checkoutHash>.switch/i-<hex(intentId)>.json` (v3 native)

Currently:

1. `acquireReceiptLock` in `repos/arashi/src/lib/t3-handoff.ts` creates a 0-byte `.lock` file with `open(lockPath, "wx", 0o600)` and releases it unconditionally with `rm(lockPath, { force: true })`.
2. `validateRoot` in `repos/arashi/src/lib/switch-t3-handoff.ts` enforces a strict allowlist over `.arashi-t3-handoffs/` entries (`<hash>.json`, `<hash>.json.lock`, `<hash>.switch`) and rejects unknown entries or orphan `.tmp` files with `T3_RECEIPT_UNSAFE`, while POSIX checks omit owner UID verification and `persistReceipt` writes `.tmp` files directly inside `.arashi-t3-handoffs/`.
3. `switch.ts` (`switchT3PinnedSettings`) reads receipts before `preflightT3Native`, and `create.ts` runs `prepareEnvironment` (`preflightT3Native`) before planning the parent destination (configured `create.ts:1828` vs `2083`) or resolving reuse (standalone `create.ts:1641`), leaving a preflight-to-lock window vulnerable to concurrent reset and absent-to-absent ABA races.
4. `aw doctor --t3-handoffs --path ROOT` reports only a boolean `locked` flag and `workspace-health-diagnostics` requires `aw doctor` to remain strictly non-mutating.

## Goals / Non-Goals

**Goals:**

- Establish crash-released, non-inheritable kernel mutual exclusion shared by lock acquisition, dispatch, release, and recovery so three-process races and recovery crashes cannot break exclusion.
- Persist a monotonic per-checkout mutation `generation` counter inside the coordination file to close both concurrent-reset retry races and absent-to-absent ABA races across `create` and `switch`.
- Record private, owner-only, non-secret v1 lock owner metadata atomically at lock creation time with zero 0-byte or half-written window.
- Prove local owner liveness vs. termination across macOS, Linux, and Windows using unit-tagged, timezone-independent numeric process identities and exact immutable provenance (zero sampled clock estimates, zero false deaths).
- Expose strictly allowlisted lock classification in read-only `aw doctor --t3-handoffs --path ROOT` using non-creating read-only kernel probes without auto-removing locks by age or leaking raw bytes.
- Provide an explicit, single-target, confirmation-gated reset command (`aw t3 reset`) with a closed JSON contract, deterministic precedence, conservative malformed-receipt risk floor, mandatory digest pinning for non-interactive elevated resets, and exact post-mutation outcome accounting.

**Non-Goals:**

- Automatic lock expiration by age/TTL.
- Bulk clearing across multiple intents or multiple checkouts.
- Remote T3 mutations (deleting projects/threads or resubmitting tasks).
- Converting `aw doctor` into a mutating command.
- Cross-host kernel lock coherence over local-only network filesystems (cross-host safety is enforced fail-closed via `hostId` / `foreign-host`).

## Decisions

### 1. Two-Layer Crash-Safe Exclusion & Checkout Generation Architecture

A purely file-based lockfile with quarantine-rename-and-restore cannot prevent a three-process exclusion break (owner A releases -> B acquires -> reset renames B's lock -> C acquires before restoration), and a file-based `.recover.lock` recursively inherits the stale-lock problem.

**Selected architecture — two complementary layers:**

#### Layer 1: Crash-Released Kernel Coordination Lock & Generation File (`<git-common-dir>/.arashi-t3-handoffs.coord/<checkoutHash>.coord`)

- Stored in a verified plain, non-symlink/non-reparse-point, owner-only (`0o700` + UID-owned on POSIX; protected owner-only DACL on Windows) sibling directory `.arashi-t3-handoffs.coord/` under the same verified `<git-common-dir>` parent identity and same device (`stat(coordDir).dev === stat(receiptDir).dev`).
- Each checkout has one permanent coordination file `<checkoutHash>.coord` (`0o600` + UID-owned on POSIX; protected owner-only DACL on Windows) that is **never unlinked** once created, eliminating `unlink` + `flock` inode divergence.
- **Persistent monotonic generation payload**: `<checkoutHash>.coord` holds a compact fixed-width (64-byte space-padded UTF-8) closed JSON object `{ "version": 1, "generation": <non-negative safe integer> }` (absent file represents read-only `generation: 0`).
  - **Atomic first-time initialization (no `O_CREAT` empty-file window)**: Never create `<checkoutHash>.coord` directly via `O_CREAT`. When opening `<checkoutHash>.coord` without `O_CREAT` returns `ENOENT`, stage the initial 64-byte JSON (`{"version":1,"generation":0}`) in `.arashi-t3-handoffs.staging/<uuid>.coord.init` (`open(..., "wx", 0o600)`, write, enforce `chmod(0o600)` or Windows owner-only DACL, `fsync()`, close handle), publish atomically via **`link(stagedInit, <checkoutHash>.coord)`** without ever replacing an existing `.coord` inode (`EEXIST` means a contender initialized it first—preserve the existing inode), unlink `stagedInit`, and `fsync(.arashi-t3-handoffs.coord/)` on POSIX before opening `<checkoutHash>.coord` without `O_CREAT`. A `SIGKILL` at any point before `link()` leaves no `.coord` file; after `link()`, `<checkoutHash>.coord` already contains valid synced JSON.
  - **Crash-safe generation increment**: Mutating operations read and increment `generation` **while holding Layer 1** on every committed receipt creation (`dispatchT3Handoff` creating or transitioning a receipt) and every committed `aw t3 reset` receipt deletion, writing the new fixed-width 64-byte JSON payload in a single `pwrite` at offset `0` (never `ftruncate(0)`) followed by `fsync(fd)`.
  - A corrupt/unparseable existing `.coord` file fails closed with `T3_RECEIPT_UNSAFE`.
- **Non-inheritable exclusive lock acquisition** (shared by `create`, `switch`, `t3 reset --lock`, `t3 reset --create`, `t3 reset --intent`):
  - **POSIX (macOS, Linux)**: After atomic initialization if `ENOENT`, open `<checkoutHash>.coord` without `O_CREAT` using `O_RDWR | O_NOFOLLOW | O_CLOEXEC`, verify `fstat` is a plain file with `(mode & 0o077) === 0` and `uid === geteuid()`, acquire `flock(fd, LOCK_EX | LOCK_NB)`, and validate the generation JSON. (`O_CLOEXEC` ensures spawned `t3`/`git`/opener children NEVER inherit the lock fd; `flock(2)` binds to the open file description rather than process-wide `fcntl`.)
  - **Windows**: After atomic initialization if absent (using owner-only DACL before `link()`), verify non-reparse-point and owner-only DACL, then open with `OPEN_EXISTING`, `bInheritHandle = FALSE`, and exclusive non-shared access (`CreateFileW` with `dwShareMode = 0`, or `LockFileEx` with `LOCKFILE_EXCLUSIVE_LOCK | LOCKFILE_FAIL_IMMEDIATELY` on a non-inheritable handle).
- **Non-creating read-only probe** (used by `aw doctor --t3-handoffs` and `aw t3 reset --dry-run`):
  - **Never** creates `.arashi-t3-handoffs.coord/` or `<checkoutHash>.coord`.
  - If `<checkoutHash>.coord` does not exist (`ENOENT`) -> `kernelLockHeld = false`, `generation = 0`.
  - If `<checkoutHash>.coord` exists -> verify plain owner-only non-reparse-point file, then:
    - **POSIX**: open `O_RDONLY | O_NOFOLLOW | O_CLOEXEC`, probe `flock(fd, LOCK_SH | LOCK_NB)` (non-mutating shared lock, released immediately before closing). `EWOULDBLOCK` proves `kernelLockHeld = true` without blocking other concurrent readers or acquiring an exclusive write lock.
    - **Windows**: non-creating `CreateFileW(path, GENERIC_READ, FILE_SHARE_READ | FILE_SHARE_WRITE, OPEN_EXISTING)` (when Layer 1 uses `dwShareMode = 0`, `ERROR_SHARING_VIOLATION` proves `kernelLockHeld = true` without acquiring any lock; when Layer 1 uses `LockFileEx`, non-blocking shared `LockFileEx(LOCKFILE_FAIL_IMMEDIATELY)` returns `ERROR_LOCK_VIOLATION` -> `kernelLockHeld = true`).
- **Crash & filesystem boundaries**:
  - On process exit, crash, `SIGKILL`, or `TerminateProcess`, the OS kernel releases Layer 1 atomically.
  - If the OS/filesystem rejects kernel locking (`ENOLCK`, `ENOTSUP`, `ENOSYS`), if `.arashi-t3-handoffs.coord/` or `.arashi-t3-handoffs.staging/` is on a different device than `.arashi-t3-handoffs/`, or on filesystems known to provide unsupported/local-only locking where kernel locking fails, Arashi **MUST fail closed with `T3_LOCK_UNSUPPORTED`**.
  - `flock(2)` / `LockFileEx` guarantees single-host mutual exclusion only; cross-host exclusion is **not** assumed from `flock` alone—locks from another `hostId` are always classified `foreign-host` in Layer 2.
  - **Runtime note**: Compiled Arashi binaries (Bun) invoke `flock(2)` / `CreateFileW` / `LockFileEx` directly via `bun:ffi` with zero external runtime dependencies. Under Node.js test execution (Vitest), real multi-process OS locking is exercised via Bun child processes (matching `switch-t3-durability-matrix.test.ts`), while keeping the fail-closed contract intact.

#### Layer 2: Durable Visible Crash-Barrier & Owner-Metadata Lock (`<git-common-dir>/.arashi-t3-handoffs/<checkoutHash>.json.lock`)

Layer 1 releases automatically on crash; Layer 2 persists on disk after a crash to block blind retry until an operator inspects the failure and runs `aw t3 reset --path ROOT --lock`, and preserves exclusion against older Arashi binaries (`<= v1.45.1`).

**Mixed-version compatibility & quiescence boundary:**

- **Active lock exclusion**:
  - New Arashi holding Layer 1 + Layer 2 blocks older Arashi (`open(.lock, "wx")` -> `EEXIST` -> `T3_HANDOFF_LOCKED`).
  - Older Arashi holding a 0-byte `.lock` blocks new `create`/`switch` (`link(staged, .lock)` -> `EEXIST` -> `T3_HANDOFF_LOCKED`).
  - Older Arashi holding a 0-byte `.lock` is classified by `t3 reset --lock` as `legacy-empty`, requiring `--acknowledge no-live-owner` (+ `--expected-digest` in non-interactive/JSON mode) and confirmation that no pre-v1.46 Arashi process is running.
- **Mixed-version quiescence requirement for receipt resets**:
  - Pre-v1.46 Arashi binaries do not acquire Layer 1 or verify checkout `generation` / receipt snapshots between preflight and dispatch. Consequently, if a pre-v1.46 `aw switch --t3` or `aw create --t3` is mid-preflight while a new `aw t3 reset` deletes a receipt and releases both locks, the older binary cannot detect the deletion.
  - Therefore, formal concurrent-reset safety applies to **cooperating v1.46+ binaries**; operators running `aw t3 reset` in mixed-version environments MUST ensure mixed-version quiescence (no pre-v1.46 `aw create --t3` or `aw switch --t3` processes running against the repository). Both `aw t3 reset` human confirmation text and recovery docs MUST state this boundary explicitly.

### 2. Lock Owner Metadata Schema (v1)

Layer 2 (`<checkoutHash>.json.lock`) contains a closed-schema UTF-8 JSON object (parse buffer bounded at 16 KiB, owner-only `0o600` + UID-owned on POSIX / protected owner-only DACL on Windows):

```json
{
  "version": 1,
  "lockId": "550e8400-e29b-41d4-a716-446655440000",
  "pid": 42195,
  "processStartTime": "darwin-usec:1766865612:345678",
  "hostId": "<64-hex sha256>",
  "bootId": "<64-hex sha256 on Linux, or null>",
  "command": "create",
  "intentId": null,
  "checkoutHash": "<64-hex sha256 of canonical workspacePath>",
  "createdAt": "2026-12-27T20:10:12.345Z"
}
```

Strict closed validation (unknown keys or malformed values fail closed as `unreadable`):

- `version`: literal integer `1`.
- `lockId`: canonical lowercase UUID v4.
- `pid`: positive safe integer (`1 <= pid <= 2^31 - 1`).
- `processStartTime`: `null` or strict unit-tagged numeric identity matching:
  - Linux: `^linux-ticks:[0-9]{1,20}$` (field 22 `starttime` ticks from `/proc/<pid>/stat` parsed after the last `)`)
  - macOS native: `^darwin-usec:[0-9]{1,20}:[0-9]{1,6}$` (`proc_pidinfo(PROC_PIDTBSDINFO)` `pbi_start_tvsec` + `pbi_start_tvusec`)
  - macOS subprocess fallback: `^darwin-ps-sec:[0-9]{1,20}$` (`ps -ww -p <pid> -o lstart=` run with `TZ=UTC` and `LC_ALL=C`, parsed strictly to integer UTC epoch seconds)
  - Windows: `^win32-filetime:[0-9]{1,20}$` (Win32 `GetProcessTimes` / `(Get-Process -Id ([int]::Parse($env:ARASHI_T3_TARGET_PID)) -ErrorAction Stop).StartTime.ToFileTimeUtc()`)
  - **Comparability invariant**: Two `processStartTime` values are comparable **only** if both are non-null and share the exact same unit tag prefix (`linux-ticks:`, `darwin-usec:`, `darwin-ps-sec:`, or `win32-filetime:`). If prefixes differ (e.g., `darwin-usec:` vs `darwin-ps-sec:`), comparison MUST treat them as incomparable and fail closed as `owner-unverified`—never `owner-dead`.
- `hostId`: 64-char lowercase hex SHA-256 of `platform + "\0" + hostname + "\0" + namespaceProvenance` (on Linux, `namespaceProvenance` is the exact `/proc/self/ns/pid` symlink target `pid:[<ino>]`; if unreadable on Linux, set `bootId: null` and `processStartTime: null` so liveness fails closed as `owner-unverified`).
- `bootId`:
  - **Linux**: 64-char lowercase hex SHA-256 of the exact immutable `/proc/sys/kernel/random/boot_id` UUID (or `null` if unreadable).
  - **macOS and Windows**: always `null`! Neither `kern.boottime` (NTP-adjustable) nor `UtcNow - TickCount64` (sampled estimate) is hashed into `bootId`; rebooted locks on macOS/Windows are detected cleanly via absent PID or mismatched comparable `processStartTime`.
- `command`: closed enum `"create" | "switch" | "reset"`.
- `intentId`: `null` or validated switch intent literal (`^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`).
- `checkoutHash`: 64-char lowercase hex SHA-256 of canonical workspace path matching the lock filename stem.
- `createdAt`: strict ISO-8601 UTC timestamp (`^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{3}Z$`). Informational only; **never** used for age-based expiration.

### 3. Storage Hardening, Atomic Publication, & Owner-Verified Release

**Storage safety invariants:**

- Validate `<git-common-dir>` parent identity (`dev:ino`) and never silently `chmod` or repair an unsafe pre-existing `.arashi-t3-handoffs/`, `.arashi-t3-handoffs.coord/`, `.arashi-t3-handoffs.staging/`, or `<hash>.switch/` directory before failing closed with `T3_RECEIPT_UNSAFE`.
- On **POSIX**: EVERY directory and file check MUST verify plain non-symlink kind, `(mode & 0o077) === 0`, AND `uid === process.geteuid()`.
- On **Windows**: EVERY directory and file check MUST reject symbolic links and NTFS reparse points / junctions (`FILE_ATTRIBUTE_REPARSE_POINT`) and verify protected owner-only DACL (`owner === currentUser`, Allow-only rules for `currentUser`).
- Verify `stat(coordDir).dev === stat(receiptDir).dev` AND `stat(stagingDir).dev === stat(receiptDir).dev` (rejecting cross-mount splits with `T3_LOCK_UNSUPPORTED`).
- Stage BOTH lock files (`<lockId>.lock`) and receipt write temporary files (`<uuid>.receipt.tmp`) in `.arashi-t3-handoffs.staging/` so concurrent checkouts sharing one Git repo never trip `validateRoot()`, while unexpected/orphan files directly inside `.arashi-t3-handoffs/` still fail closed with `T3_RECEIPT_UNSAFE` and remain byte-preserved. Never indiscriminately wipe `.arashi-t3-handoffs.staging/`; each invocation cleans only its own staged file.

**Atomic lock acquisition (under Layer 1):**

1. Validate receipt root, coord dir, and staging dir safety before creating missing directories.
2. Acquire Layer 1 non-inheritable exclusive lock on `<checkoutHash>.coord` (`EWOULDBLOCK` -> `T3_HANDOFF_LOCKED`). Hold Layer 1 for the entire critical section.
3. Stage `<staging>/<lockId>.lock` via `open(..., "wx", 0o600)`, write complete v1 JSON, enforce `chmod(0o600)` (POSIX), `fsync()`, record `(dev, ino)` from `fstat()`, and **close the file handle** (prevents Windows sharing conflicts). On Windows, apply and verify protected owner-only DACL.
4. Publish Layer 2 atomically via **`link(stagedPath, <checkoutHash>.json.lock)`**:
   - `EEXIST`: crash lock or legacy lock exists -> unlink own `stagedPath`, release Layer 1, fail with `T3_HANDOFF_LOCKED`.
   - `ENOTSUP` / `ENOSYS` / `EOPNOTSUPP` / `EXDEV`: unlink own `stagedPath`, release Layer 1, fail closed with `T3_LOCK_UNSUPPORTED` (never fall back to `rename()` or 0-byte `open("wx")`).
5. Unlink `stagedPath` and `fsync(.arashi-t3-handoffs/)` on POSIX.

**Owner-verified lock release (still holding Layer 1):**

1. While still holding Layer 1, verify `lstat(lockPath, { bigint: true })` and open `lockPath` with `O_RDONLY | O_NOFOLLOW | O_CLOEXEC` (plain owner-only UID-owned file, matching `(dev, ino)` and `lockId === ownLockId`).
2. When matched, `unlink(lockPath)` directly and `fsync(.arashi-t3-handoffs/)` on POSIX—no quarantine-rename-restore window because Layer 1 excludes all cooperating contenders.
3. If `lockPath` is absent or its `(dev, ino)` / `lockId` does not match `ownLockId`, do NOT unlink the foreign file; release Layer 1 and report `T3_LOCK_CLEANUP_FAILED` while preserving any already-proven remote outcome.
4. Release Layer 1 (`close(coordFd)`).

### 4. Preflight Admission Binding & ABA Prevention (`switch` and Configured/Standalone `create`)

To prevent BOTH concurrent receipt resets during preflight AND absent-to-absent ABA races (A & B both observe absent -> A dispatches -> operator resets A -> B dispatches again):

- **Planned destination resolution before native preflight in `create`**:
  - **Standalone `create`**: Resolve the deterministic destination path from the existing standalone planner *before* `prepareEnvironment` / `preflightT3Native` (without mutating Git or running hooks). If the destination already exists (`--conflict REUSE_EXISTING`), canonicalize via `realpath(destination)`; if it does not yet exist, canonicalize its nearest existing ancestor directory and join the remaining normalized segments so the computed path matches post-creation `realpath(worktreePath)` (failing closed with `T3_WORKSPACE_CHANGED` if post-creation `realpath` ever diverges from the planned canonical path!).
  - **Configured `create`**: Run deterministic parent destination planning (`resolveWorktreePathPlan` for the parent destination, read-only) *before* `prepareEnvironment` / `preflightT3Native`, using the same existing-vs-nonexistent canonicalization rule.
- **Admission snapshot captured at the first admission read, before `preflightT3Native`** (for `switch`, standalone `create`, and configured `create`):
  - Read `expectedGeneration` from `<checkoutHash>.coord` (`0` if absent) **before** the first receipt-dependent admission read (before `switchT3PinnedSettings` reads any receipt in `switch`, and before any create-receipt read in `create`), and bind `expectedReceiptSnapshot` (`{ exists: false } | { exists: true, identity: "<dev>:<ino>", digest: "<sha256>" }`) to that **exact same initial receipt observation** (never a separate subsequent read).
- **Verification under Layer 1 + Layer 2 in `dispatchT3Handoff`**:
  - Re-read current `generation` from the locked `.coord` fd and current target receipt snapshot via `O_RDONLY | O_NOFOLLOW | O_CLOEXEC`.
  - If `currentGeneration !== expectedGeneration` **OR** current receipt snapshot differs from `expectedReceiptSnapshot` -> **abort immediately with `T3_RECEIPT_CHANGED_CONCURRENTLY`** (zero remote mutations, zero fresh UUID generation, zero dispatch)!
  - Before sending any remote mutation (when writing the initial receipt or committing a receipt transition), increment and `fsync` `generation` inside `<checkoutHash>.coord` under Layer 1!

### 5. Cross-Platform Read-Only Lock Liveness Classification

Exact closed classification order (used by `aw doctor --t3-handoffs` and `aw t3 reset --lock` Phase 1; during `aw t3 reset` Phase 2, revalidation runs *inside* reset's own held Layer 1 lock and evaluates Layer 2 directly without probing its own Layer 1 lock):

1. Unsafe directory or file (symlink, reparse point, non-file, non-owner-only, wrong POSIX UID) -> fail closed with `T3_RECEIPT_UNSAFE`.
2. Non-creating read-only Layer 1 probe (`kernelLockHeld`):
   - If `kernelLockHeld === true` -> **`owner-live`** unconditionally—**even if `<checkoutHash>.json.lock` is momentarily absent** (`locked: true`, `kernelLockHeld: true`, `digest: null`, `owner: null`)! Never misclassify a live acquiring/releasing owner as `absent`.
3. If `<checkoutHash>.json.lock` is absent (`ENOENT`) and `kernelLockHeld === false` -> **`absent`**.
4. Compute streaming SHA-256 `digest` of `<checkoutHash>.json.lock` (O(1) memory).
   - `0` bytes -> **`legacy-empty`**.
   - Exceeds 16 KiB, invalid UTF-8/JSON, fails closed v1 schema, or `checkoutHash` mismatch -> **`unreadable`** (raw bytes NEVER echoed).
5. Valid v1 lock metadata matching `checkoutHash` (with Layer 1 free):
   - `hostId !== currentHostId` (different host OR different Linux PID namespace) -> **`foreign-host`**.
   - On **Linux**: if `bootId === null` or `currentBootId === null` -> **`owner-unverified`**; if `bootId !== currentBootId` -> **`owner-dead`** (`pidRecycled: false`, host rebooted).
   - Probe local `pid`:
     - OS confirms PID absent (`ESRCH` / Windows process not found) -> on Linux, only when `hostId` and `bootId` provenance are complete; on macOS/Windows, when `hostId` matches -> **`owner-dead`** (`pidRecycled: false`).
     - OS returns `EPERM` or probe error -> **`owner-unverified`**.
     - PID exists -> read current process's unit-tagged numeric `processStartTime` (on Windows via explicit `$env:ARASHI_T3_TARGET_PID`, never `$pid`):
       - Both non-null, **same unit tag prefix**, and equal -> **`owner-live`**.
       - Both non-null, **same unit tag prefix**, and unequal -> **`owner-dead`** (`pidRecycled: true`).
       - Either `null`, unreadable, or **different unit tag prefixes** -> **`owner-unverified`**.

### 6. CLI Surface: Dedicated `aw t3 reset` (Keeping `aw doctor` Strictly Non-Mutating)

```text
aw t3 reset --path <existing-checkout> (--lock | --create | --intent <id>)
  [-n, --dry-run]
  [-j, --json]
  [-y, --yes]
  [--acknowledge <reason>]
  [--expected-digest <sha256>]
  [--expected-lock-id <uuid>]
  [--t3-reconcile [--t3-cli <executable>] [--t3-base-dir <absolute-directory>]]
```

**Option & alias rules:**

- Boolean flags (`-j`/`--json`, `-n`/`--dry-run`, `-y`/`--yes`) honor `cli-option-conventions` and `machine-readable-cli-output`: combining short and long forms (e.g., `-j --json`) is redundant and compatible.
- Target selectors (`--lock`, `--create`, `--intent <id>`) MUST appear **exactly once** (combining different selectors or repeating `--intent`, `--lock`, or `--create` fails with `INVALID_OPTIONS`).
- Single-valued options (`--path`, `--acknowledge`, `--expected-digest`, `--expected-lock-id`, `--t3-cli`, `--t3-base-dir`) reject duplicate/conflicting occurrences with `INVALID_OPTIONS`.
- `--t3-reconcile` is rejected with `--lock`; `--t3-cli` and `--t3-base-dir` require `--t3-reconcile`; `--expected-lock-id` requires `--lock`; no positional arguments accepted.

**Closed `--acknowledge <reason>` enum:**

- `no-live-owner`: Lock is `legacy-empty`, `unreadable`, `foreign-host`, or `owner-unverified`. **Never overrides `owner-live`.**
- `duplicate-risk`: Receipt is `accepted`, `accepted-reconciled`, or malformed JSON whose highest recognizable risk floor is `accepted`.
- `reconciled-uncertain`: Receipt is `submitting-uncertain`, `project-requesting-uncertain`, `unverified-checkout-or-branch`, or `corrupt-uncertain` (unparseable/truncated/oversized/invalid-UTF-8 or malformed JSON with uncertain markers).
- `legacy-reconciled`: Receipt is `legacy` (v1 bridge or protocol 1 native) or malformed JSON whose highest recognizable risk floor is `legacy`.
- `invalid-receipt`: Valid UTF-8 JSON object (within 1 MiB) at the exact target path that fails strict schema validation while **affirmatively containing zero uncertain, legacy, or accepted markers** (`corrupt-invalid`).

### 7. Receipt Classification Precedence & Conservative Risk-Floor

1. **Unsafe storage** -> **BLOCKED (`T3_RECEIPT_UNSAFE`)**.
2. **Absent** (`ENOENT`) -> **`absent`**.
3. **Unparseable or malformed file** (streaming SHA-256 `digest` computed first; parse buffer capped at 1 MiB):
   - If oversized (> 1 MiB), invalid UTF-8, truncated/invalid JSON, or non-object JSON: Arashi **cannot establish absence of higher-risk evidence** -> **`corrupt-uncertain`** (requires `--acknowledge reconciled-uncertain` + `--expected-digest` in non-interactive/JSON mode).
   - If valid UTF-8 JSON object within 1 MiB that fails strict receipt schema validation or path/intent binding -> evaluate **strict highest-risk conflict precedence** (never echoing raw values):
     1. Any uncertain marker (`native.phase === "submitting"`, `preparation.thread === "requesting"`, `preparation.project === "requesting"`, `status === "indeterminate"`, `dispatch.status === "indeterminate"`) -> **`corrupt-uncertain`** (requires `--acknowledge reconciled-uncertain`).
     2. Else any legacy marker (`version === 1`, `"bridgeVersion" in obj`, `adapterVersion === "1"`) -> **`legacy`** (requires `--acknowledge legacy-reconciled`).
     3. Else any accepted marker (`native.phase === "accepted"`, `preparation.thread === "confirmed"`, `status === "succeeded"`, `dispatch.status === "succeeded"`) -> **`accepted`** (requires `--acknowledge duplicate-risk`).
     4. Else (affirmatively no uncertain, legacy, or accepted markers) -> **`corrupt-invalid`** (requires `--acknowledge invalid-receipt`).
4. **Valid legacy receipt** (`version === 1` or `adapterVersion === "1"`) -> **`legacy`** (`--acknowledge legacy-reconciled`).
5. **Valid accepted protocol 2 receipt** -> **`accepted`** (`--acknowledge duplicate-risk`).
6. **Valid submitting protocol 2 receipt**:
   - With `--t3-reconcile` proving `message-confirmed` (after verified session cleanup) -> **`accepted-reconciled`** (`--acknowledge duplicate-risk`).
   - Otherwise -> **`submitting-uncertain`** (`--acknowledge reconciled-uncertain`).
7. **Valid project-requesting protocol 2 receipt**:
   - With `--t3-reconcile` proving `project-confirmed` (after verified session cleanup) **AND** affirmative `checkoutMatches === true` **AND** affirmative `branchMatches === true` -> **`definite-pre-dispatch`** (standard-eligible).
   - Otherwise -> **`project-requesting-uncertain`** (`--acknowledge reconciled-uncertain`).
8. **Valid pre-dispatch receipt with unverified/changed checkout or branch** (`checkoutMatches !== true` OR `branchMatches !== true`) -> **`unverified-checkout-or-branch`** (`--acknowledge reconciled-uncertain`).
9. **Valid definite pre-dispatch failure** (`phase === "preparing"`, `preparation.project !== "requesting"`, `preparation.thread === "not-attempted"`, `checkoutMatches === true`, `branchMatches === true`) -> **`definite-pre-dispatch`** (standard-eligible; `requiredAcknowledge: null`).

### 8. Strict Validation Precedence, Closed JSON Schemas, & Post-Mutation Accounting

**Exact evaluation precedence for `aw t3 reset`:**

| Step | Condition | Dry-run (`-n`) | Dry-run Exit | Execution | Exec Exit |
| --- | --- | --- | --- | --- | --- |
| 1 | Invalid/missing options, repeated target selectors or single-valued options, positional args, invalid `--intent`/`--acknowledge`/`--expected-*`, `--t3-reconcile` with `--lock`, `--t3-cli`/`--t3-base-dir` without `--t3-reconcile`, `--expected-lock-id` without `--lock` | Error `INVALID_OPTIONS` | `2` | Error `INVALID_OPTIONS` | `2` |
| 2 | Invalid `--path` checkout, unsafe storage/UID/reparse-point, corrupt `.coord`, unsupported kernel lock or cross-mount staging/coord | Error (`T3_WORKSPACE_UNVERIFIED` / `T3_RECEIPT_UNSAFE` / `T3_LOCK_UNSUPPORTED`) | `1` | Same error | `1` |
| 3 | `--expected-digest` or `--expected-lock-id` supplied and target is absent or mismatches observed target | Error `T3_RESET_STATE_CHANGED` | `1` | Error `T3_RESET_STATE_CHANGED` | `1` |
| 4 | Target is `--lock` and `kernelLockHeld === true` (even if `.json.lock` is absent) | `ok: true`, `eligible: false`, `action: "blocked"`, `blocker: "T3_LOCK_OWNER_LIVE"`, `changed: false` | `0` | Error `T3_LOCK_OWNER_LIVE` | `1` |
| 5 | Target absent **without** expected pins (and `kernelLockHeld === false` for `--lock`) | `ok: true`, `action: "noop-absent"`, `changed: false` | `0` | `ok: true`, `action: "noop-absent"`, `changed: false` (no `-y` needed) | `0` |
| 6 | `--t3-reconcile` session/read/cleanup failure (receipt targets) | Error (`T3_AUTH_CLEANUP_FAILED`, etc.) | `1` | Error before prompt or mutation | `1` |
| 7 | Blocker (`T3_LOCK_OWNER_LIVE` for `--lock` via Layer 2 live PID; `T3_HANDOFF_LOCKED` for receipt target when Layer 1 held or Layer 2 `.json.lock` exists) | `ok: true`, `eligible: false`, `action: "blocked"`, `blocker`, `changed: false` | `0` | Error (`T3_LOCK_OWNER_LIVE` / `T3_HANDOFF_LOCKED`) | `1` |
| 8 | Unexpected `--acknowledge` supplied for a standard-eligible target (`requiredAcknowledge === null`) | Error `INVALID_OPTIONS` | `2` | Error `INVALID_OPTIONS` | `2` |
| 9 | Missing or mismatched `--acknowledge` for an elevated target | `ok: true`, `eligible: true`, `readyToApply: false`, `requiredAcknowledge`, `action: "would-clear"`, `changed: false` | `0` | Error `T3_RESET_ACKNOWLEDGE_REQUIRED` | `2` |
| 10 | Non-interactive / `--json` elevated target missing `--expected-digest` | `ok: true`, `eligible: true`, `readyToApply: false`, `requiresExpectedDigest: true`, `action: "would-clear"`, `changed: false` | `0` | Error `T3_RESET_DIGEST_REQUIRED` | `2` |
| 11 | Non-interactive / `--json` missing `-y/--yes` (for eligible non-absent target) | `ok: true`, `action: "would-clear"`, `changed: false` | `0` | Error `T3_RESET_CONFIRMATION_REQUIRED` | `2` |
| 12 | Interactive TTY prompt (when `-y` omitted) declined/cancelled | Skipped | `0` | Error `T3_RESET_CANCELLED`, `changed: false` | `2` |
| 13 | Acquire Layer 1 (+ Layer 2 `command: "reset"` for receipts), re-verify inside reset's own held lock (ignoring own lockId) that `(dev, ino)`, `digest`, `lockId`, `checkoutMatches`, `branchMatches`, and classification are unchanged -> increment & `fsync` `.coord` `generation` (for receipt resets, before `unlink` so a generation write failure aborts with zero receipt deletion and any committed deletion is already ABA-protected) -> `unlink` -> `fsync(dir)` -> release locks | Skipped | `0` | `ok: true`, `action: "cleared"`, `changed: true`, `mutationOutcome: "committed"` | `0` |

**Closed JSON payload schemas for `aw t3 reset --json` (`command: "t3 reset"`, `schemaVersion: 1`):**

Success `data`:

```ts
{
  dryRun: boolean;
  workspace: string; // canonical checkout path
  target: {
    kind: "lock" | "create" | "intent";
    intentId: string | null; // non-null only when kind === "intent"
    path: string;
  };
  classification:
    | "absent"
    | "owner-live" | "owner-dead" | "foreign-host" | "legacy-empty" | "unreadable" | "owner-unverified"
    | "definite-pre-dispatch" | "accepted" | "accepted-reconciled"
    | "submitting-uncertain" | "project-requesting-uncertain" | "unverified-checkout-or-branch"
    | "legacy" | "corrupt-uncertain" | "corrupt-invalid";
  digest: string | null; // 64-hex SHA-256 or null
  eligible: boolean;
  readyToApply: boolean;
  blocker: null | "T3_LOCK_OWNER_LIVE" | "T3_HANDOFF_LOCKED";
  requiredAcknowledge:
    | null
    | "no-live-owner"
    | "duplicate-risk"
    | "reconciled-uncertain"
    | "legacy-reconciled"
    | "invalid-receipt";
  acknowledged: null | "no-live-owner" | "duplicate-risk" | "reconciled-uncertain" | "legacy-reconciled" | "invalid-receipt";
  requiresExpectedDigest: boolean;
  reconciliation: { checked: boolean; evidence: "not-checked" | "project-confirmed" | "message-confirmed" | "unverified" };
  action: "would-clear" | "cleared" | "noop-absent" | "blocked";
  mutationOutcome: "unchanged" | "committed" | "indeterminate";
  changed: boolean | null; // true iff committed, false iff unchanged, null iff indeterminate
  cleanup: {
    coordLockReleased: boolean | null;
    visibleLockReleased: boolean | null;
    dirSynced: boolean | null;
    sessionCleaned: boolean | null;
  };
  lock: null | {
    state: "absent" | "owner-live" | "owner-dead" | "foreign-host" | "legacy-empty" | "unreadable" | "owner-unverified";
    kernelLockHeld: boolean;
    digest: string | null;
    pidRecycled: boolean;
    owner: null | {
      version: 1;
      lockId: string;
      pid: number;
      processStartTimePresent: boolean;
      sameHost: boolean;
      sameBoot: boolean | null;
      hostId: string;
      command: "create" | "switch" | "reset";
      intentId: string | null;
      checkoutHash: string;
      createdAt: string;
    };
  };
  receipt: null | {
    intent: string | null;
    branch: string;
    status: string;
    phase: "preparing" | "submitting" | "accepted" | "legacy";
    branchMatches: boolean;
    checkoutMatches: boolean | null;
    environmentId: string | null;
    projectId: string | null;
    threadId: string | null;
    messageId: string | null;
  };
  survivingReceipts: null | Array<{
    intent: string | null;
    branch: string;
    phase: "preparing" | "submitting" | "accepted" | "legacy";
    status: string;
    digest: string;
  }>;
}
```

Error `error.details` (closed additive fields):

```ts
{
  classification?: string;
  requiredAcknowledge?: string | null;
  providedAcknowledge?: string | null;
  digest?: string | null;
  blocker?: null | "T3_LOCK_OWNER_LIVE" | "T3_HANDOFF_LOCKED";
  retainedResetLockPath?: string | null;
  mutationOutcome: "unchanged" | "committed" | "indeterminate";
  changed: boolean | null;
  cleanup: {
    coordLockReleased: boolean | null;
    visibleLockReleased: boolean | null;
    dirSynced: boolean | null;
    sessionCleaned: boolean | null;
  };
}
```

**Exact post-mutation & pre-unlink failure accounting:**

- **Before `unlink(targetPath)`**: any failure sets `mutationOutcome: "unchanged"` and `changed: false`. Lock cleanup flags reflect actual state: `cleanup.coordLockReleased` and `cleanup.visibleLockReleased` are `null` when that lock was never acquired, `true` when acquired and released cleanly, and `false` **only** when releasing an acquired lock failed. Only when an acquired reset Layer 2 lock fails to release (`cleanup.visibleLockReleased === false`) is `retainedResetLockPath` set to that lock path (otherwise `null`), paired with guidance to clear the dead reset lock via `aw t3 reset --path ROOT --lock`.
- **If `unlink(targetPath)` throws**: re-probe `targetPath` via `lstat(targetPath, { bigint: true })` + `O_RDONLY | O_NOFOLLOW | O_CLOEXEC` + streaming `digest`:
  - `ENOENT` -> `mutationOutcome: "committed"`, `changed: true`.
  - Present AND exact `(dev, ino)` AND `digest` STILL match pre-unlink target -> `mutationOutcome: "unchanged"`, `changed: false`.
  - Present with a **different** `(dev, ino)` or `digest`, OR probe itself fails -> `mutationOutcome: "indeterminate"`, `changed: null`.
- **After `unlink(targetPath)` succeeds**: `mutationOutcome: "committed"`, `changed: true`.
  - Any subsequent failure in `fsync(dir)` or Layer 2 / Layer 1 lock release returns a nonzero error (`T3_LOCK_CLEANUP_FAILED` / `T3_RESET_CLEANUP_FAILED`) with `error.details.changed: true`, `error.details.mutationOutcome: "committed"`, and exact `cleanup` flags (while `.coord` `generation` was already durably incremented before `unlink`).
  - After a committed `--lock` reset, if inspecting `survivingReceipts` encounters a corrupt sibling receipt, do **not** fail the committed lock removal: return `ok: true`, `changed: true`, `mutationOutcome: "committed"`, `survivingReceipts: null`, and append a structured warning (`code: "T3_SURVIVING_RECEIPTS_UNREADABLE"`, zero raw bytes).

### 9. Inspection (`aw doctor --t3-handoffs`) Public Schema & Non-Disclosure

- Preserve all existing fields (`workspace`, `lockPath`, `locked`, `receipts`), keep `locked: true` and receipt `action: "preserve-lock"` whenever any lock exists (including `owner-dead` or `kernelLockHeld === true`), and keep screened `T3_INSPECTION_FAILED` error handling.
- Additive `lock` object uses the exact allowlisted schema above (plus `reset: { eligible, requiredAcknowledge, suggestedCommand }`), never exposing raw `processStartTime` or raw unreadable bytes; per-receipt additive `digest` and `reset: { eligible, classification, requiredAcknowledge, blockedByLock }`.

## Risks / Trade-offs

- **Filesystems without kernel locking or same-device hard-link support:** Fails closed with `T3_LOCK_UNSUPPORTED` rather than silently downgrading to racy lockfiles.
- **Mixed-version coexistence with Arashi `<= v1.45.1`:** Active locks still exclude via Layer 2 `EEXIST`, and 0-byte locks require `--acknowledge no-live-owner`, but receipt resets require mixed-version quiescence because older binaries do not check Layer 1 or checkout `generation` across preflight.
- **Configured create receipts created before checkout-identity capture (`checkoutMatches === null`):** Treated as elevated (`unverified-checkout-or-branch`, requiring `--acknowledge reconciled-uncertain`) until future create receipts persist checkout identity.

## Validation Scope

Future implementation tests in `repos/arashi` must cover:

- **Three-process real-OS concurrency tests**: owner A releasing, contender B acquiring, and reset/contender C racing at every boundary, proving mutual exclusion never breaks and Layer 1 releases immediately on `SIGKILL` and is not inherited by spawned child processes (`O_CLOEXEC` / `bInheritHandle = FALSE`).
- **Concurrent-reset & ABA tests**: (a) both configured and standalone `create` (existing and nonexistent destinations) and `switch` abort with `T3_RECEIPT_CHANGED_CONCURRENTLY` when `aw t3 reset` deletes a receipt during preflight; (b) absent-to-absent ABA interleaving (A & B both observe absent -> A dispatches -> reset clears A -> B acquires lock -> `generation` mismatch aborts B with zero dispatch).
- **Cross-platform numeric process identity & liveness matrix**: macOS `TZ` invariance and incomparable unit-tag fallback (`owner-unverified`), Windows explicit `$env:ARASHI_T3_TARGET_PID` (never `$pid`) and no sampled boot-time drift, Linux immutable `boot_id` reboot proof + PID-namespace divergence (`foreign-host`), PID recycling (`pidRecycled: true`), `EPERM` (`owner-unverified`), non-creating read-only probe when `.coord` is absent, and `kernelLockHeld: true` with absent `.json.lock` (`owner-live`).
- **Disclosure & malformed-input tests**: raw lock canaries, malformed-but-schema-shaped lock metadata (canary in `processStartTime`, `createdAt`, extra fields), truncated/invalid-UTF-8/oversized receipts (`corrupt-uncertain` -> `reconciled-uncertain`), and conflicting markers in malformed receipt JSON objects.
- **Full `aw t3 reset` CLI & JSON matrix**: every row of the 13-step precedence table, combined `-j --json` / `-n --dry-run` / `-y --yes`, failed `unlink` identity check (`unchanged` vs `committed` vs `indeterminate` with `changed: null`), pre-unlink reset-lock cleanup failure (`retainedResetLockPath`), post-unlink cleanup failure (`mutationOutcome: "committed"`), corrupt sibling warning after `--lock` reset, and verified `--t3-reconcile` session cleanup before mutation.
- **Windows CI coverage**: explicitly enable the new cross-platform lock/inspection/reset suites on Windows CI (addressing the current `*t3*.test.ts` exclusion in `repos/arashi/scripts/test/run-tests.ts`) before claiming Windows validation.
