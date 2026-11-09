---
name: craft-ios-ui
description: |-
  Comprehensive multi-agent Apple UI improvement. Dispatches craft-team-lead which orchestrates all 5 review specialists (apple-ui-reviewer, animation-haptics-engineer, accessibility-engineer, performance-engineer, platform-engineer) for a full audit -> plan -> apply cycle. The heavy-hitter skill. Use when the user wants the complete treatment: "make this feel like Apple built it", "full UI pass", "craft this to Apple quality", "make this world-class iOS UI". Takes 10-30 minutes depending on project size. Read-only review by default; applies findings only on explicit user approval.
---

# Craft iOS UI

The full Apple UI treatment. Five specialists review every dimension of the app's user interface and produce a unified improvement plan.

## Dispatch

This skill dispatches a single orchestrator, `craft-team-lead`, as `general-purpose` with its body inlined rather than through the plugin namespace: the lead needs the `Agent` tool to dispatch its team, and `Agent` access depends on runtime tool grants and nesting depth.

Resolve the plugin root first: `${CLAUDE_PLUGIN_ROOT}` is substituted with this plugin's install root when the skill loads (fallback: the parent of this skill's base directory, two levels up from `skills/craft-ios-ui/SKILL.md`). Every agent body and every `references/...` path the team lead and its specialists read resolves against that root, so pass it explicitly. Then dispatch:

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

**Design record (optional).** Look for `DESIGN.md` (or `Design.md`, `design.md`) at the project root, then in `.agents/context/`, then in `docs/`; the first found wins. When one exists, pass its frontmatter `colors` and `typography` tokens and its Do's and Don'ts section on the `DESIGN RECORD:` line; the team lead hands it to `apple-ui-reviewer` as the project's declared design system, so a choice the project documented is judged as respected coherence rather than an unexamined default. It never exempts an accessibility or correctness finding. The file is read-only and optional: this skill never writes or creates it, and a missing file is a no-op the report does not mention.

The team lead then dispatches all 5 review specialists the same way, each specialist's body inlined into a `general-purpose` dispatch (see "How this agent is dispatched" in `agents/craft-team-lead.md`):
1. `apple-ui-reviewer` -- HIG, Liquid Glass, typography, color, navigation, layout
2. `animation-haptics-engineer` -- motion, springs, haptic design, Reduce Motion
3. `accessibility-engineer` -- VoiceOver, Dynamic Type, contrast, motor, cognitive
4. `performance-engineer` -- body evaluation, scroll, images, rendering, launch
5. `platform-engineer` -- widgets, Live Activities, App Intents, system integration

## Process

1. **Reconnaissance** -- team lead maps the project
2. **Parallel dispatch** -- all 5 review specialists in parallel
3. **Merge** -- deduplicate, resolve conflicts, prioritize
4. **Report** -- unified findings organized by screen, with improvement plan
5. **User approval** -- the session presents the report; the user picks which findings to apply
6. **Apply** -- only with the user's explicit OK: the session dispatches `craft-team-lead` again, the same way, with an `APPROVED FINDINGS:` line carrying the approved findings in full. When the lead has no `Agent` tool (the fallback under Dispatch), the session applies them itself: directly on a small set, or through worktree-isolated agents with one non-overlapping file set each on a large one, reading every `git diff` before reporting

## Scope

Defaults to the entire project. Can be scoped to specific screens/directories.

## Output

Comprehensive report with:
- Executive summary
- The evidence mode and coverage as the report's first line, with the runtime target and the Untested union -- it bounds every verdict below it
- Per-dimension verdicts (visual, density and economy, usability and flow, adaptive layout, animation, haptics, accessibility, performance, platform)
- Findings organized by screen/flow
- Cross-cutting and systemic findings (`references/review/01-finding-format.md#systemic-patterns`)
- Platform integration opportunity map
- Prioritized improvement plan
- Praise for well-implemented patterns

## Finding format

Every finding in the merged report uses the canonical template in `references/review/01-finding-format.md` verbatim: its field names, severity scale, confidence classes, and dimension registry. That file's worked examples show what a correct finding looks like, and the team lead validates each specialist's output against it before merging. A finding that does not conform fails the report gate below -- send it back to the producing specialist, never patch it up silently.

## Report acceptance gate

Check the team lead's merged report against each item before presenting it to the user:

