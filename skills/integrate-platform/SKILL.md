---
name: integrate-platform
description: |-
  Audit and plan iOS system integration: widgets, Live Activities, Dynamic Island, Control Center, App Intents, Siri and Apple Intelligence, Spotlight, StandBy, TipKit, App Clips, extensions, and reach to iPadOS, watchOS, tvOS, macOS, visionOS and CarPlay.
---

# Integrate platform

Read `${CLAUDE_PLUGIN_ROOT}/references/_scaffolding/dispatch-protocol.md` first: how to dispatch, what
evidence to hand over, how to put the results together. The scope here is always the whole project.

Dispatch `apple-ui-craft:platform-engineer` and ask it for:

- what ships today (extensions, `Info.plist` declarations, App Intents, widgets, activities) and what
  is wrong with it, including where each entry point lands when the person is signed out or the item
  is gone
- the system surfaces this app's own content fits and does not use yet, each with what it would do for
  this app, the API and its floor, and the build cost, best value first
- the other Apple platforms worth reaching, and why the rest are not

## Report

The defects in what ships, then the ranked opportunities, then the platforms. Nothing in the project
changes: which integration to build is the user's decision, and building it is a new request.
