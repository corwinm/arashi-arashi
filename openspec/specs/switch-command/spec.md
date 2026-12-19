# switch-command Specification

## Purpose

Define how `arashi switch` discovers and selects worktrees, resolves parent-shell or launcher behavior, and preserves deterministic launch semantics across configured and standalone repositories.
## Requirements
### Requirement: Discover switchable worktree targets

The system SHALL discover existing git worktrees associated with the current Arashi workspace and expose each target with its branch reference and absolute worktree path.

#### Scenario: Worktrees are available

- **WHEN** the user runs `arashi switch`
- **THEN** the system returns one candidate per discoverable worktree with branch and path metadata

#### Scenario: No worktrees are available

- **WHEN** the user runs `arashi switch` in a workspace with no switchable worktrees
- **THEN** the system exits with an error explaining that no switch targets were found

### Requirement: Filter and select a switch target

The system SHALL support selecting a target by optional filter text, SHALL support exact worktree-path selection when the caller declares path mode, and SHALL require explicit disambiguation when multiple candidates remain.

#### Scenario: Filter resolves to a single target

- **WHEN** the user runs `arashi switch <filter>` and exactly one candidate matches branch or path
- **THEN** the system selects that candidate without additional prompts

#### Scenario: Multiple matches in interactive terminal

- **WHEN** the user runs `arashi switch <filter>` in an interactive terminal and multiple candidates match
- **THEN** the system prompts the user to choose exactly one target

#### Scenario: Multiple matches in non-interactive terminal

- **WHEN** the user runs `arashi switch <filter>` in a non-interactive terminal and multiple candidates match
- **THEN** the system exits with an error instructing the user to provide a more specific filter

#### Scenario: Exact path resolves selected worktree

- **WHEN** the user runs `arashi switch --path <worktree-path>` and exactly one candidate has that normalized absolute worktree path
- **THEN** the system selects that candidate without applying fuzzy branch or substring matching

#### Scenario: Exact path does not match a worktree

- **WHEN** the user runs `arashi switch --path <worktree-path>` and no candidate has that normalized absolute worktree path
- **THEN** the system exits with an error explaining that no worktree exists at the requested path

### Requirement: Open a new terminal context at the selected worktree

The system SHALL resolve switch behavior for the selected worktree using explicit CLI flags, one configured switch mode, strict managed-context evidence, and shell-integration availability, and SHALL either launch a new terminal or editor context or request a parent-shell directory change for the selected worktree. Explicit CLI behavior SHALL take precedence over configured modes; configured non-auto modes SHALL take precedence over automatic context detection. In this capability, automatic launch behavior applies whenever resolution reaches the shared launcher without an explicit or configured launcher target, including absent or `launch` mode, contextual `auto` after managed-context detection or unavailable shell integration, `--no-cd`, configured `cd` fallback when shell integration is unavailable, and configured-launcher opt-out.

#### Scenario: Switch applies configured launch default

- **WHEN** the user runs `arashi switch` and `defaults.switch.mode` is `launch`
- **THEN** the command uses automatic terminal or editor launch behavior for the selected worktree without preferring `cd`

#### Scenario: Explicit IDE flag overrides switch default

- **WHEN** any switch mode is configured and the user passes one of `--vscode`, `--cursor`, or `--kiro`
- **THEN** the command launches the selected IDE for that invocation instead of the configured default

#### Scenario: User requests parent-shell directory switching

- **WHEN** the user runs `arashi switch --cd` and shell integration is active for the invocation
- **THEN** the command requests a parent-shell directory change for the selected worktree instead of opening a new terminal or editor context

#### Scenario: Auto mode prefers detected tmux

- **WHEN** switch mode is `auto`, active tmux evidence is present, and shell integration is active
- **THEN** Arashi uses the existing automatic tmux launch behavior instead of emitting a directory-change directive

#### Scenario: Auto mode prefers detected Herdr

- **WHEN** switch mode is `auto`, `HERDR_ENV` normalizes to the exact value `1`, no higher-precedence tmux context is active, and shell integration is active
- **THEN** Arashi uses the existing automatic Herdr launch behavior instead of emitting a directory-change directive

#### Scenario: Auto mode prefers detected cmux

- **WHEN** switch mode is `auto`, a non-empty `CMUX_WORKSPACE_ID` or `CMUX_SURFACE_ID` is present, no higher-precedence managed context is active, and shell integration is active
- **THEN** Arashi uses the existing automatic cmux launch behavior instead of emitting a directory-change directive

#### Scenario: Auto mode prefers detected integrated IDE

- **WHEN** switch mode is `auto`, validated Cursor, Kiro, or VS Code terminal evidence is present, no higher-precedence managed context is active, and shell integration is active
- **THEN** Arashi attempts the existing matching IDE launch behavior instead of emitting a directory-change directive

#### Scenario: Auto-detected IDE binary is unavailable

- **WHEN** switch mode is `auto`, a supported integrated IDE context is strictly detected, and its optional CLI is unavailable
- **THEN** Arashi continues through the existing terminal-application and platform launch fallback chain
- **AND** does not emit a parent-shell directory-change directive

#### Scenario: Auto mode ignores weak managed-context signals

- **WHEN** switch mode is `auto` and the environment contains only weak or invalid signals such as `CMUX_SOCKET_PATH` alone, a non-`1` Herdr value, or unsupported IDE text
- **THEN** Arashi does not classify those signals as an active managed context

#### Scenario: Auto mode falls back to directory switching

- **WHEN** switch mode is `auto`, no managed context is strictly detected, and shell integration is active
- **THEN** the command requests a parent-shell directory change for the selected worktree

#### Scenario: Auto mode falls back to platform launch

- **WHEN** switch mode is `auto`, no managed context is strictly detected, and shell integration is inactive
- **THEN** the command uses existing terminal-application and generic platform launch fallback behavior
- **AND** does not silently do nothing

#### Scenario: Auto platform fallback fails

- **WHEN** switch mode is `auto`, no managed context or shell integration is available, and the terminal or platform fallback cannot be executed
- **THEN** Arashi exits with an actionable launch error that identifies the selected worktree and attempted fallback or gives platform-appropriate launch guidance
- **AND** does not report a successful switch

#### Scenario: Selected managed launcher execution fails

- **WHEN** switch mode is `auto` and the selected tmux, Herdr, or cmux contract fails validation or execution, or an auto-detected IDE CLI is available but its launch process fails
- **THEN** Arashi reports the existing actionable launch failure
- **AND** does not fall through to parent-shell `cd` or another launcher

#### Scenario: User disables directory switching for one invocation

- **WHEN** the user runs `arashi switch --no-cd` and switch behavior would otherwise resolve to `cd` or contextual `auto`
- **THEN** the command skips directory switching for that invocation and uses launch behavior instead

#### Scenario: No-cd preserves a configured explicit launcher

