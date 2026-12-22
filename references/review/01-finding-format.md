# Finding Format, Severity, and Confidence

> Owner: `references/review/01-finding-format.md` owns the finding template, the severity scale, the confidence classes, the dimension names and the systemic entry. Other files point here instead of restating them.

## The template

```
[SEVERITY] [CONFIDENCE] <Dimension> -- <short title>
Surface: <screen / component / state / configuration>
File: path/to/File.swift:42-58
Issue: <the concrete problem, one or two sentences, no fix here>
Why it matters: <the consequence for a person using the app>
Evidence: <the measurement, the artifact, or the quoted code that proves it>
Suggested fix: <the change in a sentence or two, with SwiftUI code where the sentence leaves the API or the shape open>
Reference: references/<topic>/<file>.md#<section>
```

When the dispatch asks for another shape (a JSON array, a table, a list), give that shape with the
same facts.

### Field rules

| Field | Required | Rule |
|---|---|---|
| `[SEVERITY]` | Always | CRITICAL, HIGH, MEDIUM, LOW or NIT, from the scale below |
| `[CONFIDENCE]` | Always | One of the four classes below |
| `<Dimension>` | Always | A name from the registry below, so that findings from several agents group together |
| `<short title>` | Always | Under ten words. Names the defect, not the fix |
| `Surface:` | Always | Where it appears: screen, component, state, and the configuration if it is configuration-dependent. "Settings > Notifications, AX5, 320pt window" |
| `File:` | Whenever source is in scope | Repo-relative `path:line` or `path:start-end`. With no source, one of `screenshot only`, `runtime only`, or the artifact id. Never invent a line number to fill it |
| `Issue:` | Always | The problem. No fix here |
| `Why it matters:` | Always | The user consequence. Restating the issue in other words is this field's most common failure |
| `Evidence:` | Always | The measurement, the artifact, or the quoted code and behaviour. "Looks wrong" is not evidence. Numeric and spatial claims follow the geometry rule in `references/review/02-evidence-pipeline.md` |
| `Suggested fix:` | Always | Specific enough to apply. Whoever applies it has the file open, so quote existing code only when `File:` cannot locate it |
| `Reference:` | When a rule or threshold decided the finding | The `references/` file and section it rests on, read in this run, or the Apple page or project decision that did the deciding. When the code, a capture or a measurement in `Evidence:` decided it, leave the line out. Never look a section up afterwards to fill it: a citation that does not say what the finding claims misleads the reader |

### Optional dimension lines

Added after `Evidence:`, one per line, only when the dimension calls for one.
Additive; they never replace a required field.

| Line | Used by | Content |
|---|---|---|
| `WCAG:` | Accessibility | Criterion number, name, level: `1.4.3 Contrast (Minimum), AA` |
| `Who is affected:` | Accessibility | `VoiceOver users`, `low vision`, `motor`, `cognitive`, `hearing`, `all` |
| `Availability:` | Anything version-gated | The floor and its registry entry: `iOS 17.0+, version-floor-registry.md#ios-170` |
| `Impact:` | Performance | Metric with a measured or estimated delta: `body re-evaluations 240/scroll -> ~12, measured in Instruments` |
| `Measurement:` | Density, layout, adaptive geometry | The numbers: `content 640pt of 1024pt (62%), 384pt unused` |
| `Configuration:` | Adaptive | Where it reproduces: `AX5, 320pt window, landscape` |
| `Flow step:` | Task flow | Which step of which flow: `Invite teammates, step 2 of 3` |
| `State:` | States and recovery | Which state: `zero results`, `offline`, `partial failure` |
| `Platform:` | Cross-platform, platform integration | `iPadOS`, `watchOS`, `visionOS`, `Catalyst` |
| `Origin:` | Every finding on a diff | `introduced`, `worsened`, or `pre-existing`, with the changed line or what the base revision shows |

### Origin on a diff

