## ADDED Requirements

### Requirement: Opt in to native Rex sessions

Switch and create SHALL support `--rex` and the named value `rex` for `defaults.switch.mode` and `defaults.create.launch`, including standalone worktrees. Selecting Rex for create SHALL imply launch and switch once at the primary worktree. Automatic resolution, shell navigation, JSON restrictions and one-shot overrides SHALL remain unchanged.

#### Scenario: Override the default

- **WHEN** the user chooses another explicit launcher or `--tab`
- **THEN** the configured Rex launcher is bypassed

#### Scenario: Reject incompatible explicit choices

- **WHEN** the user combines `--rex` with another explicit launcher or `--cd`
- **THEN** the command rejects the conflict before worktree mutation or launch

#### Scenario: Explicit native tab

- **WHEN** `--rex --tab` is selected inside tmux
- **THEN** the existing native tab flow targets the invoking Rex pane without app control

#### Scenario: Preserve contextual precedence

- **WHEN** a user requests an automatic launch from tmux inside Rex
- **THEN** tmux keeps precedence and no Rex session is created

### Requirement: Verify the intended Rex app and preserve session state

Live session launches SHALL verify Rex availability, the exact source pane, an unambiguous attached app, keyed creation and selection support before create hooks or mutation. Dry runs SHALL require no live Rex access. Arashi SHALL never change settings, target another client or fall back.

#### Scenario: Missing or conflicting evidence

- **WHEN** the owner and explicit client disagree or neither identifies a supported attached app
- **THEN** launch fails before creating worktrees or a session

#### Scenario: Repeated deliberate launch

- **WHEN** the same path is launched twice
- **THEN** each operation requests a fresh session with one shell at the absolute path and a distinct idempotency key shared by its retries
- **AND** success requires the identified app to acknowledge selection of the returned full destination ID distinct from the source

#### Scenario: Ambiguous creation

- **WHEN** session creation times out
- **THEN** Arashi may replay the request once with the same key
- **AND** if creation remains unconfirmed, Arashi advises inspection before retrying and sends no selection request

#### Scenario: Selection fails after creation

- **WHEN** selection is denied or cannot be confirmed
- **THEN** retain worktrees and both sessions and report the new label, full ID and manual selection instructions without another creation
