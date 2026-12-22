---
name: integrate-platform
description: |-
  Audit and plan iOS system integration via platform-engineer: widgets, Live Activities, Dynamic Island, Control Center, App Intents, Siri/Apple Intelligence, Spotlight, StandBy, TipKit, App Clips, extensions, and cross-platform reach (iPadOS, watchOS, tvOS, macOS, visionOS, CarPlay).
---

# Integrate Platform

## Dispatch

This skill dispatches one specialist, solo, with the full platform + cross-platform reference set. The plugin root is `${CLAUDE_PLUGIN_ROOT}`, substituted when the skill loads (fallback: two levels up from this skill's base directory). Every dispatch carries `PLUGIN ROOT: <root>` and `REFERENCES: <root>/references/`; without those lines the specialist reviews from memory.

```
apple-ui-craft:platform-engineer
   - Scope: entire project (integration is app-level, not per-file)
   - Must-read: references/platform/ (all files), references/cross-platform/ (all files),
     references/design/07 (navigation), references/_scaffolding/version-floor-registry.md
   - Audits: existing intents, widgets, activities, controls, extensions, entitlements
   - Maps: every untapped surface, ranked by user value vs build cost
```

## Process

1. **Census** -- inventory what the app already ships (extensions, Info.plist declarations,
   App Intents, widget bundles, activity types).
2. **Opportunity map** -- for each system surface the app does NOT use, state what it would
   do for THIS app specifically (not generic advice), with the required API family and floor.
3. **Ranked plan** -- order by user-visible value; each item names the reference file that
   specifies the implementation.

## Output

- Integration verdict: DEEPLY INTEGRATED / SURFACE-LEVEL / UNTAPPED / NOT APPLICABLE
- Findings in the canonical format (`references/review/01-finding-format.md`), each carrying its `Platform:` and `Availability:` lines. A MISSING integration is a recommendation, never a defect -- an app without a widget is not broken. HIGH is reserved for integration that exists and is wrong
- Where an integration is an ENTRY POINT, its correctness is a flow question: does the widget, Siri phrase, or Spotlight result land somewhere coherent when signed out or when the entity was deleted? (`references/usability/01-task-flows-and-journeys.md#1-name-the-task-before-reviewing-anything`)
- Existing-surface audit (what ships today, with correctness findings, severity-tagged)
- Opportunity map (surface -> what it does for this app -> APIs + floor -> effort)
- Cross-platform reach assessment (which platforms this app should exist on, and why)
- Top 3 priority integrations

All findings are advisory. The user chooses what to build.

## Execution mode

The session picks the model for each dispatch. When the scope is small and you did not write the integration, you may run the audit inline, still read-only. Shared mechanics, and what an author who cannot dispatch reports: `references/_scaffolding/dispatch-protocol.md#dispatch-mechanics`.

## Review ledger (write it, without asking)

At the end of every run but a self-check, read any existing
`.claude/apple-ui-craft/last-review.json` in the REVIEWED repo, report the delta against it
(NEW / RESOLVED / STILL OPEN / REGRESSED / IMPROVED), and write the new one. Schema, matching
rules, and what counts as a prior run:
`references/review/04-run-artifacts.md#review-ledger-schema-v1`.

## Fanning out on a wide scope

An app with many existing surfaces splits into a census and a ranking pass. Dispatch mechanics: `references/_scaffolding/dispatch-protocol.md`. On an ordinary scope, use the dispatch above.

**Split of labor**

| Needs the whole scope in view | Fans out well |
|---|---|
| Opportunity ranking, value-vs-cost judgment, integration plan synthesis, anything entitlement- or privacy-adjacent | Surface census (existing intents, widgets, activities, extensions, plist declarations); per-surface API-shape research from the approved opportunity list (framework, floor, required entitlements, minimal adoption checklist) |

**Scoping the sweep (on top of what the protocol says a prompt carries)**
- Reference set: absolute paths of `references/platform/` + `references/cross-platform/` + `references/_scaffolding/version-floor-registry.md`.
- A census returns evidence and research; ranking happens once, over the whole census. This skill stays advisory end to end: nothing it dispatches writes project files. Scaffolding is a separate task the user must ask for after the report.