When the scope is a diff, staged files, a branch or a PR, check each defect against
the base revision (`git show <base>:<path>`). Only introduced and worsened findings
count toward a verdict, the finding totals, or a gate; without a base to read, treat
the finding as introduced. A pre-existing one keeps its severity and goes under
`Already there`, after the findings, and one at CRITICAL or HIGH is also named to the
user.

## Severity scale

Projects hold a merge or a release on CRITICAL and HIGH. Grade by what the person using
the app loses on a path they really take, not by which rule was broken. Many references
carry a severity guide for their own subject. Its grades are for that defect on such a
path: a marginal case grades lower, and where two guides disagree this scale decides.

| Tag | Meaning | Examples |
|---|---|---|
| CRITICAL | Breaks the experience, excludes a user, or destroys work | Crash; accessibility blocker; content unreachable in a supported configuration; irreversible destruction with neither confirmation nor undo; motion that can trigger nausea with no Reduce Motion gate; Liquid Glass obscuring content that must be legible; a deep link that crashes |
| HIGH | Degrades the experience noticeably, or blocks a task | Wrong navigation pattern; typed input lost on back, dismiss, or termination; interactive pop gesture broken; missing empty or error state; no Reduce Motion support; clipping at AX5 on the narrowest supported width; a cold permission prompt; and waste at the same scale: an iPad running a stretched phone layout, a screen more than twice as long as its content needs |
| MEDIUM | Quality gap | Suboptimal spring parameters; generic spacing instead of Apple metrics; a missing SF Symbol where one exists; a committed mutation with no haptic, or a haptic on the wrong trigger; label drift between tab, title, and heading; copy that repeats what stands beside it |
| LOW | Polish | Slightly better timing; an additional haptic surface; minor spacing refinement; a newer API that would read better |
| NIT | Taste preference. Use sparingly | Alternate symbol choice; step ordering with no measured cost |

Waste is a defect, not a preference. Rank surplus width, scroll or words by the
space and time they cost, as you rank what is missing, and carry a measurement (a
ratio, a length, a count). Without one it is a NIT. See
`references/review/03-density-and-economy.md`.

## Confidence classes

| Class | Meaning | When to use |
|---|---|---|
| Hard defect | Objective; should be fixed | Clipped text, target below 44pt, unlabeled control, missing Reduce Motion gate, a state that does not exist, a broken gesture |
| Quality defect | Strongly justified; alternatives exist | Weak hierarchy, timing that fights the user, an easing curve where a spring belongs, awkward spacing rhythm |
| Pattern smell | Correlated with poor output, not proven here | Unmodified system defaults everywhere, a port of another platform's navigation, decoration-only haptics |
| Taste note | Advisory only | A different symbol, a different spring feel, an alternative arrangement |

Confidence is not severity. A Hard defect can be LOW (a 2pt alignment offset,
objectively present, barely consequential), and a Quality defect can be HIGH (a
navigation model that fights the platform). Report both.

## Dimension registry

Reports, and the verdict of each area, group by these names.

| Dimension | Owner agent | Judgeable from one frame? |
|---|---|---|
| Liquid Glass | apple-ui-reviewer | Yes |
| Typography hierarchy | apple-ui-reviewer | Yes |
| Color system | apple-ui-reviewer | Yes |
| SF Symbols | apple-ui-reviewer | Yes |
| Navigation patterns | apple-ui-reviewer | Yes |
| Layout and spacing | apple-ui-reviewer | Yes |
| Micro-interactions | apple-ui-reviewer | Yes |
| App icon | apple-ui-reviewer | Partly; each appearance and the smallest sizes need their own rendition |
| Density and economy | apple-ui-reviewer | Yes, with a measurement |
| Task flow and journey | apple-ui-reviewer | **No** |
| Information architecture and navigation structure | apple-ui-reviewer | **No** |
| Error recovery and state integrity | apple-ui-reviewer | **No** |
| Adaptive layout and Dynamic Type | apple-ui-reviewer | **No** |
| Animation | animation-haptics-engineer | Partly; feel needs motion |
| Haptics | animation-haptics-engineer | **No** |
| VoiceOver | accessibility-engineer | **No** |
| Dynamic Type | accessibility-engineer | **No** |
| Visual accessibility | accessibility-engineer | Yes |
| Motor accessibility | accessibility-engineer | Partly |
| Cognitive and hearing accessibility | accessibility-engineer | Partly |
| Rendering performance | performance-engineer | **No** |
| Scroll and list performance | performance-engineer | **No** |
| Launch and memory | performance-engineer | **No** |
| Platform integration | platform-engineer | Partly |
| Cross-platform reach | platform-engineer | Partly |

