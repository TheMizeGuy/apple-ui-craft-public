---
name: design-ios
description: |-
  Design new iOS UI (screen, flow, component, whole app, or Icon Composer app icon) when the user asks to design or build UI: task flow, adaptive layout, every state, Liquid Glass SwiftUI.
---

# Design iOS UI

Read `${CLAUDE_PLUGIN_ROOT}/references/_scaffolding/dispatch-protocol.md` first: how to dispatch and
what to do with the result.

A small addition to an existing screen (a row, a button, one more state) needs no dispatch: design it
from the code beside it. Otherwise dispatch `apple-ui-craft:apple-ui-architect` with the request and
what it has to design against:

- the deployment target and the navigation model
- the colour, type and component conventions, by file, and the screens next to the new one
- what the person arrives with, what ends the task, and where it can start (a widget, a link, a
  notification), as far as the request says

With no project, tell it so: iOS 26 as the target with iOS 27 APIs behind `#available(iOS 27, *)`,
`NavigationStack`, and semantic colours. When the request can be read in more than one way, name the
reading you chose.

The design is finished when it holds in every state the screen can reach (loading, empty, no results,
error, offline), at accessibility text sizes and at regular width, and when every way out of it leads
somewhere.

The new code gets one accessibility audit. If it will go through `review-ios-ui` before it merges,
that is the audit. Dispatch `apple-ui-craft:accessibility-engineer` on the new code now when it will
not, or when the design will be built over several changes and a late finding would mean redesigning
it.

## App icons

The architect follows `references/design/14-app-icons.md` and delivers the concept, one SVG per layer,
the `icon.json` and the plan for each appearance, as an `.icon` package when there is a project.
Compile it with `xcrun actool` where Xcode is available, and look at the smallest size and the mono
rendition before you present it. An icon gets no accessibility audit.

## Report

The code or the files written, the reasons for the main choices, what was assumed, and whether it was
built. When the architect's `Build:` line says `not run`, run its command where the project's rules
allow it, or name it as still to do.
