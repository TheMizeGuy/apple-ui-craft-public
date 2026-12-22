---
name: craft-ios-ui
description: |-
  Full multi-agent Apple UI pass via craft-team-lead (all 5 specialists: HIG/visual, animation/haptics, accessibility, performance, platform) for an audit -> plan -> apply cycle. Read-only by default; applies findings only on explicit user approval.
---

# Craft iOS UI

The full Apple UI treatment. Five specialists review every dimension of the app's user interface and produce a unified improvement plan.

## Dispatch

This skill dispatches a single orchestrator, `craft-team-lead`, as `general-purpose` with its body inlined rather than through the plugin namespace: the lead needs the `Agent` tool to dispatch its team, and `Agent` access depends on runtime tool grants and nesting depth.

The plugin root is `${CLAUDE_PLUGIN_ROOT}`, substituted when the skill loads (fallback: two levels up from this skill's base directory). The team lead and its specialists resolve every path against it, so pass it explicitly:

```
Agent({
  subagent_type: "general-purpose",
  prompt: "PLUGIN ROOT: <plugin root>
           REFERENCES: <plugin root>/references/
           <full contents of <plugin root>/agents/craft-team-lead.md>
           SCOPE: <the user's scope: files/screens or whole project>
           DESIGN RECORD: <the DESIGN.md excerpt below, or omit the line>"
})
```

If the lead reports that it has no `Agent` tool, do not dispatch it again: dispatch the five specialists from the session by plugin name (`apple-ui-craft:<agent>`, each with the same `PLUGIN ROOT:`, `REFERENCES:` and scope lines, and the `DESIGN RECORD:` line for `apple-ui-reviewer`), then merge and report as Phase 3 and the Output structure of `agents/craft-team-lead.md` describe.

**Design record (optional).** Look for `DESIGN.md` (or `Design.md`, `design.md`) at the project root, then in `.agents/context/`, then in `docs/`; the first found wins. When one exists, pass its frontmatter `colors` and `typography` tokens and its Do's and Don'ts section on the `DESIGN RECORD:` line; the team lead hands it to `apple-ui-reviewer` as the project's declared design system, so a choice the project documented is judged as respected coherence rather than an unexamined default. It never exempts an accessibility or correctness finding. The file is optional and read-only here, and the report does not mention a missing one.

The team lead then dispatches all 5 review specialists the same way, each specialist's body inlined into a `general-purpose` dispatch (see "How this agent is dispatched" in `agents/craft-team-lead.md`):
1. `apple-ui-reviewer` -- HIG, Liquid Glass, typography, color, navigation, layout
2. `animation-haptics-engineer` -- motion, springs, haptic design, Reduce Motion
3. `accessibility-engineer` -- VoiceOver, Dynamic Type, contrast, motor, cognitive
4. `performance-engineer` -- body evaluation, scroll, images, rendering, launch
5. `platform-engineer` -- widgets, Live Activities, App Intents, system integration

## Process

1. **Review** -- the team lead maps the project, dispatches the 5 specialists in parallel, merges, and reports
2. **User approval** -- the session presents the report; the user picks which findings to apply
3. **Apply** -- only with the user's explicit OK: the session dispatches `craft-team-lead` again, the same way, with an `APPROVED FINDINGS:` line carrying the approved findings in full. When the lead has no `Agent` tool (the fallback under Dispatch), the session applies them itself: directly on a small set, or through worktree-isolated agents with one non-overlapping file set each on a large one, reading every `git diff` before reporting

## Scope

Defaults to the entire project. Can be scoped to specific screens/directories; a diff belongs to `review-ios-ui` and `optimize-ios-ui`.

## Output

The report follows the Output structure of `agents/craft-team-lead.md`: the evidence mode and coverage first, then the summary, the verdict table, findings by screen, systemic findings, the platform opportunity map, the improvement plan, and praise.

## Finding format

Every finding in the merged report uses the canonical template in `references/review/01-finding-format.md` verbatim: its field names, severity scale, confidence classes, and dimension registry. The team lead validates each specialist's output against it before merging; a finding that does not conform goes back to the specialist that wrote it, never patched up silently.

## Report acceptance gate

Check the team lead's merged report against each item before presenting it to the user:

1. All 5 specialists reported, and each report has substance -- not a stub or an empty section list. A specialist that failed on both dispatches described below is instead named in the report as not reviewed.
2. Every finding follows `references/review/01-finding-format.md`: severity and confidence tags, a registry dimension, `File:` and `Current code:` whenever source is in scope, `Evidence:`, a verbatim-applicable `Suggested fix:`, and a `Reference:` line where a rule or threshold decided it.
3. The verdict table has all 10 rows (visual design, density and economy, usability and flow, adaptive layout, animation, haptics, accessibility, performance, platform integration, Overall), each with a verdict from that dimension's fixed vocabulary. Animation and haptics are two rows because they are two verdicts with two vocabularies. `NOT ASSESSED` is a legal value on the six evidence-bounded rows (usability and flow, adaptive layout, animation, haptics, accessibility, performance) and is carried through from the specialist unchanged -- never promoted to a clean verdict during synthesis. A dimension whose specialist failed on both dispatches carries `NOT REVIEWED (specialist failed)` in its rows instead; no other value fills them.
4. No finding appears twice -- duplicates flagged by multiple specialists are merged with both credited.
5. The improvement plan is ordered by severity, then effort; every plan item names the finding(s) it addresses.
6. Praise section present (empty is acceptable only for a genuinely weak codebase -- say so).

One failed item -> one re-dispatch to the offending agent with the concrete gap named; a second failure -> fix the report directly and note the correction. When item 1 fails because a specialist's report is missing, or came back empty, refused or errored, dispatch that specialist from the session by plugin name (with the `PLUGIN ROOT:`, `REFERENCES:` and scope lines, and the `DESIGN RECORD:` line for `apple-ui-reviewer`) and merge its findings in; if it fails there too, write `NOT REVIEWED (specialist failed)` in its verdict rows, say so in the first sentence of the executive summary, and write no CI artifact.

## When to use this vs. other skills

| Goal | Skill | Agents |
|---|---|---|
| Design new UI | `design-ios` | 2 |
| Review visual + motion + a11y, a diff included | `review-ios-ui` | up to 3 |
| Optimize motion + perf | `optimize-ios-ui` | up to 2 |
| Deep accessibility-only audit | `audit-accessibility` | 1 |
| System-integration audit | `integrate-platform` | 1 |
| **The full treatment** | **`craft-ios-ui`** | **5 + lead** |

## Execution mode

The session picks the team lead's model, and the lead picks each specialist's. When the scope is small and you did not write the change, you may run a specialist's review inline, still read-only. Shared mechanics, and what an author who cannot dispatch reports: `references/_scaffolding/dispatch-protocol.md#dispatch-mechanics`.

## Review ledger (write it, without asking)

At the end of every run but a self-check, read any existing
`.claude/apple-ui-craft/last-review.json` in the REVIEWED repo, report the delta against it
(NEW / RESOLVED / STILL OPEN / REGRESSED / IMPROVED), and write the new one. Schema, matching
rules, and what counts as a prior run:
`references/review/04-run-artifacts.md#review-ledger-schema-v1`.

## CI verdict artifact (on request only)

`craft-ios-ui` is the ONLY skill that may write the CI artifact, because it is
the only one that runs every specialist and can therefore fill the required
verdict set honestly. Write it when the user asks for it, to
`.claude/apple-ui-craft-artifacts/<short-sha>.json`, bound to the last commit
that touched a UI-adjacent path and NOT to HEAD.

Never pad an artifact with invented verdicts to satisfy the schema. A dimension
the evidence could not reach is `NOT_ASSESSED`, which fails the gate on purpose.
Contract: `references/review/04-run-artifacts.md#ci-verdict-artifact-schema-v1`;
adoption guide: `ci/README.md`.

## Fanning out on a wide scope

A project-wide sweep splits into evidence collection and grading. Dispatch mechanics: `references/_scaffolding/dispatch-protocol.md`. On an ordinary scope, use the dispatch above.

**Split of labor**

| Needs the whole scope in view | Fans out well |
|---|---|
| Scope decision, severity verdicts, finding dedup + conflict resolution, apply/no-apply judgment, final report synthesis | Recon inventory (map screens/views per scope, SwiftUI-vs-UIKit split, deployment target); per-screen evidence collection against each specialist's checklist; post-approval mechanical application of approved findings (worktree-isolated, one screen-set per agent) |

**Scoping the sweep (on top of what the protocol says a prompt carries)**
- Reference set per dimension from the ARCHITECTURE reference<->agent matrix + `references/_scaffolding/version-floor-registry.md`.
- When reviewing motion, translucency, or custom controls, inline the severity scale (CRITICAL/HIGH/MEDIUM/LOW/NIT) and the 11-row a11y/perf gate from `agents/apple-ui-reviewer.md` (sourced from `references/accessibility/05-motion-accessibility.md`, `references/patterns/01-gotchas-anti-patterns.md`, `references/performance/01-swiftui-rendering.md`).
- `agents/craft-team-lead.md` says which phases fan out.
