---
name: review-ios-ui
description: |-
  Review existing iOS UI code for Apple-native quality (HIG, Liquid Glass, task flow, adaptive layout, app icons) when requested. Dispatches apple-ui-reviewer, animation-haptics-engineer, and accessibility-engineer in parallel, on a diff those it can affect; use audit-accessibility instead when accessibility is the whole ask.
---

# Review iOS UI

## Dispatch

Up to 3 specialists run in parallel: all 3 on a file, directory or project scope; on a diff, read it first and dispatch each one whose `On a diff` line fits, or may fit. The report names any left out as unaffected, with the reason, and gives its dimensions no verdict. The plugin root is `${CLAUDE_PLUGIN_ROOT}`, substituted when the skill loads (fallback: two levels up from this skill's base directory). Every dispatch carries `PLUGIN ROOT: <root>` and `REFERENCES: <root>/references/`; without those lines the specialist reviews from memory.

```
1. apple-ui-craft:apple-ui-reviewer
   - Scope: all files in the review scope
   - Reviews: HIG, Liquid Glass, typography, color, SF Symbols, navigation, layout, micro-interactions, density and copy, flow, states, adaptive layout, and the app icon when icon artwork is in scope
   - On a diff: when anything the user sees, reads or steps through can change

2. apple-ui-craft:animation-haptics-engineer
   - Scope: same files
   - Reviews: spring parameters, animation purpose, haptic placement, Reduce Motion
   - On a diff: when an animation, transition, gesture or haptic can change, or a committed action is new

3. apple-ui-craft:accessibility-engineer
   - Scope: same files
   - Reviews: VoiceOver, Dynamic Type, contrast, touch targets, motor accessibility
   - On a diff: when a control, label, reading order, text size, color, target, motion or announcement can change
```

**Design record (optional).** Look for `DESIGN.md` (or `Design.md`, `design.md`) at the project root, then in `.agents/context/`, then in `docs/`; the first found wins. When one exists, pass its frontmatter `colors` and `typography` tokens and its Do's and Don'ts section on a `DESIGN RECORD:` line in the `apple-ui-reviewer` dispatch, as the project's declared design system, so a choice the project documented is judged as respected coherence rather than an unexamined default. It never exempts an accessibility or correctness finding. The file is optional and read-only here, and the report does not mention a missing one.

Then merge the findings:
- Every finding uses the field names and dimension strings in
  `references/review/01-finding-format.md`, because dedup and the verdict table key on them.
  Re-dispatch a non-conforming specialist rather than repairing its output by hand
- On a diff, keep pre-existing defects out of the counts and verdicts
  (`references/review/01-finding-format.md#origin-on-a-diff`)
- Deduplicate (e.g., touch targets flagged by both accessibility and UI reviewer)
- Downgrade any confidence class above what its evidence supports (`references/review/02-evidence-pipeline.md#confidence-calibration`)
- Union the specialists' `Untested:` lines; a claim one specialist covered on a device leaves the union
- Order by severity, grouped by screen/file
- If two specialists' recommendations conflict, present both with the trade-off named -- never silently pick one
- If the scope touches the `@main` App, a wrapper or modifier at or above the scene root, or the first screen, add one line to the report, because none of these three specialists checks it: "Launch path changed: run optimize-ios-ui (performance-engineer, launch-time impact) and launch a Release build on a physical device before upload (`references/performance/03-launch-memory-instruments.md#launch-crash-stack-exhaustion-at-first-render`)."

**Carry NOT ASSESSED through unchanged.** Promoting it to a clean verdict during the merge turns
an honest gap into a false assurance on exactly the class the evidence could not cover.

## Scope determination

| Arg | Meaning |
|---|---|
| empty / `diff` | Uncommitted + staged changes (default) |
| `staged` | Only staged files |
| `<file>` or `<directory>` | Specific target |
| `all` | Entire project (excluding generated code, Pods, build artifacts) |

## Output

Unified report with:
- The evidence mode and the coverage it produced (screens reached, states forced, configurations exercised) as the first line, naming the runtime target and closing with `Untested:` (`references/review/02-evidence-pipeline.md#simulator-and-device`) -- it bounds every verdict below it
- Per-dimension verdicts: HIG (APPLE-NATIVE/CLOSE/NEEDS WORK/GENERIC), Density and economy (EARNED/ACCEPTABLE/WASTEFUL/STRETCHED-PHONE), Usability and flow (COMPLETABLE/WORKABLE/OBSTRUCTED/BROKEN/NOT ASSESSED), Adaptive layout (ROBUST/ADEQUATE/FRAGILE/BROKEN/NOT ASSESSED), Animation (FLUID/ADEQUATE/STIFF/BROKEN/NOT ASSESSED), Haptics (INTENTIONAL/SPARSE/ABSENT/NOISY/NOT ASSESSED), Accessibility (INCLUSIVE/ADEQUATE/GAPS/EXCLUDING/NOT ASSESSED) -- animation and haptics are two independent verdicts; report both, never collapse them into one label
- Systemic patterns, when one defect recurs across files (`references/review/01-finding-format.md#systemic-patterns`), above the findings by file
- Findings organized by file/screen
- Concrete SwiftUI rewrites for every finding
- Top 3 priority actions

All findings are advisory. The user chooses what to apply.

## Execution mode

The session picks the model for each dispatch. When the scope is small and you did not write the change, you may run a specialist's review inline, still read-only. Shared mechanics, and what an author who cannot dispatch reports: `references/_scaffolding/dispatch-protocol.md#dispatch-mechanics`.

## Review ledger (write it, without asking)

At the end of every run but a self-check, read any existing
`.claude/apple-ui-craft/last-review.json` in the REVIEWED repo, report the delta against it
(NEW / RESOLVED / STILL OPEN / REGRESSED / IMPROVED), and write the new one. Schema, matching
rules, and what counts as a prior run:
`references/review/04-run-artifacts.md#review-ledger-schema-v1`.

## Fanning out on a wide scope

A scope too wide for one pass per dimension splits into an evidence sweep and a grading pass. Dispatch mechanics: `references/_scaffolding/dispatch-protocol.md`. On an ordinary scope, use the dispatch above.

**Split of labor**

| Needs the whole scope in view | Fans out well |
|---|---|
| Per-dimension verdicts, severity grading, finding dedup across dimensions, final report synthesis | Per-screen evidence sweeps (one agent per screen group): HIG deviations, contrast pairs, touch-target measurements, Dynamic Type breakpoints -- raw evidence tables for the session and the 3 specialists to grade |

**Scoping the sweep (on top of what the protocol says a prompt carries)**
- Each agent owns one screen group (non-overlapping) and gets the evidence-table format inline.
- Reference set: absolute paths of the review dimension's reference files + `references/_scaffolding/version-floor-registry.md`.
- Inline the severity scale (CRITICAL/HIGH/MEDIUM/LOW/NIT) and the 11-row a11y/perf gate from `agents/apple-ui-reviewer.md` (sourced from `references/accessibility/05-motion-accessibility.md`, `references/patterns/01-gotchas-anti-patterns.md`, `references/performance/01-swiftui-rendering.md`).
- An evidence sweep returns evidence. The specialists grade it, and the merge reconciles their severities.
