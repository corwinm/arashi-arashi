## MODIFIED Requirements

### Requirement: Define managed-context disposition equivalents

The system SHALL select a strict managed context before its containing terminal application, and SHALL document and enforce whether each managed launcher provides an independent-session equivalent, a tab-equivalent, or no tab mapping. An equivalent mapping MAY use the same underlying primitive for both dispositions only when the contract explicitly identifies it as both an independent session and an in-session tab-equivalent.

#### Scenario: Managed multiplexer outranks containing terminal

- **WHEN** `--tab` runs inside a strictly detected tmux, Herdr, or cmux context that is itself hosted by a tab-capable terminal such as Ghostty
- **THEN** Arashi applies the selected multiplexer’s tab mapping
- **AND** does not invoke the containing terminal’s native tab API

#### Scenario: Managed Kitty preserves exact worktree session identity

- **WHEN** managed Kitty is selected with either disposition
- **THEN** Arashi creates, focuses, or reuses the exact identity-tagged worktree session through the existing structured validation contract
- **AND** identifies its Kitty tab/session as the documented independent-session and tab equivalent

#### Scenario: tmux window is an explicit equivalent

- **WHEN** tmux or sesh inside tmux is selected with either disposition
- **THEN** Arashi creates the existing tmux window rooted at the exact worktree
- **AND** identifies the tmux window as the managed independent-session and tab equivalent

#### Scenario: cmux workspace is its in-session tab equivalent

- **WHEN** cmux is selected with either disposition
- **THEN** Arashi creates and focuses the exact worktree workspace through the existing structured cmux contract
- **AND** validates the structured response before reporting the workspace as cmux's independent-session and in-session vertical-tab equivalent
- **AND** does not fall through to standalone Ghostty

#### Scenario: Herdr creates a tab in the active workspace

- **WHEN** Herdr is selected with disposition `tab` and `HERDR_WORKSPACE_ID` is non-empty after trimming
- **THEN** Arashi invokes `herdr tab create --workspace <workspace-id> --cwd <exact-worktree-path> --label <worktree-label> --focus`
- **AND** validates non-empty tab and root-pane identifiers in the structured response before reporting success
- **AND** does not require a non-bare source checkout because it is opening the existing worktree directory inside the active workspace

#### Scenario: Herdr tab requires active workspace evidence

- **WHEN** Herdr is selected with disposition `tab` and `HERDR_WORKSPACE_ID` is absent or empty after trimming
- **THEN** Arashi returns actionable `TAB_DISPOSITION_UNSUPPORTED` guidance before invoking Herdr
- **AND** does not open a worktree workspace or fall through to another launcher

#### Scenario: Herdr opens the worktree workspace by default

- **WHEN** Herdr is selected with disposition `window`
- **THEN** Arashi preserves the existing exact worktree open/focus protocol and structured validation
- **AND** reports the Herdr workspace as the independent managed-session equivalent

#### Scenario: IDE workspace launch rejects terminal tab disposition

- **WHEN** VS Code, Cursor, or Kiro is selected explicitly or automatically and disposition is `tab`
- **THEN** Arashi returns `TAB_DISPOSITION_UNSUPPORTED`
- **AND** does not reinterpret an editor workspace or reuse-window option as a terminal tab

#### Scenario: IDE launch opens a workspace window by default

- **WHEN** VS Code, Cursor, or Kiro is selected and available with disposition `window`
- **THEN** Arashi preserves the existing explicit `--new-window <exact-worktree-path>` mapping

#### Scenario: Unavailable automatically detected IDE preserves fallback

- **WHEN** an IDE environment is auto-detected for disposition `tab` but its CLI is unavailable
- **THEN** Arashi preserves the canonical IDE-unavailable behavior and continues to strictly detected terminal or platform fallback resolution
- **AND** applies the resulting launcher's tab mapping rather than rejecting solely from IDE environment evidence

## ADDED Requirements

### Requirement: Local Rex sessions through sesh

Bare `--tab` SHALL bypass configured sesh. In Rex outside tmux explicit `--sesh --tab` SHALL fail before mutation because sesh 2.36 window commands cannot guarantee full invoking session identity.

#### Scenario: Resolve sesh launch intent

- **WHEN** the user selects both flags in Rex outside tmux
- **THEN** return `TAB_DISPOSITION_UNSUPPORTED` without fallback
