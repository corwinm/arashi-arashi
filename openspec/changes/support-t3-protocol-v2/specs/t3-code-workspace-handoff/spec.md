## MODIFIED Requirements

### Requirement: Dispatch to the exact created parent checkout

After successful coordinated creation and required setup, Arashi SHALL dispatch through official interfaces with the exact created parent worktree as folder workspace, the current checkout, no UI opening, the validated prompt, and the effective permission mode. It SHALL NOT dispatch when creation fails or ask T3 to create another worktree.

#### Scenario: Coordinated workspace handoff succeeds

- **WHEN** all selected parent and child worktrees are successfully prepared
- **THEN** Arashi uses the exact canonical parent path as project workspaceRoot
- **AND** selects the root workspace strategy, opens no UI, submits the validated task and verifies a null thread worktree path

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

### Requirement: Reconcile native partial success and retain legacy receipt protection

Native receipts SHALL persist known environment/project/thread/message identifiers before requests and a submission marker before task dispatch. Retries SHALL reconcile these identifiers. An uncertain submission SHALL only confirm acceptance, never blindly repeat it. Bridge-era and protocol 1 receipts SHALL block redispatch of the same task until manually reconciled. Cleanup and receipt failure SHALL retain proven remote success.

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