- **WHEN** `defaults.switch.mode` is `sesh` or `herdr` and the user passes `--no-cd` without `--no-default-launch`
- **THEN** Arashi retains and invokes the matching configured explicit launcher

#### Scenario: Requested directory switching is unavailable

- **WHEN** the user runs `arashi switch --cd` but shell integration is not active
- **THEN** the command does not fail solely because directory switching is unavailable, does not launch an alternate terminal or editor context for that invocation, and shows an actionable warning explaining how to enable shell integration or rerun through the wrapper

#### Scenario: Configured cd mode is unavailable

- **WHEN** `defaults.switch.mode` is `cd` but shell integration is not active
- **THEN** the command shows an actionable warning and follows normal automatic launch resolution for the selected worktree

#### Scenario: Configured explicit launcher is opted out

- **WHEN** `defaults.switch.mode` is `sesh` or `herdr` and the user passes `--no-default-launch` without an explicit launcher flag
- **THEN** Arashi bypasses the configured launcher and uses automatic launch resolution

#### Scenario: Default-launch opt-out does not erase behavior modes

- **WHEN** `defaults.switch.mode` is `auto`, `cd`, or `launch` and the user passes `--no-default-launch`
- **THEN** Arashi preserves that configured behavior mode

#### Scenario: Conflicting launch overrides are provided

- **WHEN** the user passes more than one explicit IDE or supported launcher flag in a single invocation
- **THEN** the system exits with an error instructing the user to choose exactly one launch override

#### Scenario: Parent-shell switching conflicts with every explicit launcher

- **WHEN** the user combines `--cd` with `--sesh`, `--herdr`, `--vscode`, `--cursor`, or `--kiro`
- **THEN** Arashi rejects the conflicting switch behavior before target launch or directory switching
- **AND** instructs the user to choose either parent-shell switching or one explicit launcher

### Requirement: Launch supported IDE targets explicitly

The system SHALL provide explicit CLI flags for supported IDE launchers, SHALL resolve each supported flag to an executable target for the selected worktree, and SHALL preserve the requested IDE as authoritative without falling back to another IDE or terminal. The system SHALL prefer the canonical launcher command discovered through PATH. On macOS, when that command is unavailable, the system SHALL resolve verified official bundled launchers from supported system or per-user application locations before reporting that the requested IDE is unavailable.

#### Scenario: Launch VS Code explicitly

- **WHEN** the user runs `arashi switch --vscode`
- **THEN** the system opens the selected worktree in VS Code

#### Scenario: Launch Cursor explicitly

- **WHEN** the user runs `arashi switch --cursor`
- **THEN** the system opens the selected worktree in Cursor

#### Scenario: Launch Kiro explicitly

- **WHEN** the user runs `arashi switch --kiro`
- **THEN** the system opens the selected worktree in Kiro

#### Scenario: PATH launcher takes precedence

- **WHEN** the requested IDE's canonical launcher command is available through PATH and a supported macOS app-bundle launcher also exists
- **THEN** the system invokes the PATH launcher for the selected worktree
- **AND** it does not invoke the app-bundle launcher

#### Scenario: macOS system application bundle supplies the launcher

- **WHEN** the user explicitly requests an IDE on macOS
- **AND** its canonical launcher command is unavailable through PATH
- **AND** a verified official bundled launcher exists in the supported system Applications location
- **THEN** the system invokes that absolute bundled launcher with the selected worktree as one argv element

#### Scenario: macOS user application bundle supplies the launcher

- **WHEN** the user explicitly requests an IDE on macOS
- **AND** its canonical launcher command is unavailable through PATH
- **AND** a verified official bundled launcher exists beneath the current user's Applications directory
- **THEN** the system invokes that absolute bundled launcher with the selected worktree as one argv element

#### Scenario: Explicit IDE launcher is unavailable

- **WHEN** the user requests an explicit IDE launch flag
- **AND** neither its canonical PATH command nor a verified supported platform launcher target is available
- **THEN** the system exits with an actionable error identifying the missing launcher
- **AND** it does not launch another IDE or terminal

#### Scenario: Resolved explicit IDE launcher fails

- **WHEN** the system resolves the requested IDE to a PATH or bundled launcher target
- **AND** that launcher exits unsuccessfully
- **THEN** the system reports the launch failure for the resolved target
- **AND** it does not try another bundle candidate, IDE, or terminal

### Requirement: Support tmux sesh mode

The system SHALL provide a `--sesh` flag that uses sesh-based switching when running in tmux and SHALL validate prerequisites before attempting the switch.

#### Scenario: sesh mode succeeds in tmux

- **WHEN** the user runs `arashi switch --sesh` inside tmux and `sesh` is available
- **THEN** the system launches or switches to the selected worktree using sesh integration

#### Scenario: sesh mode requested outside tmux

- **WHEN** the user runs `arashi switch --sesh` outside both tmux and Rex
- **THEN** the system exits non-zero and explains that sesh requires tmux or a live local Rex pane

#### Scenario: sesh binary is unavailable

- **WHEN** the user runs `arashi switch --sesh` in tmux but `sesh` is not found
- **THEN** the system exits with an error indicating sesh is required and suggesting standard switch mode

### Requirement: Preserve existing explicit sesh behavior when directory switching is available

The system SHALL keep explicit sesh mode available even when shell integration is installed or switch defaults prefer directory switching.

#### Scenario: Explicit sesh mode bypasses directory switching

- **WHEN** the user runs `arashi switch --sesh` in an invocation where shell integration is active
- **THEN** the system uses sesh-based switching rules instead of emitting a directory-change directive

### Requirement: Prefer the active IDE when switching from a supported IDE environment

The system SHALL detect supported IDE environments and SHALL prefer the matching IDE launcher when automatic launch behavior applies and the user does not provide an explicit or configured launcher override. Configured `sesh` and `herdr` modes, plus configured `cd` while shell integration is available, SHALL remain authoritative over automatic IDE detection.

#### Scenario: Cursor environment prefers Cursor launcher

- **WHEN** automatic launch behavior applies, the user runs `arashi switch` from a Cursor-integrated environment, and no explicit or configured launcher is selected
- **THEN** the system opens the selected worktree in Cursor when the Cursor launcher is available

#### Scenario: Kiro environment prefers Kiro launcher

- **WHEN** automatic launch behavior applies, the user runs `arashi switch` from a Kiro-integrated environment, and no explicit or configured launcher is selected
- **THEN** the system opens the selected worktree in Kiro when the Kiro launcher is available

#### Scenario: Configured cd is authoritative in an IDE terminal

- **WHEN** `defaults.switch.mode` is `cd`, shell integration is active, and a supported IDE environment is detected
- **THEN** Arashi requests the configured parent-shell directory change instead of automatically launching the IDE

#### Scenario: Unsupported environment uses existing fallback behavior

