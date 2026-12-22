# Evidence Pipeline

> Owner: `references/review/02-evidence-pipeline.md` owns the review modes, what a Simulator run can and cannot show, the geometry evidence rule, state and configuration coverage, and what each mode may claim. Other files cite it instead of restating it.

This file decides which claims the evidence in hand can support, so that a review neither states a
number nobody measured nor calls a dimension clean that nobody could see.

## Review modes

| Mode | Evidence | What it may claim |
|---|---|---|
| **Source** | Swift source, project settings, asset catalogs, and the captures the dispatch names | Structure, API usage, state ownership, sizing strategy, what a capture shows, and geometry derived with the arithmetic shown. Runtime behaviour only as labelled inference |
| **Runtime** | A running app: screenshots, element frames, Instruments traces | Geometry, sequence, configuration and layout on either target; the claims in `references/review/02-evidence-pipeline.md#simulator-and-device` only on a device |
| **Screenshots** | Images only, and whatever the user said | What is visible in the frames. No measurement, no sequence, no runtime claim |
| **Design file** | Mockups, no code | Visual and structural critique. Every runtime, accessibility and performance claim stays soft |

Source is the normal mode. Work in Runtime mode only when the dispatch gives you a simulator
(`SIMULATOR: <UDID>`) or a device: a build and a simulator for each of several reviewers overloads the
machine they share.

Open the report with the mode, which screens, states and configurations you looked at, and an
`Untested:` line with what this run could not show and the step that would settle each. In Runtime
mode, name the target:
`Runtime (Simulator: <device>, iOS <x>, UDID <udid>)` or `Runtime (device: <model>, iOS <x>)`.

## Simulator and device

The Simulator renders through the Mac's GPU and display, has no Taptic Engine, and runs none of
VoiceOver, Switch Control or Assistive Access. It proves layout, sequence, state coverage and the
accessibility structure VoiceOver would read (labels, traits, order). These claims need a device:

| Claim | Why | Owner |
|---|---|---|
| Haptic feel: intensity, sharpness, timing against the motion, a doubled fire | No Taptic Engine | `references/haptics/01-haptic-design-principles.md` |
| Scroll hitches, frame pacing, thermal throttling | The Mac's GPU hides the device's limits, and can over- or under-report | `references/performance/03-launch-memory-instruments.md` |
| ProMotion cadence, P3 saturation, EDR headroom | Frames render at the Mac display's rate and gamut | `references/performance/05-display-promotion-color.md` |
| A clean launch path | Builds that crash at first render on a device launch on the Simulator; clearance is a Release build on the oldest supported iOS, cold and with restored state | `references/performance/03-launch-memory-instruments.md#launch-crash-stack-exhaustion-at-first-render` |
| What VoiceOver, Switch Control and Assistive Access do: announcements, focus after navigation, rotor, scanning | None of the three runs there (Apple, Performing accessibility testing for your app) | `references/accessibility/01-voiceover-fundamentals.md` |
| Gesture feel, and a system interruption mid-gesture | A driven gesture proves the path exists, not the feel, and the Simulator cannot place a call | `references/interaction/03-direct-manipulation-drag.md#returning-cleanly-gesturestate-reset-transactions` |
| Reduce Motion teardown timing beside gestures | It differs from the Simulator | `references/accessibility/05-motion-accessibility.md` |

Made from Simulator or Source evidence, a claim from this table is labelled inferred and is at most a
Quality defect, unless the source alone proves it (a haptic on scroll, a missing
`accessibilityLabel`, an ungated loop). Haptics are judged from their placement in source, with the
feel left untested. A VoiceOver row checked only from the structure reads
`not exercised (structure checked)`. A screenshot proves layout, never a gesture.

Adapted from impeccable (Apache-2.0): `skill/reference/ios.md`, `skill/reference/harden.md`.

## Geometry evidence rule (canonical)

A finding that states a distance, a size, an overlap, a contrast ratio or a frame time carries the
measurement:

| Source | Acceptable evidence |
|---|---|
| Runtime | Element frames in points, from `axe describe-ui --udid <UDID>` or `XCUIElement.frame` |
| Source | Arithmetic from values in the source, with the arithmetic shown |
| Instruments | Trace measurements for timing, hitches and allocations |
| Screenshot | Only a pixel read-back from a native-resolution capture, for an edge the hierarchy does not carry (a hairline, the gap between two drawn shapes), naming the file, the scale and the two coordinates |

A distance judged by eye is not evidence, and a control's target size comes from its element frame,
because the hit area is not the drawn shape.

Contrast needs the resolved colour values and a computed ratio, printed to two decimals and never
rounded up to the threshold (4.46:1 fails 4.5:1). A colour sampled from a screenshot measures the
compressed image. Semantic colours resolve differently per appearance and under Increase Contrast, so
resolve them against the trait collection they render in:

