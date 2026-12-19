# Delta — `synth-runtime-ui`

## ADDED Requirements

### Requirement: sru-70 — Audio page: an app's own section
WHEN an app defines `AudioPageSection(ui::Bounds)` (`HasAudioPageSection`), THE runtime library SHALL show the subtree it returns on the Audio page beneath the device rows, within the page's remaining area, on every host, after every audio refresh; SHALL deliver that subtree's actions to the app's own surface when their names do not begin with `runtime.`; and for an app without the method SHALL render the Audio page exactly as before.

#### Scenario: The app's section survives a refresh
- **WHEN** an app with an Audio page section opens the Audio page and the runtime refreshes audio state
- **THEN** the page shows the app's section beneath the device rows

#### Scenario: The section's actions reach the app
- **WHEN** the user activates a control in the app's section whose action name does not begin with `runtime.`
- **THEN** the app's own surface receives that action

#### Scenario: Apps without a section are unchanged
- **WHEN** an app does not define `AudioPageSection`
- **THEN** the Audio page contains no app section