- **WHEN** automatic launch behavior applies and the user runs `arashi switch` from an environment that does not match a supported IDE
- **THEN** the system uses the existing non-IDE fallback launch behavior

### Requirement: Launch selected worktrees as cmux workspaces

The system SHALL detect a cmux-managed terminal from cmux-specific workspace or surface environment identifiers and, when automatic launch behavior applies, SHALL create and focus a cmux workspace rooted at the exact selected worktree before generic Ghostty fallback behavior can run. Configured `sesh` and `herdr` modes, plus configured `cd` while shell integration is available, SHALL remain authoritative over automatic cmux detection.

#### Scenario: Switch launches a cmux workspace

- **WHEN** automatic launch behavior applies and the user runs `arashi switch <target>` from a terminal with a non-empty `CMUX_WORKSPACE_ID` or `CMUX_SURFACE_ID`
- **THEN** Arashi creates a cmux workspace with the selected worktree's absolute path as its working directory
- **AND** the new cmux workspace is focused
- **AND** the switch result reports launch mode `cmux`

#### Scenario: Worktree path is passed without shell interpolation

- **WHEN** the selected cmux worktree path contains spaces, quotes, or shell-significant characters
- **THEN** Arashi passes the complete absolute path as a distinct process argument
- **AND** cmux receives that exact path as the requested working directory

#### Scenario: Ordinary Ghostty is not treated as cmux

- **WHEN** automatic launch behavior applies and the user runs `arashi switch` with `TERM_PROGRAM=ghostty` but without a non-empty cmux workspace or surface identifier
- **THEN** Arashi preserves the ordinary Ghostty launch behavior

#### Scenario: Socket path alone does not imply active cmux context

- **WHEN** automatic launch behavior applies and `CMUX_SOCKET_PATH` is set outside a cmux-managed terminal without a non-empty cmux workspace or surface identifier
- **THEN** Arashi does not automatically select cmux launch mode

#### Scenario: Configured cd is authoritative in cmux

- **WHEN** `defaults.switch.mode` is `cd`, shell integration is active, and cmux managed-terminal identifiers are present
- **THEN** Arashi requests the configured parent-shell directory change instead of automatically creating a cmux workspace

### Requirement: Validate cmux workspace creation before reporting success

The system SHALL use the supported structured cmux workspace-creation contract and SHALL report success only when the command exits successfully and returns a parseable non-empty workspace identifier or reference.

#### Scenario: Structured workspace creation succeeds

- **WHEN** cmux returns a successful JSON response containing a non-empty workspace identifier or reference
- **THEN** Arashi reports cmux launch success and includes the executed command in the launch result

#### Scenario: cmux CLI is unavailable

- **WHEN** Arashi detects a cmux-managed terminal but cannot execute the `cmux` CLI
- **THEN** Arashi exits with an actionable `LAUNCH_FAILED` error identifying the attempted command and selected worktree
- **AND** Arashi does not fall back to standalone Ghostty

#### Scenario: cmux socket access fails

- **WHEN** cmux rejects workspace creation because its socket is disabled, inaccessible, or disallows the caller
- **THEN** Arashi exits with an actionable `LAUNCH_FAILED` error that preserves useful cmux failure detail
- **AND** Arashi does not report a successful switch

#### Scenario: cmux returns malformed or incomplete output

- **WHEN** cmux exits successfully but stdout is not valid JSON or does not contain a non-empty workspace identifier or reference
- **THEN** Arashi exits with `LAUNCH_FAILED` and explains that the cmux response could not be validated
- **AND** Arashi does not silently use another launcher

### Requirement: Preserve explicit and nested terminal launch precedence

The system SHALL resolve explicit launcher overrides first, configured unified switch modes second, and automatic managed-context detection third. During automatic launch, active tmux SHALL retain precedence over Herdr, cmux, and integrated IDE detection; automatic cmux SHALL retain precedence over generic Ghostty behavior.

#### Scenario: Explicit IDE override wins in cmux

- **WHEN** a user in a cmux-managed terminal requests a supported explicit IDE launch flag
- **THEN** Arashi launches the requested IDE instead of creating a cmux workspace

#### Scenario: Explicit sesh retains highest terminal-session priority

- **WHEN** a user requests `--sesh` from a cmux-managed terminal with an active tmux session
- **THEN** Arashi follows the existing sesh validation and launch behavior

#### Scenario: Configured explicit launcher wins in nested contexts

- **WHEN** `defaults.switch.mode` is `sesh` or `herdr`, no explicit launcher is passed, and other managed-context signals are active
- **THEN** Arashi uses the configured explicit launcher instead of automatic context detection

#### Scenario: Nested tmux retains automatic tmux behavior

- **WHEN** automatic launch behavior applies, `TMUX` and cmux managed-terminal identifiers are both non-empty, and no explicit or configured launcher is selected
- **THEN** Arashi opens the selected worktree through the existing tmux launch behavior rather than creating a cmux workspace

### Requirement: Switch discovers implicit standalone targets

`arashi switch` SHALL discover and select worktrees belonging to the resolved standalone repository without requiring configured repository entries.

#### Scenario: Standalone worktrees are available

- **WHEN** a user runs switch in an implicit standalone workspace with linked worktrees
- **THEN** each target reports its branch and exact Git worktree path
- **AND** configured repository-name prefixes are not required for matching

#### Scenario: Invocation starts in linked worktree

- **WHEN** switch runs from a standalone linked worktree
- **THEN** target discovery uses the shared main repository worktree list
- **AND** existing launch, shell-integration, ambiguity, and explicit path behavior applies

#### Scenario: No standalone targets exist

- **WHEN** no switchable linked worktree exists
- **THEN** switch preserves its actionable no-target error without creating workspace state

### Requirement: Resolve repository source metadata for Herdr launch targets

The system SHALL use Git metadata to associate every switch target with either the absolute non-bare source/main checkout required by Herdr or an explicit unavailable-source state.

#### Scenario: Configured repository target is discovered

- **WHEN** Arashi discovers a worktree from a configured repository
- **THEN** Arashi resolves the repository's Git main worktree rather than copying its configured path
- **AND** the candidate includes the normalized absolute non-bare source checkout when one exists

#### Scenario: All-scope child target is augmented

- **WHEN** `arashi switch --all` derives a child worktree candidate from a coordinated parent worktree
- **THEN** Arashi resolves the child repository's Git main worktree independently of the coordinated linked child path

#### Scenario: Standalone target is discovered from a linked worktree

- **WHEN** switch runs in an implicit standalone linked worktree
- **THEN** each candidate uses the repository's shared main checkout as its source checkout path

#### Scenario: Repository source is bare

- **WHEN** the selected repository has no non-bare main checkout
- **THEN** the candidate records that Herdr source resolution is unavailable
- **AND** an attempted Herdr switch fails actionably before invoking Herdr or another launcher

#### Scenario: Main checkout is selected