```swift
let traits = UITraitCollection(traitsFrom: [
    .init(userInterfaceStyle: .dark),
    .init(accessibilityContrast: .high)
])
let resolved = UIColor.label.resolvedColor(with: traits)
```

Without the measurement, leave the number out and call the finding at most a Quality defect.

From source alone, a number is legitimate when every input is a literal in the code:
`two 148pt cards (StatsGrid.swift:21) + 16pt spacing + 32pt horizontal padding = 344pt, so the second
card loses 24pt in a 320pt window`.

## Configuration coverage

The default configuration is the one that always passes. These are the others, and what fails only
there:

| Configuration | What it shows |
|---|---|
| Light and Dark | Custom colours without dark variants |
| Dynamic Type at `.accessibility5` | Most layout defects |
| Narrowest supported width (about 320pt) | Clipping |
| Landscape (compact height) | Sheets, keyboards and vertical stacks |
| Increase Contrast | Glass, tints and low-contrast secondary text |
| Reduce Motion | Ungated animation |
| Reduce Transparency | Translucency the app draws itself; `glassEffect` and `Material` adapt alone |
| Bold Text | Fixed-width labels that clip |
| VoiceOver on | Labels, order, focus, announcements |
| RTL | Leading and trailing violations |
| iPad, if supported | A split view or its absence, and arbitrary window sizes |
| Display Zoom | Width assumptions |

A review that saw only the default configuration reports its accessibility and adaptive verdicts as
NOT ASSESSED, unless the source already proves a failure.

## State coverage

Per screen, from `references/usability/04-states-feedback-and-affordances.md`: idle, loading,
refreshing, loaded, empty, zero results, error, offline, partial, permission denied. Say which you
saw and which you read from source. A state you could not reach is unreached, not absent and not fine.

## Driving a simulator

Work from the shell, on the UDID the dispatch gives you. Never address the simulator as `booted`: with
more than one running, `simctl` picks one of them. Build with `xcodebuild -destination id=<UDID>`.

| Need | Tool |
|---|---|
| Element frames, labels, roles, values, reading order | `axe describe-ui --udid <UDID>` |
| Screen image, recording | `xcrun simctl io <UDID> screenshot <path>`, `xcrun simctl io <UDID> recordVideo <path>` |
| Dynamic Type, appearance, Increase Contrast | `xcrun simctl ui <UDID> content_size <category>` (`extra-small` to `accessibility-extra-extra-extra-large`), `appearance dark`, `increase_contrast enabled` |
| Reduce Motion, Reduce Transparency, Bold Text | The simulator's Settings app, under Accessibility; `simctl` has no switch for them |
| Push, swipe, edge-swipe back, Home | `axe tap`, `axe swipe`, `axe gesture swipe-from-left-edge` and `axe button home`, each with `--udid <UDID>` |
| Relaunch | `xcrun simctl terminate <UDID> <bundle id>`, then `launch` |
| Body evaluation counts | `Self._printChanges()` in the view body, and the SwiftUI template in Instruments |
| Hitches, launch time, memory | Instruments: Animation Hitches, App Launch, Allocations |

Without `axe`, a frame or a gesture goes on the `Untested:` line. XcodeBuildMCP suits a session that
works alone: its tools share one project, scheme and simulator between all agents of the session, and
its `snapshot_ui` lists labels, roles and values without frames.

Keep captures in the session's scratch directory, never in the reviewed repository, and give their
paths in the report.

## Capture validity

Before you judge a capture, check that it shows the screen, the state and the setting its name says,
at rest and with nothing in front of it, unless the motion or the overlay is what is under test. Take
a wrong one again once; after that, report the configuration as not exercised.

Adapted from impeccable (Apache-2.0): `skill/agents/impeccable-finish-reviewer.md`.

## Confidence calibration

The evidence sets the highest confidence class (`references/review/01-finding-format.md`):

| Evidence | Highest class |
|---|---|
| Observed at runtime on a target that can show it, with a measurement | Hard defect |
| Derived from source with the arithmetic shown | Hard defect |
| Source structure, unambiguous (a missing gate, an absent state branch) | Hard defect |
| Source structure, dependent on behaviour | Quality defect |
| Pattern recognised, not verified here | Pattern smell |
| Preference with no measured cost | Taste note |

"This feels wrong" is not a claim. Name what is wrong with evidence, or drop it.

## See also

- `references/review/01-finding-format.md` -- the finding template, severity and confidence classes
- `references/review/03-density-and-economy.md` -- measurement recipes for waste
- `references/usability/05-adaptive-review-method.md` -- the configuration matrix in depth
- `references/usability/04-states-feedback-and-affordances.md` -- the state set and how to force each one
- `references/performance/03-launch-memory-instruments.md` -- Instruments workflows
- `references/methodology/02-previews-design-qa.md` -- previews for states and configurations
