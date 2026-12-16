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

Arashi SHALL persist a private, credential-free receipt before native dispatch. Create receipts identify the exact canonical parent checkout. Switch receipts identify the exact selected checkout and a local intent ID supplied by `--t3-intent`, which defaults to `default`. Arashi SHALL reconcile saved identifiers on retry and SHALL NOT resubmit an accepted or potentially submitted task.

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

Before sending `project.create`, Arashi SHALL persist the client-generated project ID, exact checkout, environment ID and pending project mutation in the private receipt. Before sending `orchestration.launchThread`, Arashi SHALL persist the confirmed project ID, thread ID, message ID and submission marker. If either save fails, Arashi SHALL NOT send the corresponding request. Retries SHALL reconcile these identifiers. An uncertain submission SHALL only confirm acceptance, never blindly repeat it. Bridge-era and protocol 1 receipts SHALL block redispatch of the same task until manually reconciled. Cleanup and receipt failure SHALL retain proven remote success.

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
Doctor SHALL inspect only the selected checkout and SHALL keep authenticated evidence reads separate from dispatch and readiness.
#### Scenario: Uncertain submission
- **WHEN** a submitting receipt lacks exact user message evidence
- **THEN** inspection preserves uncertainty and sends no task
#### Scenario: Locked checkout
- **WHEN** a lock exists
- **THEN** report it without removal or retry authorization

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