- **WHEN** the selected target path is the repository's non-bare main checkout
- **THEN** Arashi uses that same absolute checkout for both Herdr `--cwd` and `--path`
- **AND** Herdr launch remains a supported operation

### Requirement: Launch selected worktrees as Herdr workspaces

The system SHALL open and focus selected existing worktrees through Herdr without asking Herdr to create or remove Git worktrees.

#### Scenario: Explicit Herdr launch succeeds outside a managed pane

- **WHEN** the user runs `arashi switch --herdr <target>` outside a Herdr-managed pane and the Herdr CLI can reach a running default session
- **THEN** Arashi invokes `herdr worktree open` for the selected existing worktree
- **AND** the switch result reports launch mode `herdr`

#### Scenario: Herdr is automatically detected

- **WHEN** the user runs `arashi switch <target>` in `auto` or `launch` mode without an explicit or configured launcher and `HERDR_ENV` normalizes to the exact value `1`
- **THEN** Arashi opens or focuses the selected worktree through Herdr before IDE or generic terminal fallback detection

#### Scenario: Similar environment values are not Herdr signals

- **WHEN** `HERDR_ENV` is absent, empty, or normalizes to a value other than the exact string `1`
- **THEN** Arashi does not automatically select Herdr launch mode

#### Scenario: Configured Herdr mode is used

- **WHEN** `defaults.switch.mode` is `herdr`
- **THEN** Arashi uses Herdr even when the invocation is outside a Herdr-managed pane

#### Scenario: Existing workspace is reused

- **WHEN** Herdr reports that the selected checkout is already open
- **THEN** Arashi treats the focused existing workspace as a successful `herdr` launch
- **AND** repeating the switch does not require creating a duplicate workspace
- **AND** Herdr reapplies Arashi's requested label to the reused workspace

### Requirement: Use the structured Herdr existing-worktree contract

The system SHALL invoke Herdr with the source checkout, selected worktree, generated label, focus request, and JSON response request as distinct process arguments and SHALL validate structured success before reporting launch completion.

#### Scenario: Herdr command receives repository provenance

- **WHEN** Arashi launches a selected worktree through Herdr
- **THEN** it invokes argv equivalent to `herdr worktree open --cwd <source-checkout> --path <worktree-path> --label <repo-name>: <branch-name> --focus --json`
- **AND** it does not invoke `herdr worktree create`, `herdr worktree remove`, or generic `herdr workspace create`

#### Scenario: Paths and label contain shell-significant characters

- **WHEN** the source path, worktree path, repository name, or branch name contains spaces, quotes, or shell-significant characters
- **THEN** Arashi passes each complete value as its own argv entry without shell interpolation

#### Scenario: Structured response confirms success

- **WHEN** Herdr exits successfully and returns valid JSON with `result.type` equal to `worktree_opened`, boolean `result.already_open`, and a non-empty `result.workspace.workspace_id`
- **THEN** Arashi reports a successful `herdr` launch and retains the executed command in the launch result

#### Scenario: Herdr CLI or server is unavailable

- **WHEN** Herdr cannot be executed or cannot reach its running server/socket
- **THEN** Arashi exits with an actionable `LAUNCH_FAILED` error identifying the attempted command and selected worktree
- **AND** Arashi does not fall back to another launcher

#### Scenario: Herdr returns malformed or incomplete output

- **WHEN** Herdr exits successfully but stdout is not valid JSON, has a different result discriminator, omits boolean `result.already_open`, or omits a non-empty `result.workspace.workspace_id`
- **THEN** Arashi exits with `LAUNCH_FAILED` explaining that the Herdr response could not be validated
- **AND** Arashi does not report a successful switch or silently select another launcher

### Requirement: Preserve deterministic Herdr launch precedence

The system SHALL resolve explicit launcher flags before configured unified switch mode, configured explicit launcher modes before automatic environment detection, and automatic Herdr detection before cmux, IDE, and generic terminal fallbacks while retaining existing automatic tmux precedence. Parent-shell `cd` SHALL be considered after strict managed-context detection only in contextual `auto` mode.

#### Scenario: Explicit Herdr overrides configured and automatic modes

- **WHEN** the user passes `--herdr` and another switch or launch mode would otherwise be selected from configuration or environment
- **THEN** Arashi uses Herdr for that invocation

#### Scenario: Configured Herdr overrides automatic tmux or terminal detection

- **WHEN** `defaults.switch.mode` is `herdr` and no explicit launcher is passed
- **THEN** Arashi uses Herdr regardless of automatic tmux, cmux, IDE, or terminal signals

#### Scenario: Automatic nested tmux retains existing behavior

- **WHEN** automatic launch applies, `TMUX` is active, and `HERDR_ENV=1` but no explicit or configured launcher is selected
- **THEN** Arashi uses the existing tmux launch behavior

#### Scenario: Automatic Herdr precedes cmux and IDE detection

- **WHEN** automatic launch applies and `HERDR_ENV=1` appears with cmux or integrated IDE signals and no explicit or configured launcher is selected
- **THEN** Arashi uses Herdr after determining that automatic tmux does not apply

#### Scenario: Conflicting explicit launcher flags are rejected

- **WHEN** the user combines `--herdr` with `--sesh` or any explicit IDE launcher flag
- **THEN** Arashi exits before launch with a deterministic error instructing the user to choose exactly one launcher

#### Scenario: Herdr conflicts with parent-shell switching

- **WHEN** the user combines `--herdr` with `--cd`
- **THEN** Arashi rejects the conflicting switch behavior before launch

#### Scenario: No-cd preserves configured Herdr

- **WHEN** `defaults.switch.mode` is `herdr` and the user passes `--no-cd`
- **THEN** Arashi performs Herdr launch behavior instead of emitting a directory-change directive

#### Scenario: Default-launch opt-out bypasses configured Herdr

- **WHEN** `defaults.switch.mode` is `herdr` and the user passes `--no-default-launch` without explicit `--herdr`
- **THEN** Arashi bypasses configured Herdr and uses automatic launch resolution

### Requirement: Preserve machine-readable switch restrictions

The system SHALL preserve the existing non-mutating restriction for `arashi switch --json` when Herdr support is added.

#### Scenario: JSON switch is combined with Herdr

- **WHEN** the user invokes `arashi switch --json --herdr`
- **THEN** Arashi returns the existing structured unsupported-mode error without launching Herdr or another target

### Requirement: Configure switch behavior with one canonical mode

The system SHALL expose `defaults.switch.mode` as the single canonical configured switch choice, SHALL accept `auto`, `cd`, `launch`, `sesh`, `herdr`, and `rex`, and SHALL NOT advertise `defaults.switch.launchMode` in the generated schema, maintained examples, generated agent-readable exports, or skill guidance. An absent configured mode SHALL preserve automatic launcher selection without preferring parent-shell `cd`. `defaults.create` and editor-scoped create defaults SHALL retain an independent `switch` boolean and SHALL use their own canonical `launch` choice.

