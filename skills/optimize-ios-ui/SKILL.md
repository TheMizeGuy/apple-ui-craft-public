---
name: optimize-ios-ui
description: |-
  Optimize iOS UI animations, haptics, and rendering performance when requested. Dispatches animation-haptics-engineer and performance-engineer in parallel for a unified optimization report.
---

# Optimize iOS UI

## Dispatch

Up to 2 specialists run in parallel: both on a file, directory or project scope; on a diff, read it first and dispatch each one whose `On a diff` line fits, or may fit. The report names any left out as unaffected, with the reason, and gives its dimensions no verdict. The plugin root is `${CLAUDE_PLUGIN_ROOT}`, substituted when the skill loads (fallback: two levels up from this skill's base directory). Every dispatch carries `PLUGIN ROOT: <root>` and `REFERENCES: <root>/references/`; without those lines the specialist reviews from memory.

```
1. apple-ui-craft:animation-haptics-engineer
   - Scope: all files in the optimization scope
   - Reviews: spring parameters, animation timing, haptic coverage, Reduce Motion
   - Focus: FEEL -- do animations communicate? Are haptics intentional?
   - On a diff: when an animation, transition, gesture or haptic can change, or a committed action is new

2. apple-ui-craft:performance-engineer
   - Scope: same files
   - Reviews: body evaluation, lazy loading, image handling, rendering, scroll, animation frame rate
   - Focus: SMOOTHNESS -- no hitches, efficient rendering
   - On a diff: when a body, state ownership, a list, an image, an animated property or the launch path can change
```

Then merge the findings:
- When the two conflict (a heavier spring against a hitch it causes), name the conflict and suggest a compromise
- On a diff, keep pre-existing defects out of the counts and verdicts (`references/review/01-finding-format.md#origin-on-a-diff`)
- Downgrade any confidence class above what its evidence supports (`references/review/02-evidence-pipeline.md#confidence-calibration`)
- Order by impact, grouped by screen/flow

## Scope determination

| Arg | Meaning |
|---|---|
| empty / `diff` | Uncommitted + staged changes (default) |
| `staged` | Only staged files |
| `<file>` or `<directory>` | Specific target |
| `all` | Entire project (excluding generated code, Pods, build artifacts) |

## When to use this vs. review-ios-ui

| Goal | Skill |
|---|---|
| "Does this look/feel Apple-native?" | `review-ios-ui` (visual design + a11y) |
| "Make animations smoother and add haptics" | `optimize-ios-ui` (motion + performance) |
| "The full treatment" | `craft-ios-ui` (all specialists) |

## Output

Unified report with:
- Animation verdict (FLUID / ADEQUATE / STIFF / BROKEN / NOT ASSESSED)
- Haptic verdict (INTENTIONAL / SPARSE / ABSENT / NOISY / NOT ASSESSED)
- Performance verdict (SMOOTH / ADEQUATE / JANKY / BROKEN / NOT ASSESSED); SMOOTH and ADEQUATE need a device trace of the path under review, so a source-only pass that proves no lag is NOT ASSESSED with its finding counts beside it
- The evidence mode with its runtime target, whether Instruments actually ran and on which target, and the union of the `Untested:` lines (`references/review/02-evidence-pipeline.md#simulator-and-device`). Every performance finding carries an `Impact:` line with a metric and a delta, labelled measured or estimated
- Findings in the canonical format (`references/review/01-finding-format.md`); in Screenshots mode the animation and haptic verdicts are NOT ASSESSED
- Haptic coverage map (the interaction surfaces in scope, each with its recommended haptic)
- Spring parameter recommendations (exact values)
- Performance fixes (rewrites)
- Top 3 priority actions

## Execution mode

The session picks the model for each dispatch. When the scope is small and you did not write the change, you may run a specialist's review inline, still read-only. Shared mechanics, and what an author who cannot dispatch reports: `references/_scaffolding/dispatch-protocol.md#dispatch-mechanics`.

## Review ledger (write it, without asking)

At the end of every run but a self-check, read any existing
`.claude/apple-ui-craft/last-review.json` in the REVIEWED repo, report the delta against it
(NEW / RESOLVED / STILL OPEN / REGRESSED / IMPROVED), and write the new one. Schema, matching
rules, and what counts as a prior run:
`references/review/04-run-artifacts.md#review-ledger-schema-v1`.

## Fanning out on a wide scope

A codebase-wide motion and performance sweep splits into inventory and judgment. Dispatch mechanics: `references/_scaffolding/dispatch-protocol.md`. On an ordinary scope, use the dispatch above.

**Split of labor**

| Needs the whole scope in view | Fans out well |
|---|---|
| Animation/haptic/performance verdicts, spring-parameter judgment, conflict resolution (heavier spring vs hitch), apply/no-apply judgment, final report synthesis | Instrumentation sweeps: body-reevaluation candidates, animation inventory (curve/spring params per site), haptic-trigger inventory, scroll-container census; post-approval mechanical application of approved parameter changes |

**Scoping the sweep (on top of what the protocol says a prompt carries)**
- Reference set: absolute paths of `references/animation/*`, `references/interaction/*`, `references/haptics/*`, `references/performance/*` + `references/_scaffolding/version-floor-registry.md`.
- Inline the severity scale and the 11-row a11y/perf gate from `agents/apple-ui-reviewer.md` (rows 1-3 Reduce-Motion gating, row 5 compositor cost, rows 9-10 transition/flash safety -- the motion-relevant rows; sourced from `references/accessibility/05-motion-accessibility.md`, `references/patterns/01-gotchas-anti-patterns.md`, `references/performance/01-swiftui-rendering.md`).
- A sweep returns an inventory. The `animation-haptics-engineer` and `performance-engineer` form the verdicts.