1. All 5 specialists reported, and each report has substance -- not a stub or an empty section list. A specialist that failed on both dispatches described below is instead named in the report as not reviewed.
2. Every finding follows `references/review/01-finding-format.md`: severity and confidence tags, a registry dimension, `File:` and `Current code:` whenever source is in scope, `Evidence:`, a verbatim-applicable `Suggested fix:`, and a `Reference:` citation.
3. The verdict table has all 10 rows (visual design, density and economy, usability and flow, adaptive layout, animation, haptics, accessibility, performance, platform integration, Overall), each with a verdict from that dimension's fixed vocabulary. Animation and haptics are two rows because they are two verdicts with two vocabularies. `NOT ASSESSED` is a legal value on the six evidence-bounded rows (usability and flow, adaptive layout, animation, haptics, accessibility, performance) and is carried through from the specialist unchanged -- never promoted to a clean verdict during synthesis. A dimension whose specialist failed on both dispatches carries `NOT REVIEWED (specialist failed)` in its rows instead; no other value fills them.
4. No finding appears twice -- duplicates flagged by multiple specialists are merged with both credited.
5. The improvement plan is ordered by severity, then effort; every plan item names the finding(s) it addresses.
6. Praise section present (empty is acceptable only for a genuinely weak codebase -- say so).

One failed item -> one re-dispatch to the offending agent with the concrete gap named; a second failure -> fix the report directly and note the correction. When item 1 fails because a specialist's report is missing, or came back empty, refused or errored, dispatch that specialist from the session by plugin name (with the `PLUGIN ROOT:`, `REFERENCES:` and scope lines, and the `DESIGN RECORD:` line for `apple-ui-reviewer`) and merge its findings in; if it fails there too, write `NOT REVIEWED (specialist failed)` in its verdict rows, say so in the first sentence of the executive summary, and write no CI artifact.

## When to use this vs. other skills

| Goal | Skill | Agents | Time |
|---|---|---|---|
| Design new UI | `design-ios` | 2 | 5-10 min |
| Review visual + motion + a11y | `review-ios-ui` | 3 | 5-15 min |
| Optimize motion + perf | `optimize-ios-ui` | 2 | 5-10 min |
| Deep accessibility-only audit | `audit-accessibility` | 1 | 5-10 min |
| System-integration audit | `integrate-platform` | 1 | 5-10 min |
| **The full treatment** | **`craft-ios-ui`** | **5 + lead** | **10-30 min** |

## Execution mode

The session picks the team lead's model, and the lead picks each specialist's; the plugin sets no model or effort level. When the review scope is small, run a specialist's review inline in the main context instead of dispatching a separate agent -- without weakening the read-only guarantee the reviewer agents carry. Shared mechanics: `references/_scaffolding/dispatch-protocol.md`.


## Review ledger (write it, without asking)

At the end of every run, write `.claude/apple-ui-craft/last-review.json` in the
REVIEWED repo, and read any existing one first to produce a delta report (NEW /
RESOLVED / STILL OPEN / REGRESSED / IMPROVED). Schema, matching rules, and the
two fields that stop a narrow run from erasing a wide one (`dimensions` and
`notAssessed`): `references/review/04-run-artifacts.md#review-ledger-schema-v1`.

A missing or unreadable ledger is an empty prior run, never an error. A ledger
from a different scope is not a prior run for this scope.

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

A project-wide sweep splits into evidence collection and grading. Dispatch mechanics: `references/_scaffolding/dispatch-protocol.md`. On an ordinary scope, run the standard dispatch above unchanged.

**Split of labor**

| Needs the whole scope in view | Fans out well |
|---|---|
| Scope decision, severity verdicts, finding dedup + conflict resolution, apply/no-apply judgment, final report synthesis | Recon inventory (map screens/views per scope, SwiftUI-vs-UIKit split, deployment target); per-screen evidence collection against each specialist's checklist; post-approval mechanical application of approved findings (worktree-isolated, one screen-set per agent) |

**Scoping the sweep (on top of what the protocol says a prompt carries)**
- Reference set per dimension from the ARCHITECTURE reference<->agent matrix + `references/_scaffolding/version-floor-registry.md`.
- When reviewing motion, translucency, or custom controls, inline the severity scale (CRITICAL/HIGH/MEDIUM/LOW/NIT) and the 11-row a11y/perf gate from `agents/apple-ui-reviewer.md` (sourced from `references/accessibility/05-motion-accessibility.md`, `references/patterns/01-gotchas-anti-patterns.md`, `references/performance/01-swiftui-rendering.md`).
- Phase map for the `craft-team-lead` orchestrator (dispatched as `general-purpose` with its body inlined -- see Dispatch above): Phase 1 recon, and any evidence sweep run ahead of the specialist reviews, fan out; the 5 specialist reviews (Process step 2) are dispatched as usual; merge and report (Process steps 3-4) stay with the team lead; the apply step (Process step 6, after user approval in step 5) fans out worktree-isolated.