#### Scenario: Automatic contextual mode is configured

- **WHEN** a user configures `defaults.switch.mode` as `auto`
- **THEN** Arashi selects a strictly detected managed launcher context before considering parent-shell switching

#### Scenario: Parent-shell mode is configured

- **WHEN** a user configures `defaults.switch.mode` as `cd`
- **THEN** Arashi requests parent-shell switching when shell integration is available

#### Scenario: Automatic launch mode is configured

- **WHEN** a user configures `defaults.switch.mode` as `launch`
- **THEN** Arashi uses automatic launcher selection without preferring parent-shell switching

#### Scenario: Explicit sesh mode is configured

- **WHEN** a user configures `defaults.switch.mode` as `sesh`
- **THEN** Arashi selects the existing explicit sesh launch behavior regardless of shell-integration availability or automatic context detection

#### Scenario: Explicit Herdr mode is configured

- **WHEN** a user configures `defaults.switch.mode` as `herdr`
- **THEN** Arashi selects the existing explicit Herdr launch behavior regardless of shell-integration availability or automatic context detection

#### Scenario: Explicit Rex mode is configured

- **WHEN** a user configures `defaults.switch.mode` as `rex` and supplies no override
- **THEN** Arashi requests a fresh Rex session even when tmux is active

#### Scenario: Switch mode is absent

- **WHEN** a configured or standalone repository has no `defaults.switch.mode`
- **THEN** Arashi preserves the existing built-in automatic launch behavior
- **AND** does not newly prefer parent-shell `cd`

#### Scenario: Canonical schema is generated

- **WHEN** Arashi generates its configuration schema
- **THEN** `defaults.switch.mode` enumerates `auto`, `cd`, `launch`, `sesh`, `herdr`, and `rex`
- **AND** `defaults.switch.launchMode` is not a canonical schema property
- **AND** create defaults expose their independent canonical `launch` choice without create-specific `launchMode`

#### Scenario: Unsupported unified mode is rejected

- **WHEN** `defaults.switch.mode` contains a value outside the supported unified mode set
- **THEN** Arashi rejects the configuration with an actionable validation error before target selection, launch, directory switching, or other workspace mutation

#### Scenario: User-facing switch contracts agree

- **WHEN** Arashi publishes the unified switch configuration model
- **THEN** CLI help and diagnostics, maintained CLI documentation, canonical documentation, generated agent-readable exports, and the Arashi skill package use the same unified mode vocabulary and legacy migration rules
- **AND** none of those canonical surfaces instruct users to compose `defaults.switch.mode` with `defaults.switch.launchMode`
- **AND** references to create defaults use the independent canonical create `launch` choice

### Requirement: Normalize legacy switch defaults without discarding intent

The system SHALL continue reading legacy `defaults.switch.launchMode` and `defaults.switch.launch_mode` during the compatibility window, SHALL normalize every representable legacy combination to one canonical mode, SHALL emit an actionable migration diagnostic containing the replacement mode, and SHALL reject combinations that cannot be represented without discarding configured intent. Migration diagnostics MUST NOT contaminate JSON stdout.

#### Scenario: Legacy automatic launch is normalized

- **WHEN** legacy switch defaults omit `mode` or set it to `launch` and set launch mode to `auto`
- **THEN** Arashi normalizes the configuration to unified mode `launch`

#### Scenario: Legacy explicit launcher is normalized

- **WHEN** legacy switch defaults omit `mode` or set it to `launch` and set launch mode to `sesh` or `herdr`
- **THEN** Arashi normalizes the configuration to the matching unified explicit launcher mode

#### Scenario: Legacy auto without an explicit launcher is normalized

- **WHEN** legacy switch defaults set `mode` to `auto` and omit launch mode or set it to `auto`
- **THEN** Arashi preserves unified mode `auto`

#### Scenario: Legacy auto with an explicit launcher preserves the launcher

- **WHEN** legacy switch defaults set `mode` to `auto` and launch mode to `sesh` or `herdr`
- **THEN** Arashi normalizes the configuration to the matching unified explicit launcher mode
- **AND** does not allow parent-shell availability to make the configured launcher inert

#### Scenario: Legacy cd without an explicit launcher is normalized

- **WHEN** legacy switch defaults set `mode` to `cd` and omit launch mode or set it to `auto`
- **THEN** Arashi preserves unified mode `cd`

#### Scenario: Legacy cd with an explicit fallback launcher is rejected

- **WHEN** legacy switch defaults set `mode` to `cd` and launch mode to `sesh` or `herdr`
- **THEN** Arashi rejects the configuration with an actionable error naming both configured values
- **AND** explains that the user must choose either unified `cd` or the matching unified explicit launcher mode
- **AND** does not launch, switch directories, or otherwise mutate workspace state

#### Scenario: Unified explicit mode with compatible legacy field is normalized

- **WHEN** unified `mode` is `sesh` or `herdr` and a legacy launch field is `auto` or the same explicit launcher
- **THEN** Arashi preserves the unified explicit mode
- **AND** emits one migration diagnostic identifying the redundant legacy field and exact canonical replacement

#### Scenario: Unified explicit mode conflicts with legacy launcher

- **WHEN** unified `mode` is `sesh` with legacy launch mode `herdr`, or unified `mode` is `herdr` with legacy launch mode `sesh`
- **THEN** Arashi rejects the configuration with an actionable error naming both values
- **AND** does not launch, switch directories, or otherwise mutate workspace state

#### Scenario: Equal camel-case and snake-case legacy fields are collapsed before mapping

- **WHEN** `launchMode` and `launch_mode` are both present with the same value
- **THEN** Arashi treats them as one legacy launch value
- **AND** applies the same mode-mapping acceptance or rejection rules as one occurrence of that value
- **AND** emits exactly one migration diagnostic with the exact unified replacement only when the resulting mapping is accepted

#### Scenario: Conflicting camel-case and snake-case legacy fields are rejected

- **WHEN** `launchMode` and `launch_mode` are both present with different values
- **THEN** Arashi rejects the configuration with an actionable error naming both fields and values before applying any mode mapping
- **AND** does not launch, switch directories, or otherwise mutate workspace state

#### Scenario: Legacy migration diagnostic is emitted for human output

- **WHEN** Arashi accepts a legacy switch launch field for a human-output command
- **THEN** it emits one warning identifying the deprecated field and exact unified replacement

#### Scenario: Legacy migration diagnostic preserves machine output

- **WHEN** a machine-readable command loads a configuration containing an accepted legacy switch launch field
- **THEN** stdout remains the command's single structured document
- **AND** migration information is omitted from stdout or represented only through an established structured diagnostic surface

### Requirement: Explicit plain tmux switching

The system SHALL allow plain tmux to be selected by `arashi switch --tmux`, SHALL give that explicit launcher precedence over configured behavior and automatic context detection, and SHALL use the existing argv-safe `tmux new-window -c <worktree-path>` launcher. Plain tmux SHALL remain a CLI-only selector.

