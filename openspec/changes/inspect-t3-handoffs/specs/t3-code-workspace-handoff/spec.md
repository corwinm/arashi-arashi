## ADDED Requirements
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
