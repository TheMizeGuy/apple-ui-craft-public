---
name: optimize-ios-ui
description: |-
  Improve the motion, haptics and speed of existing iOS UI when requested: spring feel, missing or excessive haptics, scroll and animation hitches, rendering cost, launch.
---

# Optimize iOS UI

Read `${CLAUDE_PLUGIN_ROOT}/references/_scaffolding/dispatch-protocol.md` first: the scope, how to
dispatch, what evidence to hand over, how to put the results together.

Dispatch the agents the request or the diff needs:

| Agent | Send it for |
|---|---|
| `apple-ui-craft:animation-haptics-engineer` | how something moves or feels: a diff that can change an animation, a transition, a gesture or a haptic, or that adds an action that commits something |
| `apple-ui-craft:performance-engineer` | how fast it is: a diff that can change a view body, state ownership, a list, an image, an animated property or the launch path |

A speed claim needs a number: hitches and launch times from Instruments on a device, or a count of
body evaluations. Source can prove that something is slow, never that it is fast. Without a device
trace the performance verdict is JANKY or BROKEN where the source proves it, and otherwise NOT
ASSESSED with the findings beside it, never SMOOTH or ADEQUATE.

## Report

The changes worth making, in the order people will feel them, each with exact values (spring duration
and bounce, haptic type and trigger, the number a fix should move) and what it costs. Then the
verdicts in a line and what was not measured.