#### Scenario: Explicit tmux overrides configured directory switching

- **WHEN** the user runs `arashi switch --tmux <target>` with active tmux evidence and `defaults.switch.mode` is `cd`
- **THEN** Arashi opens the selected worktree in a new plain tmux window instead of emitting a parent-shell directory-change directive

#### Scenario: Explicit tmux overrides a configured launcher

- **WHEN** the user runs `arashi switch --tmux <target>` with active tmux evidence and `defaults.switch.mode` is `sesh`, `herdr`, or `rex`
- **THEN** Arashi invokes plain tmux instead of the configured launcher

#### Scenario: Explicit tmux overrides another managed environment

- **WHEN** the user runs `arashi switch --tmux <target>` with a non-empty `TMUX` value and Herdr, cmux, or integrated IDE evidence is also present
- **THEN** Arashi invokes plain tmux and does not invoke the other detected launcher

#### Scenario: Standalone switch supports explicit tmux

- **WHEN** the user runs `arashi switch --tmux <target>` from a zero-config standalone repository inside tmux
- **THEN** Arashi discovers the standalone worktree target and opens it in a new plain tmux window

#### Scenario: Tmux path remains one argv value

- **WHEN** the selected worktree path contains spaces or shell-significant characters
- **THEN** Arashi passes the exact path as the single argument following `tmux new-window -c` without shell interpolation

#### Scenario: Plain tmux is excluded from configured modes

- **WHEN** Arashi validates or publishes the unified switch configuration contract
- **THEN** `defaults.switch.mode` continues to accept only `auto`, `cd`, `launch`, `sesh`, `herdr`, and `rex`
- **AND** configured `auto` remains the persistent contextual mode that chooses plain tmux when active tmux evidence is present

### Requirement: Explicit plain tmux selection fails closed

The system SHALL require a non-empty trimmed `TMUX` environment value when `--tmux` is selected, SHALL reject incompatible explicit switch behaviors deterministically, and SHALL NOT fall through to another launcher or directory switching after explicit tmux is selected.

#### Scenario: Explicit tmux outside tmux fails actionably

- **WHEN** the user runs `arashi switch --tmux <target>` without a non-empty `TMUX` value
- **THEN** Arashi returns a usage error explaining that `--tmux` requires an active tmux client or session and invokes no launcher

#### Scenario: Tmux conflicts with directory switching

- **WHEN** the user combines `--tmux` with `--cd`
- **THEN** Arashi rejects the conflicting switch behaviors before switching directories or launching a target

#### Scenario: Tmux is compatible with launch-forcing opt-out of cd

- **WHEN** the user combines `--tmux` with `--no-cd`
- **THEN** Arashi treats both options as launch intent and uses explicit plain tmux

#### Scenario: Explicit tmux remains authoritative over default-launch opt-out

- **WHEN** the user combines `--tmux` with `--no-default-launch`
- **THEN** Arashi bypasses any configured launcher and uses explicit plain tmux

#### Scenario: Tmux conflicts with another explicit launcher

- **WHEN** the user combines `--tmux` with one or more of `--sesh`, `--herdr`, `--vscode`, `--cursor`, or `--kiro`
- **THEN** Arashi reports the complete deterministic set of conflicting explicit launch overrides before invoking a target

### Requirement: Automatic and configured switching remain unchanged without explicit tmux

The system SHALL preserve existing configured launch behavior and automatic tmux, sesh, Herdr, cmux, IDE, parent-shell, terminal-app, and platform fallback behavior when `--tmux` is absent.

#### Scenario: Existing automatic tmux still wins in tmux

- **WHEN** switch behavior is automatic, active tmux evidence is present, and `--tmux` is absent
- **THEN** Arashi uses the existing automatic tmux branch with its existing precedence and result mode

#### Scenario: Existing named configured launchers remain authoritative

- **WHEN** `defaults.switch.mode` is `sesh` or `herdr` and `--tmux` is absent
- **THEN** Arashi preserves the existing configured launcher behavior and opt-out semantics

#### Scenario: Non-tmux automatic contexts retain precedence

- **WHEN** `--tmux` is absent and active tmux evidence is absent
- **THEN** Arashi resolves Herdr, cmux, integrated IDE, parent-shell, terminal-app, and platform fallback exactly as specified by the existing automatic launch contract

### Requirement: Launch selected worktrees as managed Kitty sessions

The system SHALL use the managed Kitty worktree-session contract when automatic launch behavior applies in a positively detected supported Kitty context, SHALL report launch mode `kitty`, and SHALL reuse the same live worktree window instead of creating duplicate tabs during ordinary repeated switches.

#### Scenario: Switch creates a Kitty worktree session

- **WHEN** automatic launch applies, no higher-precedence launcher is selected, the invocation is in supported Kitty, and no exact live worktree match exists
- **THEN** `arashi switch <target>` creates and focuses a validated Kitty session-backed tab rooted at the exact selected worktree path
- **AND** the switch result reports mode `kitty`

#### Scenario: Repeated switch reuses Kitty

- **WHEN** the selected worktree already has a valid exact Arashi-marked Kitty window
- **THEN** `arashi switch <target>` focuses and validates that window
- **AND** does not create another tab

#### Scenario: Managed Kitty launch fails closed

- **WHEN** Kitty is positively selected but version preflight, remote control, inspection, focus, launch, race reconciliation, or state validation fails
- **THEN** switch returns actionable `LAUNCH_FAILED` detail
- **AND** does not fall through to directory switching, an IDE, another terminal, generic Kitty startup, or platform fallback

### Requirement: Preserve launcher precedence when Kitty is active

The system SHALL keep explicit launcher overrides and configured non-auto modes authoritative, SHALL preserve automatic tmux, Herdr, cmux, and strictly detected supported IDE precedence over managed Kitty, and SHALL select managed Kitty before generic terminal/platform fallback.

#### Scenario: Tmux nested in Kitty remains tmux

- **WHEN** automatic launch applies and both non-empty tmux and Kitty evidence are present
- **THEN** Arashi uses the existing automatic tmux launcher rather than managed Kitty

#### Scenario: Higher-precedence managed context appears with Kitty

- **WHEN** automatic launch applies, Kitty evidence appears with Herdr, cmux, or strictly detected supported IDE evidence, and no higher explicit or configured selection exists
- **THEN** Arashi preserves the existing Herdr-before-cmux-before-IDE order and does not select Kitty first

#### Scenario: Configured behavior remains authoritative in Kitty

- **WHEN** a configured non-auto `cd`, `sesh`, or `herdr` mode applies in a Kitty terminal
- **THEN** Arashi follows that configured mode under the existing availability and opt-out rules instead of automatically selecting Kitty

#### Scenario: Generic fallback is reached outside Kitty

