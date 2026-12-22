---
name: review-ios-ui
description: |-
  Review existing iOS UI code or a UI diff for Apple-native quality when requested: HIG, Liquid Glass, task flow, adaptive layout, motion, haptics, accessibility, app icons. Use audit-accessibility instead when accessibility is the whole ask, and optimize-ios-ui for motion and speed.
---

# Review iOS UI

Read `${CLAUDE_PLUGIN_ROOT}/references/_scaffolding/dispatch-protocol.md` first: the scope, how to
dispatch, what evidence to hand over, how to put the results together.

On a screen, a file, a directory or a whole project, dispatch all three agents. On a diff, read it and
dispatch the ones it can affect:

| Agent | Send it when the change can alter |
|---|---|
| `apple-ui-craft:apple-ui-reviewer` | anything a person sees, reads or steps through, or icon artwork |
| `apple-ui-craft:animation-haptics-engineer` | an animation, a transition, a gesture or a haptic, or when it adds an action that commits something |
| `apple-ui-craft:accessibility-engineer` | a control, a label, the reading order, text size, colour, a target, motion or an announcement |

None of the three checks the launch path. When the change touches the app root, anything wrapped
around it or the first screen, name the project test that measures launch size, if there is one.
Without one, run `optimize-ios-ui` on that part too: a build can pass every test and still run out of
stack at first render on a device
(`references/performance/03-launch-memory-instruments.md#launch-crash-stack-exhaustion-at-first-render`).

## Report

Lead with what holds a merge: the CRITICAL and HIGH findings the change introduced or made worse,
each with its place, what it costs the person using the app, and the fix. Then the other findings by
severity, the defects that were there before, each agent's verdict in a line, what was not assessed,
and which agents the change did not need and why.
