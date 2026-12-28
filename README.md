# apple-ui-craft

A [Claude Code](https://claude.com/claude-code) plugin that designs, reviews and improves iOS interfaces so that they feel like Apple's own. It is for people who build iOS apps, in SwiftUI first and UIKit too. It asks whether people will love the UI. Its sibling [`ios-code-review`](https://github.com/TheMizeGuy/ios-code-review) asks whether Apple will accept the app and whether the code is sound. Run both before shipping.

It covers visual design and Liquid Glass, task flow, motion, haptics, accessibility, performance, app icons, and integration with the system and the other Apple platforms. It targets iOS 26 and iOS 27. An iOS 27 API leads where it is the right tool, with an iOS 26 fallback beside it.

## What a finding looks like

From a [recorded review](tests/corpus/blind-2026-12-22-run2.json) of a [test file](tests/corpus/fixtures/fixed-frame-row.swift). The words are the reviewer's:

```text
[HIGH] [Hard defect] Adaptive layout and Dynamic Type
  -- Workout name pinned to a fixed 120pt column
File: fixed-frame-row.swift:22
Evidence: `Text(workout.name).frame(width: 120, alignment: .leading)` ignores both
  the row width and the text size. At AX5 body text is about 53pt, so 120pt holds
  roughly four characters a line and a name such as "Morning Run" breaks mid-word,
  while the Spacer beside it holds free width. Long names also wrap at default size
  with space unused. Fix: remove the width, use Spacer(minLength:) and layoutPriority
  on the value, and stack vertically at accessibility sizes.
Reference:
  references/usability/05-adaptive-review-method.md#1-classify-the-sizing-strategy-first
```

AX5 is the largest text size iOS offers. A normal report also says what the defect costs the person using the app, and gives the fix a line of its own.

## How much it finds

The test corpus is 17 short SwiftUI files: 15 hold 24 planted defects and 2 are clean. In a blind run the reviewer, `apple-ui-reviewer`, gets copies without the comments that give the answers away, and a script scores what it reports. These are the two runs of version 0.9.0, on December 22, 2026:

| | [First run](tests/corpus/blind-2026-12-22-run1.json) | [Second run](tests/corpus/blind-2026-12-22-run2.json) | Pass mark |
|---|---|---|---|
| Planted defects found | 21 of 24 | 22 of 24 | at least 80% |
| Findings that match a planted defect | 21 of 46 | 22 of 41 | at least 80% |
| Findings on each of the two clean files | 2 and 3 | 1 and 2 | at most 1 |

It finds most of what was planted, and about as much again that was not, so both runs miss the pass mark in the last two rows. Most of that surplus is in the code all the same, such as a list with no empty state or a Send button that closes the sheet before the result is known. Start with the CRITICAL and HIGH findings.

The pass mark is a goal and stops no release. One of the ten recorded runs met it: version 0.7.1, on another model. Compared with 0.8.0 the reviewer now reports more small things, while its CRITICAL and HIGH findings fell from 26 in each run to 22 and 23.

Only this one agent has been measured, and only on task flow, navigation, forms, states, layout and platform conventions. Liquid Glass, typography, motion, haptics, accessibility beyond text size, performance, platform integration and app icons have no test files yet. What the design skill makes has not been measured. [`tests/README.md`](tests/README.md#all-runs) lists every run, what it missed and how to repeat it.

`bash tests/run-all.sh` runs the checks that need no model. It takes Node 18 or later and nothing else. It holds 77 tests of the scorer, checks that every citation in the reference library resolves, and checks that the answer key covers every label.

## Installation

```bash
# 1. Add this repo as a marketplace
claude plugin marketplace add https://github.com/TheMizeGuy/apple-ui-craft-public.git

# 2. Install the plugin
claude plugin install apple-ui-craft@apple-ui-craft-public

# 3. Start a new session, or type /reload-plugins in an open one
```

Check with `claude plugin list`. Updates ship through the same channel: when a new release lands, run `claude plugin marketplace update apple-ui-craft-public` then `claude plugin update apple-ui-craft@apple-ui-craft-public`, or accept the update prompt in `/plugin`.

Manual alternative: `git clone https://github.com/TheMizeGuy/apple-ui-craft-public.git` and load with `claude --plugin-dir <path>`.

The plugin is Markdown: there is nothing to build or configure. With Xcode installed, the agents check any API newer than iOS 17 that they suggest against the iOS SDK. Two more command line tools help when they are there: [`ctx7`](https://github.com/upstash/context7) for Apple's documentation, and [AXe](https://github.com/cameroncooke/AXe) (`axe`) for element frames from a simulator.

## Skills

Describe the task, or type the skill's name, such as `/apple-ui-craft:review-ios-ui`.

| Skill | Ask for it with | Agents |
|---|---|---|
| `design-ios` | "design a settings screen", "build me a list-to-detail flow", "design the app icon" | architect, and one accessibility audit |
| `review-ios-ui` | "review my iOS UI", "does this feel like an Apple app?" | up to 3: visual and flow, motion and haptics, accessibility |
| `optimize-ios-ui` | "my animations feel sluggish", "fix the scroll jank", "where do I need haptics?" | up to 2: motion and haptics, performance |
| `audit-accessibility` | "audit my app for accessibility", "WCAG check" | accessibility |
| `integrate-platform` | "should I build a widget?", "bring my app to the Apple Watch" | platform |
| `craft-ios-ui` | "full UI pass", "make this feel Apple-native" | all 5 reviewers |

There are six agents. `apple-ui-architect` designs. `apple-ui-reviewer`, `animation-haptics-engineer`, `accessibility-engineer`, `performance-engineer` and `platform-engineer` review. Each one that a skill sends is a model run of its own.

A review covers the changes on the current branch. Name a file, a folder, `staged`, `pr` or `all` for something else.

## What you get

Each finding has a severity (CRITICAL, HIGH, MEDIUM, LOW, NIT), a place in the code, what it costs the person using the app, the evidence, and the fix. On a diff, defects that were there before are listed apart. The definitions are in [`references/review/01-finding-format.md`](references/review/01-finding-format.md).

A review changes nothing in the project. A request to improve the UI applies the fixes and leaves taste, product behaviour and new integrations to you.

The agents read the source, and any screenshots or traces your session has. Ask for a driven review to have one of them run the app in a simulator.

Some things cannot be judged from the evidence at hand, and the report says so instead of calling them clean. Task flow needs a sequence, adaptive layout needs a size change, and speed needs a measurement. A Simulator cannot show haptic feel, real hitches, what VoiceOver does, or a launch crash that only devices have.

## Questions

**Which model runs this?** The one your session chooses. The plugin pins no model and no effort level.

**What if my app has its own design system?** It wins. A consistent system that differs from Apple's defaults is not a defect, and a `DESIGN.md` in the project is read as the record of it. It excuses no accessibility defect.

**Can I trust the APIs it suggests?** Models know recent Apple APIs badly, so the agents look each one up in the installed SDK, or in Apple's documentation, before it goes into a fix. [`references/_scaffolding/version-floor-registry.md`](references/_scaffolding/version-floor-registry.md) holds the version each API needs and a list of names that do not exist, taken from Apple's symbol metadata and the shipping SDK.

## Reference library

`references/` is the plugin's knowledge, one domain to a folder: design, animation, interaction, haptics, accessibility, patterns, performance, platform, cross-platform, usability, review, exemplars and methodology. The exemplars are drafts: they were never compiled here. [`ARCHITECTURE.md`](ARCHITECTURE.md) says which file owns which rule.

## Acknowledgements

- [Impeccable](https://github.com/pbakaus/impeccable), Copyright 2025 Paul Bakaus, Apache-2.0: review method and evidence rules re-expressed, no text copied. From commit 3671d50: naming the simulator or device behind runtime evidence and what stayed untested, and the interrupted-gesture checks (`skill/reference/ios.md`, `skill/reference/harden.md`); addressing a simulator by UDID (`skill/reference/ios.md`); checking every capture before grading it (`skill/agents/impeccable-finish-reviewer.md`); the systemic-patterns entry and the platform-conformance checks (`skill/reference/audit.native.md`); reading `PRODUCT.md` and `DESIGN.md` (`skill/reference/init.md`, `crates/context/src/context.rs`); a brand face in display roles only (`skill/reference/ios.md`); and gating corpus label owners mechanically (`scripts/lib/utils.js`).
- [ehmo/platform-design-skills](https://github.com/ehmo/platform-design-skills), MIT: impeccable's `skill/reference/ios.md` is distilled from it, so the ideas above that come from that file trace back to this work.
- [VibeCurb](https://github.com/Yu-369/VibeCurb), Copyright (c) 2026 Yu-369, MIT: the motion choreography rules in `references/animation/07-motion-choreography.md`, curated and merged with this plugin's conventions.

## Contributing

This repository is generated from a private one, so the next release would overwrite a pull request merged here. Please open an [issue](https://github.com/TheMizeGuy/apple-ui-craft-public/issues) instead. Left out of this copy are only the notes for the author's own agents, the script that makes it, and entries in source lists that lead to files on the author's machine.

## License

[MIT](LICENSE)