- **WHEN** automatic launch applies but no positive managed Kitty or higher-precedence context is detected
- **THEN** Arashi preserves existing terminal-application and platform fallback behavior

### Requirement: Support explicit tab disposition when switching

The system SHALL register `--tab` on `arashi switch`, SHALL treat it as CLI-only explicit launch intent with tab disposition, and SHALL propagate it through the same configured and standalone shared-launcher path after target selection. `--tab` SHALL override configured or contextual parent-shell directory switching for that invocation but SHALL NOT alter or persist `defaults.switch.mode`.

#### Scenario: Switch help exposes tab disposition

- **WHEN** a user runs `arashi switch --help`
- **THEN** help states that the default is a new window or equivalent independent session
- **AND** states that `--tab` requests a tab in the selected launcher and can fail when unsupported

#### Scenario: Automatic switch launch receives tab disposition

- **WHEN** the user runs `arashi switch --tab <target>` and behavior resolves to launch
- **THEN** the selected target and disposition `tab` are passed to the shared launcher
- **AND** automatic launcher precedence otherwise remains unchanged

#### Scenario: Tab overrides configured directory switching

- **WHEN** `defaults.switch.mode` is `cd` and the user passes `--tab`
- **THEN** Arashi does not emit a parent-shell directory directive
- **AND** resolves automatic launch with disposition `tab`

#### Scenario: Tab overrides contextual auto directory switching

- **WHEN** contextual `auto` would use shell integration to change the parent-shell directory and the user passes `--tab`
- **THEN** Arashi does not emit a parent-shell directory directive
- **AND** resolves automatic launch with disposition `tab`

#### Scenario: Tab conflicts with parent-shell switching

- **WHEN** the user combines `--tab` with `--cd`
- **THEN** Arashi rejects the invocation before target launch or directory switching
- **AND** instructs the user to choose either parent-shell switching or tab launch

#### Scenario: No-cd remains compatible with tab

- **WHEN** the user passes `--tab --no-cd`
- **THEN** Arashi resolves launch behavior and applies tab disposition

#### Scenario: Tab composes with explicit managed launcher selection

- **WHEN** the user combines `--tab` with `--tmux`, `--sesh`, or `--herdr`
- **THEN** Arashi preserves the explicit launcher selection
- **AND** applies that launcher's normative tab or unsupported mapping rather than reporting a generic launcher conflict

#### Scenario: Tab composes with explicit IDE workspace selection

- **WHEN** the user combines `--tab` with `--vscode`, `--cursor`, or `--kiro`
- **THEN** Arashi preserves the explicit IDE selection
- **AND** returns that launcher's normative `TAB_DISPOSITION_UNSUPPORTED` result rather than a generic option conflict
- **AND** does not reinterpret editor workspace reuse as a terminal tab

#### Scenario: Configured launcher remains subject to tab support

- **WHEN** `defaults.switch.mode` selects `sesh` or `herdr` and the user passes `--tab` without `--no-default-launch`
- **THEN** Arashi retains the configured launcher
- **AND** applies its normative tab or unsupported mapping

#### Scenario: Default-launch opt-out retains explicit tab intent

- **WHEN** the user passes `--tab --no-default-launch`
- **THEN** Arashi bypasses a configured explicit launcher but still performs automatic launch resolution with disposition `tab`

#### Scenario: Standalone switch has disposition parity

- **WHEN** `arashi switch --tab` runs in an implicit standalone repository
- **THEN** it uses the same support resolver and launcher mapping as configured mode
- **AND** does not synthesize or persist Arashi configuration

### Requirement: Preserve structured switch rejection for tab disposition

The system SHALL reject `switch --json` combined with `--tab` at both the Commander action and exported executor before workspace discovery, option-conflict validation, selection, or launch.

#### Scenario: CLI JSON and tab are combined

- **WHEN** a user invokes `arashi switch --json --tab` with or without another conflicting option
- **THEN** stdout contains exactly one existing `JSON_UNSUPPORTED_FOR_MODE` envelope for switch launch mode
- **AND** the process uses the existing switch JSON usage exit code

#### Scenario: Direct executor JSON and tab are combined

- **WHEN** a caller invokes the exported switch executor with `json: true` and `tab: true`
- **THEN** the executor returns the existing numeric JSON usage result
- **AND** performs no workspace discovery, target selection, directory directive, or launch

### Requirement: Explicit tab disposition overrides configured launch defaults

The system SHALL treat `--tab` as an explicit per-invocation launch override for `arashi switch`. When no launcher flag is supplied in the same invocation, `--tab` SHALL bypass a configured `sesh` or `herdr` launcher and use normal automatic launcher resolution with disposition `tab`; the user SHALL NOT need to also pass `--no-default-launch`.

#### Scenario: Tab bypasses configured sesh

- **WHEN** `defaults.switch.mode` is `sesh` and the user runs `arashi switch --tab` without an explicit launcher flag
- **THEN** Arashi bypasses configured sesh
- **AND** uses automatic launcher resolution with disposition `tab`

#### Scenario: Tab bypasses configured Herdr

- **WHEN** `defaults.switch.mode` is `herdr` and the user runs `arashi switch --tab` without an explicit launcher flag
- **THEN** Arashi bypasses configured Herdr
- **AND** uses automatic launcher resolution with disposition `tab`

#### Scenario: Explicit launcher composes with tab

- **WHEN** the user combines `--tab` with one supported explicit launcher flag
- **THEN** Arashi preserves that explicit launcher as authoritative
- **AND** passes disposition `tab` to that launcher

#### Scenario: Redundant default-launch opt-out remains compatible

- **WHEN** the user combines `--tab` with `--no-default-launch`
- **THEN** Arashi produces the same launcher and disposition resolution as `--tab` alone

### Requirement: Switch exposes canonical behavior and configured-launcher overrides
`arashi switch` SHALL expose `--cd` and `--launch` as canonical explicit behavior choices and `--ignore-configured-launcher` as an orthogonal configured-launcher override. Omission SHALL continue to use configured and contextual resolution, and no new persisted switch mode or launcher value SHALL be introduced.

#### Scenario: Launch overrides configured or contextual cd
- **WHEN** configured `cd` or contextual `auto` would select parent-shell directory switching and the user passes `--launch`
- **THEN** Arashi selects launch behavior for that invocation
- **AND** does not emit a parent-shell directory-change directive

#### Scenario: Launch preserves a configured named launcher
- **WHEN** `defaults.switch.mode` is `sesh` or `herdr` and the user passes `--launch` without `--ignore-configured-launcher`
- **THEN** Arashi retains and invokes the configured named launcher

#### Scenario: Configured launcher is ignored without forcing behavior
- **WHEN** configured mode is `auto`, `cd`, or `launch` and the user passes `--ignore-configured-launcher`
- **THEN** Arashi bypasses configured `sesh` or `herdr` selection
- **AND** preserves that configured or contextual `auto`, `cd`, or `launch` behavior