### The dimensions that cannot be judged from one frame

The rows marked No are decidable only from a sequence, a configuration change or a
measurement: two consecutive screens, a back gesture, a relaunch, a type-size change, a
window resize, an Instruments trace.

A checkout whose every screen is pixel-correct and whose step 2 discards step 1's
input scores clean on every visual dimension, because the defect is not in any frame.

So:

- **Driven review** (the dispatch gives you a simulator or a device): exercise the
  sequence and the configurations. Findings on these rows are direct observations.
- **Source available, no runtime**: reconstruct from the navigation surface, the
  submit handlers, the state ownership, and the sizing strategy. Label every
  runtime claim inferred and cite the line that supports it.
- **Screenshots only**: the verdict on these rows is not assessed, never clean.

## Praise

Optional. Name a decision the next refactor might undo, and why it is right. A diff
review rarely needs any.

```
[PRAISE] <Dimension> -- <what is good>
File: path/to/File.swift:12-30
Why it works: <the specific reason, not "nice job">
```

## Systemic patterns

When the same defect turns up in three or more places, write it once, with every place
and the one change that removes them all. Nine views with a literal colour are one
asset-catalog change, not nine findings.

```
[SEVERITY] [CONFIDENCE] <Dimension> -- <the pattern>
Instances: <N> across <M> files: File.swift:12, Other.swift:40, ...
Issue / Why it matters / Evidence: as above, for the pattern
Suggested fix: <the one change: a color set, a ViewModifier, a ButtonStyle, a shared component>
```

Its severity is that of its worst instance. Files that share no module keep separate
findings.

Adapted from impeccable (Apache-2.0): `skill/reference/audit.native.md`.

## Worked example

```
[HIGH] [Hard defect] Task flow and journey -- back at step 2 discards addresses
Surface: Invite teammates sheet, step 2 of 3
File: Features/Invite/InviteRoleView.swift:18-24
Issue: Step 2 owns its role map in @State and receives no address state; the
  interactive pop gesture returns to step 1 with an empty field list.
Why it matters: A person who goes back to fix one typo retypes every address, and
  a system termination during the sheet loses all of them.
Evidence: InviteRoleView has no reference to the address list; InviteFlow.swift:31
  constructs it with `InviteRoleView(roles: $roles)` only.
Flow step: Invite teammates, step 2 of 3
Suggested fix: Own the draft above the presentation, so that back, dismiss and
  termination all find it: `@Bindable var draft: InviteDraft`, holding addresses
  and roles, in place of the view's own `@State`.
Reference: references/usability/01-task-flows-and-journeys.md#4-state-that-carries-forward
```

## Anti-patterns

| Wrong | Why it fails |
|---|---|
| A finding without `Evidence:` | Nobody can tell it from a guess |
| An invented line number, or a `Reference:` that does not support the finding | Destroys trust in every other citation in the report |

## See also

- `references/review/02-evidence-pipeline.md` -- review modes, the geometry evidence rule, what each mode may claim
- `references/review/03-density-and-economy.md` -- the waste dimension and its measurements
- `references/usability/01-task-flows-and-journeys.md` -- the flow dimensions and their break tests
- `references/usability/05-adaptive-review-method.md` -- the adaptive dimension and its verdict rubric
- `references/_scaffolding/version-floor-registry.md` -- the source for every `Availability:` line
