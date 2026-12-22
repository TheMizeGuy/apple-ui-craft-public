# apple-ui-craft

A Claude Code plugin that designs, reviews and improves iOS interfaces so that they feel like Apple's own. It asks whether people will love the UI. Its sibling [`ios-code-review`](https://github.com/TheMizeGuy/ios-code-review) asks whether Apple will accept the app and whether the code is sound. Run both before shipping.

It covers visual design and Liquid Glass, motion, haptics, accessibility, performance, app icons, and integration with the system and the other Apple platforms. It targets iOS 26 and iOS 27, in SwiftUI first and UIKit too. An iOS 27 API leads where it is the right tool, with an iOS 26 fallback beside it.

## Installation

```bash
# 1. Add this repo as a marketplace
claude plugin marketplace add https://github.com/TheMizeGuy/apple-ui-craft-public.git

# 2. Install the plugin
claude plugin install apple-ui-craft@apple-ui-craft-public

# 3. Restart Claude Code for the plugin to load
```

After restart, verify with `claude plugin list`. Updates ship through the same channel: when a new release lands, run `claude plugin marketplace update apple-ui-craft-public` then `claude plugin update apple-ui-craft@apple-ui-craft-public`, or accept the update prompt in `/plugin`.

Manual alternative: `git clone https://github.com/TheMizeGuy/apple-ui-craft-public.git` and load with `claude --plugin-dir <path>`.

The plugin is Markdown: there is nothing to build or configure. With Xcode installed, the agents check every API they suggest against the iOS SDK. Two more command line tools help when they are there: `ctx7` for Apple's documentation, and `axe` for element frames from a simulator.

## Skills

Describe the task, or type the skill's name.

| Skill | Ask for it with | Agents |
|---|---|---|
| `design-ios` | "design a settings screen", "build me a list-to-detail flow", "design the app icon" | architect, and one accessibility audit |
| `review-ios-ui` | "review my iOS UI", "does this feel like an Apple app?" | up to 3: visual and flow, motion and haptics, accessibility |
| `optimize-ios-ui` | "my animations feel sluggish", "fix the scroll jank", "where do I need haptics?" | up to 2: motion and haptics, performance |
| `audit-accessibility` | "audit my app for accessibility", "WCAG check" | accessibility |
| `integrate-platform` | "should I build a widget?", "bring my app to the Apple Watch" | platform |
| `craft-ios-ui` | "full UI pass", "make this feel Apple-native" | all 5 |

A review covers the changes on the current branch. Name a file, a folder, `staged`, `pr` or `all` for something else.

## What you get

Each finding has a severity (CRITICAL, HIGH, MEDIUM, LOW, NIT), a place in the code, what it costs the person using the app, the evidence, and the fix. On a diff, defects that were there before are listed apart. The definitions are in `references/review/01-finding-format.md`.

A review changes nothing in the project. A request to improve the UI applies the fixes and leaves taste, product behaviour and new integrations to you.

The agents read the source, and any screenshots or traces your session has. Ask for a driven review to have one of them run the app in a simulator.

Some things cannot be judged from the evidence at hand, and the report says so instead of calling them clean. Task flow needs a sequence, adaptive layout needs a size change, and speed needs a measurement. A Simulator cannot show haptic feel, real hitches, what VoiceOver does, or a launch crash that only devices have.

## Questions

**Which model runs this?** The one your session chooses. The plugin pins no model and no effort level.

**What if my app has its own design system?** It wins. A consistent system that differs from Apple's defaults is not a defect, and a `DESIGN.md` in the project is read as the record of it. It excuses no accessibility defect.

**Can I trust the APIs it suggests?** Models know recent Apple APIs badly, so the agents look each one up in the installed SDK, or in Apple's documentation, before it goes into a fix. `references/_scaffolding/version-floor-registry.md` holds the version each API needs and a list of names that do not exist, taken from Apple's symbol metadata and the shipping SDK.

## Reference library

`references/` is the plugin's knowledge, one domain to a folder: design, animation, interaction, haptics, accessibility, patterns, performance, platform, cross-platform, usability, review, exemplars and methodology. The exemplars are drafts: they were never compiled here. [`ARCHITECTURE.md`](ARCHITECTURE.md) says which file owns which rule.

## Acknowledgements

- [Impeccable](https://github.com/pbakaus/impeccable), Copyright 2025 Paul Bakaus, Apache-2.0: review method and evidence rules re-expressed, no text copied. From commit 3671d50: naming the simulator or device behind runtime evidence and what stayed untested, and the interrupted-gesture checks (`skill/reference/ios.md`, `skill/reference/harden.md`); addressing a simulator by UDID (`skill/reference/ios.md`); checking every capture before grading it (`skill/agents/impeccable-finish-reviewer.md`); the systemic-patterns entry and the platform-conformance checks (`skill/reference/audit.native.md`); reading `PRODUCT.md` and `DESIGN.md` (`skill/reference/init.md`, `crates/context/src/context.rs`); a brand face in display roles only (`skill/reference/ios.md`); and gating corpus label owners mechanically (`scripts/lib/utils.js`).
- [ehmo/platform-design-skills](https://github.com/ehmo/platform-design-skills), MIT: impeccable's `skill/reference/ios.md` is distilled from it, so the ideas above that come from that file trace back to this work.
- [VibeCurb](https://github.com/Yu-369/VibeCurb), Copyright (c) 2026 Yu-369, MIT: the motion choreography rules in `references/animation/07-motion-choreography.md`, curated and merged with this plugin's conventions.

## License

MIT
