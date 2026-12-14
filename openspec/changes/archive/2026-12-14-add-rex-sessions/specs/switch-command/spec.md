## MODIFIED Requirements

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
