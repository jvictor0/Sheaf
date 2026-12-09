# Proposal — `app-input-mode-row`

Paired with frogg3rs `app-external-pass-through`, whose task list is the
one task list for both trees (the S tasks). Base: 3867baf6
(`filter-page-redesign`, PR #29).

## Why

Frogg3rs gains a three-way external-input mode (None, Mod, Pass). Its owner
ruled that the standalone, browser and phone apps show it on the Audio page,
beside the input device it applies to. The Audio page belongs to this
library, and an app can set only its title (`RuntimeConfig::audioPageTitle`).

`AudioPageSnapshot::appSection` already places an app's subtree beneath the
device rows, but its own comment says no app registration surface populates
it yet, and the browser host replaces the whole snapshot on every refresh
(`BrowserRuntimeMainServices::RefreshAudio` assigns
`BuildBrowserAudioSnapshot(...)`), so a section set once would not survive.

## What Changes

- `AppConcepts.hpp` gains `HasAudioPageSection`: an app may define
  `ui::Subtree AudioPageSection(ui::Bounds)`, detected at compile time like
  `HasRegisteredPage`.
- `RuntimeMainComponent` sets `appSection` from that method after every
  `RefreshAudio`, so both hosts keep it whatever the services write.
- No routing change: an action whose name does not start with `runtime.`
  already reaches the app's own surface (`RuntimeMainComponent::DispatchAction`).
- An app without the method renders the Audio page exactly as before.

## Impact

`include/synth/AppConcepts.hpp`, `include/synth/RuntimeMainComponent.hpp`,
`tests/runtime_main_component_tests.cpp`. No JUCE- or browser-specific file.