#### Scenario: Configured named launcher is bypassed but launch behavior is retained
- **WHEN** configured mode is `sesh` or `herdr` and the user passes `--ignore-configured-launcher`
- **THEN** Arashi removes the configured named launcher target
- **AND** retains launch behavior inherited from that configured mode
- **AND** uses automatic launcher resolution rather than contextual parent-shell `cd`

#### Scenario: Generic automatic launch is requested explicitly
- **WHEN** the user passes `--launch --ignore-configured-launcher`
- **THEN** Arashi selects launch behavior
- **AND** bypasses configured `sesh` or `herdr`
- **AND** uses normal automatic launcher resolution

#### Scenario: Explicit launcher remains authoritative
- **WHEN** the user combines `--launch` or `--ignore-configured-launcher` with exactly one explicit launcher selector
- **THEN** Arashi selects launch behavior and uses the explicit launcher
- **AND** retains the existing prerequisite, failure, and no-fallback policy for that launcher

#### Scenario: Tab retains existing disposition policy
- **WHEN** the user combines canonical switch overrides with `--tab`
- **THEN** `--tab` selects launch behavior and tab disposition
- **AND** bypasses configured `sesh` or Herdr defaults as it does when supplied alone
- **AND** an explicit launcher supplied alongside `--tab` remains authoritative
- **AND** the launcher support matrix, JSON guard precedence, and no-window-fallback requirements remain unchanged

#### Scenario: Tab and generic launch overrides are redundant but compatible
- **WHEN** the user combines `--tab` with `--launch` or `--ignore-configured-launcher`
- **THEN** Arashi accepts the same-intent combination
- **AND** performs automatic tab launch resolution unless an explicit launcher is also supplied

### Requirement: Switch rejects contradictory explicit behavior
Arashi SHALL reject explicit parent-shell `--cd` combined with launch intent before selection, launch, directory-change output, or other mutation. The same conflict policy SHALL apply at the Commander action and exported executor boundaries.

#### Scenario: Cd and launch are combined
- **WHEN** a user passes `--cd --launch`
- **THEN** Arashi exits non-zero with an actionable conflicting-switch-options error
- **AND** no target is selected, launched, or used for a directory-change directive

#### Scenario: Cd and every launch class are combined
- **WHEN** `--cd` is combined with `--tab`, `--tmux`, `--sesh`, `--herdr`, or an explicit IDE selector
- **THEN** Arashi rejects the combination through the same conflict class before side effects

#### Scenario: Structured mode precedes switch conflict validation
- **WHEN** `--json` is combined with launch behavior that remains unsupported for switch, with or without another conflicting option
- **THEN** the existing structured unsupported-mode guard retains its normative precedence
- **AND** stdout contains exactly one JSON envelope

### Requirement: Legacy switch spellings remain compatible during deprecation
`--no-cd` SHALL remain a compatibility spelling for canonical `--launch`, and `--no-default-launch` SHALL remain a compatibility spelling for canonical `--ignore-configured-launcher`, throughout Arashi 1.x. Removal MUST occur no earlier than Arashi 2.0 through a separately approved breaking-change issue.

#### Scenario: No-cd maps to launch
- **WHEN** a user passes `--no-cd`
- **THEN** Arashi resolves the same semantic intent and behavior as `--launch`

#### Scenario: No-default-launch maps to configured-launcher bypass
- **WHEN** a user passes `--no-default-launch`
- **THEN** Arashi resolves the same semantic intent and behavior as `--ignore-configured-launcher`

#### Scenario: Synonymous spellings are combined
- **WHEN** a user combines `--launch --no-cd` or `--ignore-configured-launcher --no-default-launch`
- **THEN** Arashi accepts the redundant same-intent combination
- **AND** behavior is identical to supplying only the canonical spelling

#### Scenario: Deprecated spelling is used in structured mode
- **WHEN** a deprecated switch spelling is supplied with `--json`
- **THEN** stdout remains exactly one structured JSON document
- **AND** no human deprecation text is written to stdout

### Requirement: Switch override behavior is covered as a complete matrix
The system SHALL test canonical, legacy, omitted, and conflicting switch overrides across configured `auto`, `cd`, `launch`, `sesh`, and `herdr` modes, with shell integration available and unavailable and with managed context active and inactive.

#### Scenario: Matrix is incomplete
- **WHEN** a switch mode, context branch, canonical override, compatibility spelling, conflict class, or redundant combination lacks an expected resolution case
- **THEN** repository-local semantic validation fails

#### Scenario: Omission retains existing behavior
- **WHEN** the user supplies none of `--cd`, `--launch`, `--ignore-configured-launcher`, or their compatibility spellings
- **THEN** existing configured and contextual switch behavior remains unchanged

### Requirement: Report the selected switch target unambiguously

After a successful human-readable switch, the system SHALL identify the selected branch before any repository context, SHALL label repository identity explicitly, and SHALL report the selected absolute worktree path. Excluding the logger's success marker, launched-context success output SHALL use the exact template `Opened <mode> context for <branch> in repository <repository> at <absolute-path>`, and parent-shell directory-switch success output SHALL use the exact template `Prepared shell directory switch to <branch> in repository <repository> at <absolute-path>`.

#### Scenario: Launched context reports selected target first

- **WHEN** `arashi switch` successfully opens any supported terminal, managed-session, or editor context for a selected worktree
- **THEN** the success message body is exactly `Opened <mode> context for <branch> in repository <repository> at <absolute-path>` using the selected candidate's values

#### Scenario: Parent-shell directory switch reports selected target first

- **WHEN** `arashi switch` successfully prepares a parent-shell directory change for a selected worktree
- **THEN** the success message body is exactly `Prepared shell directory switch to <branch> in repository <repository> at <absolute-path>` using the selected candidate's values

#### Scenario: Repository context disambiguates matching branches

- **WHEN** coordinated repositories contain worktrees with the same selected branch name
- **THEN** human success output retains the selected candidate's explicitly labeled repository identity

### Requirement: Local Rex sessions through sesh

Explicit and configured sesh SHALL preserve older tmux workflows inside tmux, including nested tmux. Outside tmux a live Rex pane SHALL require sesh 2.36+ within 2.x, automatic Rex detection or a matching pin, local-only routing and a verified local app. Conflicting pins SHALL fail for local Rex. Inside tmux the new window resolves its own sesh backend.

#### Scenario: Resolve sesh launch intent

- **WHEN** the user switches with sesh in Rex
- **THEN** reuse one exact directory match or pass the absolute path as one background connect argument, verify the resulting path and select by full client and session IDs without guessing from focus or labels

#### Scenario: Remote Control denies display

- **WHEN** Remote Control denies selection of a new or reused session
- **THEN** switch exits non-zero, identifies the session and offers selection-only recovery without repeating creation or changing permissions
