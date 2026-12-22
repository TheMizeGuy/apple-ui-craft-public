---
name: craft-ios-ui
description: |-
  Full Apple UI pass over an app or a set of screens: visual design, motion and haptics, accessibility, performance and platform integration together, merged into one plan. For a diff use review-ios-ui.
---

# Craft iOS UI

Read `${CLAUDE_PLUGIN_ROOT}/references/_scaffolding/dispatch-protocol.md` first: how to dispatch, what
evidence to hand over, how to put the results together. The scope is the whole project unless the
request names screens.

Dispatch all five in parallel over the same scope: `apple-ui-craft:apple-ui-reviewer`,
`apple-ui-craft:animation-haptics-engineer`, `apple-ui-craft:accessibility-engineer`,
`apple-ui-craft:performance-engineer` and `apple-ui-craft:platform-engineer`.

Merge the five answers into one plan, grouped by screen and ordered by what people will notice for the
work it takes. A defect that recurs across screens is one item with one structural fix. New
integrations are a list of their own, because an app without them is not broken.

## Report

What is strong and what needs work in a few sentences, each area's verdict in a line, the plan, the
integrations worth adding, and what was not assessed. When the request was to improve the app, say
what you changed and what you left for the user to decide.
