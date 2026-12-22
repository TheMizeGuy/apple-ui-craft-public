---
name: audit-accessibility
description: |-
  Deep standalone iOS accessibility audit via accessibility-engineer (VoiceOver, Dynamic Type through AX5, contrast, targets, Reduce Motion/Transparency, Switch/Voice Control, hearing/cognitive, WCAG 2.2). Use instead of review-ios-ui when accessibility is the whole ask.
---

# Audit Accessibility

## Dispatch

This skill dispatches one specialist, solo, with the full accessibility reference set. The plugin root is `${CLAUDE_PLUGIN_ROOT}`, substituted when the skill loads (fallback: two levels up from this skill's base directory). Every dispatch carries `PLUGIN ROOT: <root>` and `REFERENCES: <root>/references/`; without those lines the specialist reviews from memory.

```
apple-ui-craft:accessibility-engineer
   - Scope: all files in the audit scope
   - Must-read: references/accessibility/ (all files), references/design/03 + 04 + 06,
     references/patterns/01 (env-key injectability), references/_scaffolding/version-floor-registry.md
   - Audits: VoiceOver (labels, traits, grouping, custom actions, rotor), Dynamic Type
     (through AX5, reflow at isAccessibilitySize), visual (contrast, Reduce Motion,
     Reduce Transparency, Smart Invert, Dim Flashing Lights), motor (44pt targets,
     Switch Control, Voice Control, drag alternatives), hearing (captions, Live
     Captions, Sound Recognition), cognitive (AssistiveAccess, plain language)
```

Solo dispatch goes deeper than the review-ios-ui a11y lane: the engineer runs every check table
in `agents/accessibility-engineer.md` per screen and maps each finding to a WCAG 2.2 success
criterion with the correct level.

## Scope determination

| Arg | Meaning |
|---|---|
| empty / `diff` | Uncommitted + staged changes (default) |
| `staged` | Only staged files |
| `<file>` or `<directory>` | Specific target |
| `all` | Entire project (excluding generated code, Pods, build artifacts) |

## Output

- Accessibility verdict: INCLUSIVE / ADEQUATE / GAPS / EXCLUDING / NOT ASSESSED (no setting exercised and no assistive technology reached)
- The evidence mode with its runtime target, which accessibility settings were actually exercised, and an `Untested:` line. A setting that was not turned on is never OK: it is `not exercised` in the matrix, or named on the `Untested:` line when there is no matrix (`references/review/02-evidence-pipeline.md#configuration-coverage`). VoiceOver, Switch Control and Assistive Access read `not exercised (structure checked)` unless a device ran them (`references/review/02-evidence-pipeline.md#simulator-and-device`)
- Findings in the canonical format (`references/review/01-finding-format.md`), each carrying its `WCAG:` and `Who is affected:` lines
- Systemic patterns (`references/review/01-finding-format.md#systemic-patterns`), e.g. touch targets under 44pt across the tab bar and every list row
- Findings by screen, severity-tagged
- Runtime mode only: the Settings matrix, behavior under Reduce Motion, Reduce Transparency,
  Increase Contrast, Bold Text, AX text sizes, VoiceOver, Switch Control
- Whole-app audits only: Accessibility Nutrition Label readiness, which App Store accessibility claims the app could honestly make, and the finding blocking each one it cannot
- Top 3 priority actions

All findings are advisory. The user chooses what to apply.

## Execution mode

The session picks the model for each dispatch. When the scope is small and you did not write the change, you may run the audit inline, still read-only. Shared mechanics, and what an author who cannot dispatch reports: `references/_scaffolding/dispatch-protocol.md#dispatch-mechanics`.

## Review ledger (write it, without asking)

At the end of every run but a self-check, read any existing
`.claude/apple-ui-craft/last-review.json` in the REVIEWED repo, report the delta against it
(NEW / RESOLVED / STILL OPEN / REGRESSED / IMPROVED), and write the new one. Schema, matching
rules, and what counts as a prior run:
`references/review/04-run-artifacts.md#review-ledger-schema-v1`.

## Fanning out on a wide scope

An audit spanning many screens splits into an evidence sweep and a grading pass. Dispatch mechanics: `references/_scaffolding/dispatch-protocol.md`. On an ordinary scope, use the dispatch above.

**Split of labor**

| Needs the whole scope in view | Fans out well |
|---|---|
| Scope decision, severity verdicts, WCAG-level grading, finding dedup, final report synthesis | Per-screen a11y evidence collection against the engineer's 5-dimension check tables; VoiceOver label/trait/order inventory; contrast-pair computation sweeps; Dynamic Type breakpoint capture |

**Scoping the sweep (on top of what the protocol says a prompt carries)**
- Reference set: absolute paths of `references/accessibility/` + `references/_scaffolding/version-floor-registry.md`.
- Inline the severity scale and the relevant dimension tables from `agents/accessibility-engineer.md` -- its 5-dimension framework is the checklist the sweep collects evidence against.
- A sweep returns evidence. The `accessibility-engineer` forms the verdict.
