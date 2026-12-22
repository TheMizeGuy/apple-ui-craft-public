# apple-ui-craft: architecture

For someone changing the plugin: what is where, which file owns which rule, and the names other files rely on. [`README.md`](README.md) introduces it.

## Parts

- `skills/` are the entry points. Each names the agents it sends and what its report holds. What they share (scope, dispatch, evidence, merging) is in `references/_scaffolding/dispatch-protocol.md`.
- `agents/` are the five reviewers and the architect. An agent file holds what that agent checks, which references it reads and the shape of its report. It is the only instruction the agent is sure to see, so how to find the references, what evidence counts and how to check an API stand in each. Reviewers have no `Write` or `Edit`, and no agent has the `Agent` tool: the skills do the dispatching.
- `references/` is the knowledge, one domain to a folder. `_scaffolding/` holds the version registry, the dispatch protocol and the template for a new reference.
- `tests/` holds the gates (`bash tests/run-all.sh`) and a labelled corpus of SwiftUI fixtures. `tests/README.md` is the runbook.

| Skill | Agents |
|---|---|
| `design-ios` | `apple-ui-architect`; `accessibility-engineer` when no `review-ios-ui` will follow |
| `review-ios-ui` | `apple-ui-reviewer`, `animation-haptics-engineer`, `accessibility-engineer`; on a diff, those it can affect |
| `optimize-ios-ui` | `animation-haptics-engineer`, `performance-engineer`; on a diff, those it can affect |
| `audit-accessibility` | `accessibility-engineer` |
| `integrate-platform` | `platform-engineer` |
| `craft-ios-ui` | all five reviewers |

## Which file owns which rule

A rule or a number has one owner, and every other file cites it. Most owners say so in their first lines. These are the ones cited most:

| Rule | Owner |
|---|---|
| Versions each API needs, deprecations, names that do not exist | `references/_scaffolding/version-floor-registry.md` |
| Finding template, severity, confidence, dimension names, what counts on a diff | `references/review/01-finding-format.md` |
| What each kind of evidence may claim, what a Simulator cannot show | `references/review/02-evidence-pipeline.md` |
| Waste: width, length, distance, words | `references/review/03-density-and-economy.md` |
| Reduce Motion gating and its severity | `references/accessibility/05-motion-accessibility.md` |
| Touch targets, Switch Control, alternatives to dragging | `references/accessibility/04-motor-interaction.md` |
| WCAG 2.2 criteria on iOS | `references/accessibility/08-wcag-2-2-mapping.md` |
| Cost of animated properties | `references/performance/01-swiftui-rendering.md` |
| Launch crash at first render | `references/performance/03-launch-memory-instruments.md` |
| Interruptible motion and velocity handoff | `references/interaction/01-fluid-smoothness-interruptible.md` |
| Tracking a finger directly | `references/interaction/03-direct-manipulation-drag.md` |
| Motion palette, frequency of motion, converting web springs | `references/animation/07-motion-choreography.md` |
| Where a haptic belongs, and which | `references/haptics/01-haptic-design-principles.md` |
| `.sensoryFeedback` | `references/haptics/02-swiftui-sensory-feedback.md` |
| Loading, empty and error views | `references/patterns/04-loading-empty-error.md` |
| Which environment keys a `#Preview` can set | `references/patterns/01-gotchas-anti-patterns.md` |
| App icons | `references/design/14-app-icons.md` |
| Task flow, forms, navigation structure, states, adaptive review | `references/usability/01-task-flows-and-journeys.md` to `references/usability/05-adaptive-review-method.md` |
| Widget refresh budget | `references/platform/01-widgets-live-activities.md` |
| App Intents, Siri, Spotlight | `references/platform/02-app-intents-system.md` |
| visionOS glass | `references/cross-platform/05-visionos.md` |

`tests/check-references.mjs` fails on a citation that does not resolve and warns about a reference that nothing cites.

## Names other files rely on

- Dimension names and confidence classes come from `references/review/01-finding-format.md`. The corpus labels use them.
- Each corpus label's `ruleRef` is defined in the reference its `owner` names. `tests/check-references.mjs` fails on an owner, a ruleRef area or a fixture that does not resolve.
- Exemplars are drafts: their signatures were checked, and nothing was compiled here.
