## MODIFIED Requirements

### Requirement: Configure post-create launch with one canonical choice

The system SHALL expose `launch` as the single canonical post-create launch choice in `defaults.create` and every supported `defaults.editors.<host>.create` scope, SHALL accept `none`, `auto`, `sesh`, `herdr`, and `rex`, and SHALL NOT advertise create-specific `launchMode` or `launch_mode` in generated schema, maintained examples, generated agent-readable exports, or skill guidance. `switch` SHALL remain an independent boolean, an absent `launch` SHALL preserve built-in no-launch behavior, and every launch mode other than `none` SHALL select the newly created primary worktree for post-create handling.

#### Scenario: Disabled launch is configured

- **WHEN** the matching create-default scope sets `launch` to `none`
- **THEN** Arashi does not launch a terminal, session, or editor context after successful creation
- **AND** still applies an independently configured or explicitly requested switch

#### Scenario: Automatic launch is configured

- **WHEN** the matching create-default scope sets `launch` to `auto`
- **THEN** Arashi uses the existing shared automatic launcher after successful creation
- **AND** selects the newly created primary worktree for post-create handling

#### Scenario: Explicit sesh launch is configured

- **WHEN** the matching create-default scope sets `launch` to `sesh`
- **THEN** Arashi invokes the existing sesh post-create behavior regardless of automatic context detection
- **AND** selects the newly created primary worktree for post-create handling

#### Scenario: Explicit Herdr launch is configured

- **WHEN** the matching create-default scope sets `launch` to `herdr`
- **THEN** Arashi invokes the existing Herdr post-create behavior regardless of whether the invocation began in a Herdr-managed pane
- **AND** selects the newly created primary worktree for post-create handling

#### Scenario: Explicit Rex launch is configured

- **WHEN** the matching create-default scope sets `launch` to `rex` and the user supplies no override
- **THEN** Arashi verifies the invoking Rex app before mutation and opens only the primary worktree in a fresh Rex session after successful creation

#### Scenario: Launch choice is absent

- **WHEN** the matching terminal or editor-hosted create-default scope omits `launch`
- **THEN** Arashi preserves built-in no-launch behavior unless an explicit CLI launch flag is present

#### Scenario: Launch implies switch despite switch opt-out

- **WHEN** resolved launch is `auto`, `sesh`, `herdr`, or `rex` and configured or explicit switch behavior is disabled
- **THEN** Arashi still selects the newly created primary worktree and performs the resolved launch

#### Scenario: Switch remains independent when launch is disabled

- **WHEN** resolved launch is `none` and configured or explicit switch behavior is enabled
- **THEN** Arashi performs post-create switch handling without launching a context

#### Scenario: Explicit launcher overrides configuration and generic launch flags

- **WHEN** the user passes `--sesh`, `--herdr`, or `--rex` and matching create defaults select another launch mode, `--launch` is also present, or `--no-launch` is also present
- **THEN** the explicit launcher selects and implies launch for that invocation

#### Scenario: Explicit automatic launch overrides configuration

- **WHEN** the user passes `--launch` without an explicit launcher and matching create defaults select `none`, `sesh`, `herdr`, or `rex`
- **THEN** Arashi uses automatic launch for that invocation

#### Scenario: Launch opt-out suppresses configured launch

- **WHEN** matching create defaults select `auto`, `sesh`, `herdr`, or `rex` and the user passes `--no-launch` without an explicit launcher or `--tab`
- **THEN** Arashi resolves launch to `none` for that invocation

#### Scenario: Explicit create launchers conflict

- **WHEN** the user combines two or more of `--tmux`, `--sesh`, `--herdr`, and `--rex`
- **THEN** Arashi rejects the invocation before repository discovery, worktree creation, hooks, launch, or other workspace mutation
- **AND** instructs the user to choose exactly one launcher

#### Scenario: Terminal invocation uses only generic create defaults

- **WHEN** a terminal invocation has generic and editor-scoped create defaults
- **THEN** Arashi resolves `switch` and canonical `launch` only from `defaults.create`

#### Scenario: Editor-hosted invocation uses only its matching scope

- **WHEN** a supported editor-hosted invocation has generic and multiple editor-scoped create defaults
- **THEN** Arashi resolves `switch` and canonical `launch` only from `defaults.editors.<matching-host>.create`
- **AND** does not fall back to generic or another host's defaults when the matching scope is absent

#### Scenario: Canonical create schema is generated

- **WHEN** Arashi generates its configuration schema
- **THEN** `CreateCommandDefaults.launch` enumerates `none`, `auto`, `sesh`, `herdr`, and `rex`
- **AND** `CreateCommandDefaults.switch` remains boolean
- **AND** create-specific `launchMode` and `launch_mode` are not canonical schema properties

#### Scenario: Unsupported canonical create default is rejected

- **WHEN** any terminal or supported editor create-default scope contains an unsupported `launch` value or a non-boolean `switch` value
- **THEN** Arashi rejects configuration with a scope-qualified actionable error before repository discovery, worktree creation, hooks, launch, or other workspace mutation

#### Scenario: User-facing create contracts agree

- **WHEN** Arashi publishes the simplified create launch model
- **THEN** CLI help and diagnostics, maintained CLI documentation, semantic command contracts, canonical documentation, generated agent-readable exports, and the Arashi skill package use the same launch vocabulary and migration rules
- **AND** none of those canonical surfaces instruct users to compose create `launch` with create-specific `launchMode`
