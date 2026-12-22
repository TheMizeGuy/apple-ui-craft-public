# apple-ui-craft -- Usage Guide

The complete guide to driving `apple-ui-craft`: what each skill does, how to invoke it, what you get back, how to apply findings, and how the skills fan out on a wide scope. If you want the internal file map instead, read [`ARCHITECTURE.md`](ARCHITECTURE.md).


## What this plugin is for

`apple-ui-craft` is the **craft layer** for iOS UI. It answers "will users love this?" -- not "will Apple accept this?" (that is [`ios-code-review`](https://github.com/TheMizeGuy/ios-code-review)). It designs new SwiftUI, reviews existing UI against the Human Interface Guidelines and Liquid Glass, tunes animation and haptics, audits accessibility, and maps platform integration -- all in the voice of a principal Apple engineer, with every finding backed by a citable reference and verbatim-applicable code.

It targets **iOS 26 and iOS 27** (Liquid Glass, `.sensoryFeedback`, `@Observable`, App Intents, Foundation Models, and the iOS 27 additions). iOS 27.0 APIs lead where they are the right tool, gated with an iOS 26 fallback; only still-beta point-release symbols (iOS 27.1/27.2) are fenced. Availability floors are Context7-verified and centralized in `references/_scaffolding/version-floor-registry.md`.


## Installation

Clone this repository, then add it to Claude Code as a plugin:

```bash
git clone https://github.com/TheMizeGuy/apple-ui-craft-public.git
claude --plugin-dir ./apple-ui-craft-public
```

No build step, no configuration. The plugin is Markdown-only: skills, agents, and a reference library. It uses GoodMem when your session has it and Context7 when the `ctx7` CLI is installed, and degrades gracefully without them.


## The skills

Invoke a skill by describing your task in natural language, or by typing its `/`-name. Pick by intent:

| You want to... | Skill | Specialists |
|---|---|---|
| Create new UI from scratch | `design-ios` | architect (+ a11y pass) |
| Check existing UI quality | `review-ios-ui` | up to 3 (visual + motion + a11y) |
| Make motion + performance better | `optimize-ios-ui` | up to 2 (animation-haptics + performance) |
| The full multi-dimension pass | `craft-ios-ui` | 5 + team lead |
| A deep accessibility audit only | `audit-accessibility` | accessibility (solo, deep) |
| Find system-integration opportunities | `integrate-platform` | platform (solo) |

### `design-ios` -- greenfield design

Use when you are creating something new: a screen, a flow, a component family, or a whole app's interface.

```
"design the settings screen for my habit tracker"
"build me a list-to-detail flow with a hero zoom transition"
"create the onboarding for a meditation app"
```

**What happens:** the `apple-ui-architect` produces production SwiftUI (Liquid Glass, semantic colors, SF Symbols, spring animation, intentional haptics, accessibility from birth), a design-decision rationale, an animation inventory, and Xcode previews. Then the `accessibility-engineer` audits the new code and returns immediate refinement feedback. When the project keeps a `PRODUCT.md` or `DESIGN.md` (at the root, in `.agents/context/` or in `docs/`), `design-ios` reads it for product context and brand intent, and never writes either file.

**You get:** compilable SwiftUI you can drop into Xcode, plus a short "why" for each decision and an accessibility audit table.

### `review-ios-ui` -- quality review

Use when you have UI and want to know how Apple-native it feels.

```
"review my iOS UI"
"does this screen feel like an Apple app?"
"HIG review of the checkout flow"
```

**What happens:** up to three specialists run in parallel, all of them on a file, directory or project scope and on a diff those it can affect -- `apple-ui-reviewer` (HIG, Liquid Glass, typography, color, SF Symbols, navigation, layout), `animation-haptics-engineer` (spring parameters, motion purpose, haptic placement, Reduce Motion), and `accessibility-engineer` (VoiceOver, Dynamic Type, contrast, touch targets, motor). Findings are deduplicated, severity-ordered, and grouped by screen.

**Scope:** defaults to your uncommitted + staged changes. Pass `staged`, a file, a directory, or `all` to change it.

### `optimize-ios-ui` -- motion + performance

Use when the app works but does not *feel* right, or scrolls poorly.

```
"my animations feel sluggish"
"fix the scroll jank in my feed"
"where should I add haptics?"
```

**What happens:** `animation-haptics-engineer` (feel: do animations communicate? are haptics intentional?) and `performance-engineer` (smoothness: no hitches, efficient rendering) run in parallel, both on a file, directory or project scope and on a diff those it can affect. The performance verdicts SMOOTH and ADEQUATE need a device trace. Where the two specialists conflict, the report names the conflict and a compromise.

**You get:** a haptic coverage map, exact spring parameters, and concrete performance rewrites.

### `craft-ios-ui` -- the full treatment

Use when you want every dimension reviewed and a unified plan.

```
"make this feel like Apple built it"
"full UI craft pass"
"make this world-class iOS UI"
```

**What happens:** the `craft-team-lead` orchestrates all five review specialists (visual, animation-haptics, accessibility, performance, platform), then merges, deduplicates, resolves conflicts, and prioritizes into one report organized by screen -- with a per-dimension verdict and an improvement plan ordered by impact. It applies changes only after you approve them.

### `audit-accessibility` -- deep a11y

Use when accessibility is the whole ask. Goes deeper than the `review-ios-ui` a11y lane.

```
"audit my app for accessibility"
"is my app usable with VoiceOver?"
"WCAG check before submission"
```

**What happens:** the `accessibility-engineer` runs solo with the full accessibility reference set, runs its 5-dimension audit (VoiceOver, Dynamic Type, visual, motor, cognitive & hearing) per screen, maps every finding to a WCAG 2.2 success criterion with the correct level (2.5.8 Minimum AA 24px vs 2.5.5 Enhanced AAA 44px; 44pt stays the Apple HIG rule). In Runtime mode it adds the Settings matrix (behavior under each accessibility setting), and on a whole-app audit the Accessibility Nutrition Label readiness.

### `integrate-platform` -- system reach

Use to find where the app should extend into the OS.

```
"how do I make my app feel more native beyond the UI?"
"should I build a Live Activity?"
"bring my app to the Vision Pro"
```

**What happens:** the `platform-engineer` inventories what ships today, then maps every untapped surface (widgets, Live Activities, Dynamic Island, App Intents, Apple Intelligence, controls, StandBy, Spotlight, WebView, maps) plus cross-platform reach (iPadOS, watchOS, tvOS, macOS/Catalyst, visionOS, CarPlay), ranked by user value vs build cost with the required API and floor for each.


## Reading a report

Every finding carries:

- **A severity tag** -- `CRITICAL` (breaks the experience: a11y blocker, <44pt target, nausea-inducing motion, Liquid Glass obscuring content) / `HIGH` (noticeable degradation) / `MEDIUM` (quality gap) / `LOW` (polish) / `NIT` (taste). Praise is tagged `[PRAISE]`.
- **A location** -- `file.swift:line-range`.
- **A reference citation**, when a rule or threshold decided the finding -- `references/<domain>/<file>.md#<slug>`. A finding the code or a measurement proves carries its evidence instead.
- **Current -> suggested code** -- verbatim-applicable SwiftUI, not a description of what to do.

For example, one finding in a report reads:

> **CRITICAL -- Hero zoom runs with Reduce Motion enabled** -- `HomeView.swift:48-52`
>
> The expand animation fires unconditionally, so a user with Reduce Motion on gets a full vestibular-triggering scale. Gate both the `withAnimation(` and the `.animation(_:value:)` on a Reduce Motion accessor; substitute `nil` (or a crossfade) when it is enabled. Reference: `references/accessibility/05-motion-accessibility.md#the-apple-way`.

```swift
// current
withAnimation(.spring) { isExpanded.toggle() }

// suggested
@Environment(\.accessibilityReduceMotion) private var reduceMotion
withAnimation(reduceMotion ? nil : .spring) { isExpanded.toggle() }
```

Reviews are **read-only by default.** Findings are advisory. The orchestrator applies changes only when you explicitly approve them -- so you can run a review safely on any branch.


## How the skills fan out

On an ordinary scope a skill dispatches its specialists directly and that is the whole story. On a scope too wide for one pass per dimension, the skills split the work. You do not do anything differently:

- **Your session picks the model for every agent it dispatches.** Nothing in the plugin pins a model or an effort level.
- **Evidence collection fans out; judgment does not.** Reconnaissance inventory, per-screen evidence collection, instrumentation sweeps, component scaffolding, and post-approval mechanical application split cleanly across agents, each with a non-overlapping file set, the dimension's reference paths plus the version-floor registry, and the skill's inlined check tables. Scope decisions, severity grading, dedup, conflict resolution, and the final report stay in one place.
- **Results are checked before they reach you** -- claims spot-checked against the actual files, and the `git diff` read whenever an agent wrote code.

Shared dispatch mechanics: `references/_scaffolding/dispatch-protocol.md`.


## The reference library

The plugin's knowledge lives in `references/`: 13 content domains (design, animation, interaction, haptics, accessibility, patterns, performance, platform, cross-platform, usability, review, exemplars, methodology) plus `_scaffolding/`. See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the full tree, per-domain counts, and the reference-to-agent ownership matrix.

Two files anchor the whole library:

- **`_scaffolding/version-floor-registry.md`** -- the single source of truth for API availability floors, deprecated APIs, and the PHANTOM list (APIs that do not exist and must never be emitted, e.g. `Glass.thin`/`.thick`, `@Environment(\.tintMode)`). Every reference file cites it rather than restating floors.
- **`exemplars/`** -- end-to-end worked screens that compose the references. These are labeled **signature-drafted, build-pending**: they are written to compile at iOS 18 through iOS 27 targets but have not been run through Xcode in this repo, so treat them as high-fidelity drafts, not shipped binaries.


## Relationship to `ios-code-review`

They are complementary and non-overlapping:

| Run this... | ...to answer |
|---|---|
| `ios-code-review` | Will Apple accept this? (compliance, privacy, entitlements, security, Swift correctness, concurrency) |
| `apple-ui-craft` | Will users love this? (visual craft, motion feel, haptic design, accessibility excellence, performance smoothness, platform depth) |

Run both before shipping: one clears the gate, the other earns the delight.


## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `craft-ios-ui` produces nothing, or the team lead can't fan out to specialists | The team lead lacks Agent access or remaining nesting depth, or it was dispatched through the plugin namespace instead of as `general-purpose` | Dispatch `craft-team-lead` as `general-purpose` with its agent-file body inlined as the prompt prefix (see "How this agent is dispatched" in `agents/craft-team-lead.md` and the Dispatch section of `skills/craft-ios-ui/SKILL.md`). If the lead was dispatched as `general-purpose` and still has no `Agent` tool, the skill dispatches the five specialists from your session instead, and applies the findings you approve there |
| The GoodMem search step is silently skipped | The GoodMem MCP is not configured, or is unreachable, in this session | Expected behavior -- no memory service is required, and the query is optional even when one is. The space IDs live in one place, `references/_scaffolding/dispatch-protocol.md#optional-memory-query`; they are the plugin author's, so substitute your own if you run GoodMem |
| A finding or design suggests an API that does not compile | Training data is stale for iOS-26-era APIs (Liquid Glass, `.sensoryFeedback`, App Intents) | Check `references/_scaffolding/version-floor-registry.md`'s PHANTOM list, and verify the API shape with Context7 before applying the suggestion |
| A review dispatches its specialists directly instead of fanning out an evidence sweep first | The scope is narrow enough that a sweep would add a hop and nothing else | Expected -- the fan-out is for wide scopes only (see [How the skills fan out](#how-the-skills-fan-out)); no action needed |
| `review-ios-ui` runs at most 3 specialists, not all 5 | By design -- it covers visual, motion and accessibility, and on a diff only those the change can affect | Use `craft-ios-ui` for the full 5-specialist sweep that adds performance and platform-integration coverage |
| A specialist reports `References: unresolved` | The dispatch prompt carried no `PLUGIN ROOT:` / `REFERENCES:` line and `${CLAUDE_PLUGIN_ROOT}` was not visible to the subagent | Re-dispatch with both lines; the skills resolve them from `${CLAUDE_PLUGIN_ROOT}` at load, and the agents glob the plugin cache as a last resort |
| Every review reports Source or Screenshots mode even though a simulator is available | XcodeBuildMCP is not configured in the session, or its simulator workflow is disabled | Configure XcodeBuildMCP. Its `simulator` workflow (build, run, `screenshot`, `snapshot_ui`) is on by default; enable `ui-automation` for `tap`, `swipe` and `gesture`, and `simulator-management` for `set_sim_appearance`. The reviewer agents reach Runtime mode on their own with whichever of those exist |

## FAQ

**Does it modify my code?** Reviews are read-only. `design-ios` writes the code a design request asks for into the project when one exists, with no separate approval step (the request is the go-ahead); with no project it returns the code in its report. The apply phase of `craft-ios-ui` changes existing code only after you approve findings.

**Do I need GoodMem / Context7?** No. They sharpen retrieval and API-currency when present, and the plugin degrades gracefully without them.

**Why iOS 26 and 27?** Liquid Glass and the rest of the modern craft surface (sensory feedback, `@Observable`, App Intents, Foundation Models) arrived by iOS 26, which is still the floor most apps support. iOS 27 (shipped 2026-09-14) adds toolbar overflow, reordering and swipe actions in any container, Siri AI, Swift MetricKit and the `@State` macro. Examples lead with an iOS 27 API where it is the right tool and show the iOS 26 fallback beside it; lower targets use `#available(iOS 26, *)` gates with Material fallbacks. Symbols Apple still labels beta (iOS 27.1/27.2) stay fenced.

**Can it review UIKit?** Yes -- the reviewers read both SwiftUI and UIKit, though recommendations lead with the SwiftUI-native path.

**What if my app has a deliberate non-default design system?** The reviewers respect existing coherence. A consistent, working non-default system is not penalized for being non-default; findings flag only where a choice hurts the experience. When the project keeps a `DESIGN.md`, `review-ios-ui` and `craft-ios-ui` pass its documented tokens to the reviewer as the declared system, read-only.

**Why does a report list Untested items?** A Simulator run cannot show haptic feel, real hitches, VoiceOver behaviour or the device-only launch crash, so those go on the report's `Untested:` line rather than into a clean verdict. A run on a device clears them.

**How do I get the most out of a review?** Scope it. Point a skill at the screen or flow you care about rather than the whole project, and you get denser, more actionable findings.

**Which model runs this?** Whichever your session chooses for each dispatch. The plugin pins no model and no effort level, so it inherits whatever your session policy is.
