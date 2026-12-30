# Changelog

All notable changes to `apple-ui-craft` are documented here.

## 0.9.2 -- 2026-12-30

- Reviewers no longer typecheck a suggested fix unless the dispatch says the machine may be used for it. A finding says when its code was not typechecked, and whoever applies it does that.
- `apple-ui-architect` skips its typecheck where the project's or the user's rules keep agents from compiling. It then gives the command still to run, and `design-ios` runs it where that is allowed or names it as still to do.

## 0.9.1 -- 2026-12-29

Documentation and one row of a reference: the plugin works as it did in 0.9.0.

- `references/design/09-swift-charts.md`: the row on two y-axes in one plot is written anew. Its wording came from a skill that ships with Claude Code and is not ours to license.
- The README shows a finding from a recorded review, says how much the reviewer found in the last two test runs and where it fell short, and says what has never been measured. It names the six agents and links the two optional tools. In the public repository it asks for an issue instead of a pull request, because each release overwrites the files there.
- `tests/README.md` lists all ten test runs in one table. Only run 6 meets the pass mark. It says why runs 9 and 10, the ones of 0.9.0, do not, what their unmatched findings are, and that the findings of the two 0.7.3 runs were not kept.

## 0.9.0 -- 2026-12-22

How a run goes:

- When the request names nothing, a review covers the current branch against its merge base, uncommitted and untracked files included. `pr` is a scope of its own.
- When the session checks its own change, or you asked to improve the UI, it fixes what is real instead of asking which findings to apply. A request to review still changes nothing.
- Reviewers work from the source and from captures the session took. They build, boot a simulator or run a test only when you ask for a driven review, and then one of them gets one simulator.
- `craft-ios-ui` sends the five reviewers itself and merges their answers. The `craft-team-lead` agent is gone.
- A design that will go through `review-ios-ui` gets its accessibility audit there, not twice.
- A finding gives the fix in a sentence or two, with code only where that leaves the change open. A defect that recurs is written once, with every place. When a dispatch asks for another shape, the agent gives that shape.

Severity, because projects hold a merge on CRITICAL and HIGH:

- A grade follows what the person using the app loses on a path they really take. Where two references grade one defect differently, the scale in `references/review/01-finding-format.md` decides, and several pairs that did now agree.
- Touch targets follow Apple's two numbers: HIGH under 28pt, MEDIUM from 28 to 44pt. They were CRITICAL under 44.
- Text that fails contrast or clips at accessibility sizes is HIGH, and CRITICAL only when required text or a control is out of reach.
- MEDIUM, no longer HIGH: a committed action with no haptic. Glass in the content layer is MEDIUM until it costs legibility, and a card or an overlay without glass is no longer a defect worth more than LOW.
- A launch-path change is no finding where a project test measures that path and is green.
- Source alone can prove a failing accessibility or performance verdict. A clean one still needs the settings exercised or a device trace, and is NOT ASSESSED otherwise.

Corrected:

- iOS 27.1, 27.2 and 27.3 have shipped, so the iPhone Duo APIs and the others are ordinary availability gates, on every platform the SDK lists. The expanded tracking prompt has its shipped name.
- System switches, sliders and pickers play their own haptics: a second one is the finding, a missing one is not.
- Reduce Transparency needs a fallback only for translucency the app draws itself, because `glassEffect` and `Material` adapt alone.
- In SwiftUI, `.clipShape` and then `.shadow` on one view is right. The height of a uniform list row scales with type.
- Quick actions arrive in `windowScene(_:performActionFor:completionHandler:)`, and in the connection options on a cold launch.
- Element frames come from `axe describe-ui`: the `snapshot_ui` tool of XcodeBuildMCP does not return them.
- Agents look an API up in the installed SDK first. `ctx7` and Apple's documentation explain it, and stand in where there is no SDK.

Measured: two blind runs over the test corpus give recall 0.875 and 0.917, as 0.8.0 did, with 22 and 23 findings at CRITICAL or HIGH where 0.8.0 had 26 and 26. Precision is 0.457 and 0.537 (0.553 and 0.564): it reports more small things (`tests/README.md`, runs 9 and 10).

Smaller:

- The six skills are 9 KB together, down from 42, and share one page, `references/_scaffolding/dispatch-protocol.md`. The agents are about 30% shorter and list no MCP tools.
- Gone, because nothing used them: the review ledger, the CI verdict gate in `ci/`, the memory query, and `USAGE.md`, whose useful parts are in the README.

## 0.8.1 -- 2026-12-21

- A finding carries a `Reference:` line only when a rule or threshold decided it. One the code, a capture or a measurement proves carries that evidence instead, and a section is never looked up afterwards to fill the field. In past runs that search came late and some of the citations did not say what the finding claimed.
- Scoring runs still ask for a reference on every finding, because the scorer pairs by it.

## 0.8.0 -- 2026-12-21

- A review of a diff is staffed by what the diff can affect: `review-ios-ui` and `optimize-ios-ui` send only those specialists and name the rest as unaffected. The author of a change no longer reviews it alone.
- Findings on a diff say whether the change introduced them. Older defects are listed separately and never set a verdict.
- SMOOTH and ADEQUATE performance verdicts need a device trace; a source-only review returns NOT ASSESSED with its finding counts.
- Agents may set the simulator their tools need. Accessibility audits drop tables they could not fill.
- Copy that repeats its neighbour is a finding, with deletion as the fix, except where values can differ by row or the system repeats a title.
- The Liquid Glass reference says how scroll edges can draw differently on iOS 27 and marks what Apple does not document. From source alone that is an open question, never a finding.
- Two blind runs over the corpus are recorded in `tests/README.md`: recall 0.875 and 0.917, precision 0.553 and 0.564, both clean controls within tolerance. The previous text read 0.917 and 0.917, 0.595 and 0.550 with the same prompt on the same day.

## 0.7.3 -- 2026-12-21

- API checks use the Context7 CLI. The architect and the five review agents verify an API with `ctx7 docs <library ID> "<API shape>"` in Bash, where they named an MCP tool that many sessions do not have. When `ctx7` is not installed or finds nothing, the floor registry, `methodology/04` and Apple's DocC symbol JSON verify an API as before. The `mcp__context7__*` names leave all seven agents' `tools:` lines.

## 0.7.2 -- 2026-12-09

Unhobbling pass over always-loaded skill and agent frontmatter listings.

- Removed proactive mandatory dispatch instructions from `design-ios`, `review-ios-ui`, and `optimize-ios-ui` skill descriptions so the harness no longer triggers multi-agent reviews or architectural rewrites unasked on ordinary SwiftUI edits.
- Tightened all six skill descriptions and all seven agent descriptions (dropping repetitive trigger-phrase enumerations while preserving every routing boundary and tool grant), cutting always-loaded listing text by 61% (8,234 B to 3,227 B) without touching agent bodies, references, or corpus labels.

## 0.7.1 -- 2026-11-09

A prompt audit for the fable model class, which reads instructions closely and applies them as written. A dispatch that comes back empty, refused or errored has a path, tool and verification wording holds when a dispatch lacks a tool, and files that disagreed now agree. Three blind runs are recorded, and the runbook prompt asks for the reference citation the scorer pairs on.

- Harness mismatches. Mapping a project and resolving `references/` name no tool a `general-purpose` dispatch lacks: the team lead, the architect and the five review agents list, search and read with the search tools the dispatch has, or `grep`, `find` and `ls` through Bash, where they named Glob and Grep (`craft-ios-ui` runs the lead and all five specialists as `general-purpose`). API currency no longer depends on an optional server: the five review agents and the architect verify an API with Context7 when it is in the session, otherwise with the floor registry, `methodology/04` and Apple's DocC symbol JSON (the architect also with a `build_sim` that compiles). An API nothing verifies stays out of the code, and a `Suggested fix:` then uses a verified alternative or states a specific direction; a PHANTOM API is never emitted, as before. ARCHITECTURE's matrix adds `methodology/04` to the four specialist rows that now read it. `review/02` and USAGE say which XcodeBuildMCP workflows a driven sequence needs (`ui-automation` for `tap`, `swipe`, `gesture` and `button`, off by default; `simulator-management` for `set_sim_appearance`), and a sequence the run could not drive goes on the `Untested:` line.
- Defects. The team lead no longer tells itself to present the report to the user and wait for approval, which a dispatched agent cannot do: the session presents it, and applying approved findings is a second dispatch of the lead with an `APPROVED FINDINGS:` line, which skips Phases 1 to 4 (`craft-ios-ui` Process steps 5 and 6). `dispatch-protocol.md#reading-what-comes-back` covers a dispatch that brings back nothing (a refusal, an empty or cut-off message, an error): one re-dispatch, after a refusal on the model the session's rules choose, then the work taken over or, by a dispatcher that does not review, the dimension reported not reviewed; a verdict is never filled in. The lead marks a specialist that failed twice `NOT REVIEWED (specialist failed)` instead of reviewing in its place; `craft-ios-ui` then runs that specialist from the session, carries the value through its gate if it fails again, and writes no CI artifact. When the lead has no `Agent` tool, the session dispatches the five specialists by plugin name, merges, and applies approved findings itself. A dispatched agent's output goes in its final message whatever its length, and captures go in a run directory outside the reviewed repository (`review/02`). The confidence cap is applied by whoever merges -- the team lead, `review-ios-ui`, `optimize-ios-ui` -- since no verifier agent exists. Fan-out sizes the team before dispatch and states the count, with several related screens to an agent and inside any ceiling the session sets. `accessibility-engineer`'s Reduce Motion grep no longer stops at 20 sites.
- Contradictions. `accessibility-engineer`'s summary table uses the registry dimension names, which the merge and the CI schema enum require, and the agent states them verbatim as the other specialists do; its "Three calibrations" now says four, the count that follows. `review/01`'s `Who is affected:` values include `hearing`, its `Reference:` row no longer points at a numbered hard rule the agents do not have, and an anti-pattern row names the merge instead of a verifier. `performance-engineer` maps its seven audit areas onto its three registry dimensions and reads `interaction/01` for frame pacing; ARCHITECTURE's matrix drops `animation/01` from that row, since its cost table is a copy of the one `performance/01` owns. `platform-engineer` names `design/07` and `design/14`, which the matrix already listed. `design-ios` asks for a preview per state and hard configuration, as the architect does. USAGE's FAQ says `design-ios` writes the code a request asks for without a separate approval step, and ARCHITECTURE says the lead and `craft-ios-ui` read its matrix at runtime.
- Fit for literal reading. The bare "No AI slop." in `animation-haptics-engineer`, `performance-engineer`, `platform-engineer` and `accessibility-engineer` states the behaviour it stands for: findings and verdicts stated plainly, without preamble or hedging, ending on the last template section rather than a recap.
- Measurement. Three blind runs (2026-11-09, 17 fixtures, 24 labels, Source mode, plugin 0.7.0 with the reviewer, references, fixtures and scorer unchanged since run 2), recorded in `tests/README.md` with their findings in `tests/corpus/`, all dispatched in parallel from one session as the plugin's `apple-ui-reviewer`: run 3 (model class fable) matched 18 of 24 (recall 0.750, precision 0.545), run 4 (model class fable) 22 (recall 0.917, precision 0.733), and run 5 (model class opus) 23 (recall 0.958, precision 0.742), each with no finding on either clean control. Run 3's numbers are a pairing failure: the runbook prompt named eight keys and none for the reference citation, run 3 emitted no `references/...` citation, and the owner-section pass paired nothing, although it filed a finding on each labelled construct. The runbook prompt now asks for a `reference` key, the owner-section pass reads that field (`tests/harness/score-review.mjs`, with a selftest case), and the answer key carries it on every finding. No threshold, pass order or matching rule changed, and the reviewer, the labels and the fixtures did not change for it; the next run measures this state. Run 6, made after these changes from the 0.7.1 tree (model class fable, the nine-key prompt), matched 22 of 24 (recall 0.917, precision 0.846) with no finding on either clean control: the first recorded run the scorer passes on both thresholds, with every finding carrying a `reference`.

## 0.7.0 -- 2026-10-26

Runtime evidence says where it came from. A Simulator run names itself and lists what it could not show, every capture is checked before it is graded, and the corpus labels the platform-conformance checks for the first time.

- Simulator and device (`review/02`): the Runtime mode no longer claims everything on any target. Haptic feel, real hitches, display cadence, the device-only launch crash, VoiceOver, Switch Control and Assistive Access behaviour, and system interruptions mid-gesture need a device. Reports name the target, close coverage with an `Untested:` line, and keep the bare `Runtime` token in the review ledger and the CI artifact, whose schemas are unchanged. On Simulator evidence the haptics verdict rests on placement read from source and haptic feel is Untested. The capture row that sent VoiceOver to environment overrides is corrected: Apple says VoiceOver, Switch Control and Assistive Access do not run on the Simulator, so on a Simulator their cells read `not exercised (structure checked)`.
- `simctl` calls address the simulator by UDID; with several booted, `booted` picks one of them.
- Capture validity (`review/02`): a blank, wrong-screen, wrong-configuration, mid-transition or obstructed capture is recaptured once, then recorded not exercised and never graded.
- Contrast ratios print to two decimals and are never rounded up to the threshold: 4.46:1 fails 4.5:1.
- Systemic patterns (`review/01`): one entry names a defect recurring across files and its single structural fix; every instance stays a finding, and the ledger and CI artifact are unchanged. `review-ios-ui` and `audit-accessibility` carry the entry; `craft-team-lead` and `craft-ios-ui` fold it into their section, renamed "Cross-cutting and systemic findings".
- The specialist lanes with a Runtime mode (`accessibility-engineer`, `animation-haptics-engineer`, `performance-engineer`, `platform-engineer`) name their target and emit an `Untested:` line; the team lead and the reviewing skills report the union. `animation-haptics-engineer`'s "Test on device" rule becomes "Name the target".
- `review-ios-ui` and `craft-ios-ui` read `DESIGN.md` when a project has one (read-only, optional; root, then `.agents/context/`, then `docs/`) and pass its tokens to `apple-ui-reviewer`, so a documented choice is judged as respected coherence rather than a default. It never exempts an accessibility or correctness finding.
- Platform conformance: `apple-ui-reviewer` names look-alike controls, a `Menu` or menu-style `Picker` whose label is a row's text block left on the automatic style (on iOS 26+ the system draws its tinted menu capsule around the content, and an app rebuilt with Xcode 27 cannot opt out; `.menuStyle(.button)` with `.buttonStyle(.plain)` on the `Menu` itself is the fix, and the default chrome stays right on a control-sized `Label`), drag state that strands on cancellation, dead swipe-to-dismiss, content under the safe area and a second icon set; the GENERIC verdict states its one-question test. Owners gain severity rows (`interaction/03`, `interaction/06`, `patterns/05`, `usability/03`, `usability/05`, `design/04`, `design/05`). The team lead names the merge owner for a stranded drag and a system-control look-alike. `usability/03`'s tabbed model reads three to five areas, as `design/07` and the reviewer already did.
- Corpus: conformance fixtures, a clean control, and labels in new ruleRef areas (conformance, color). `tests/check-references.mjs` resolves every label owner, lists every fixture and checks ruleRef areas; `tests/harness/blind-copy.mjs` makes a blind run possible. `tests/README.md` states the clean-control tolerance as `labels.json` does: at most one incidental finding. `run-all.sh` scores the answer key at recall and precision 1, so a label added without its by-the-book finding fails. Every fixture typechecks on its own against the iOS Simulator SDK. The scorer gains an owner-section pass between the ruleRef and title passes: a finding that cites the label's owner section within eight lines of the labelled line pairs with it, nearest line first, so a reviewer that writes its own titles is scored on what it found; every pass runs for every label before the next. Two blind runs (2026-10-26, 17 fixtures, model class opus, Source mode), both recorded in `tests/README.md` with their findings in `tests/corpus/`: run 1, over 23 labels before the clean-control corrections, scored 14 matched (recall 0.609, precision 0.467) with the scorer of the day and 19 (recall 0.826, precision 0.633) with the owner-section pass, and its four incidental findings on the two clean controls were real fixture defects, corrected in this release; run 2, over the shipped 24 labels after the corrections and the menu-chrome rule, with nothing edited against run 1's misses, scored 17 matched (recall 0.708, precision 0.630) with the old scorer and 21 (recall 0.875, precision 0.778) with the current one, both clean controls at zero. Run 2 is the baseline for the shipped corpus; the three misses left are one filed under a different section of the owner file and two second labels covered inside one finding.
- `design-ios` reads `PRODUCT.md` and `DESIGN.md` when a project has them (read-only, optional), and its Stage 2 prompt template gives way to the one sentence that already required the code, the deployment target and the scope. The architect's colour rule no longer tells it to write a colour literal its own gate rejects, and its custom-font rule names the real initializer, `Font.custom(_:size:relativeTo:)`.
- A brand face takes display roles and SF carries body, labels and controls, as a greenfield default (`design/03`, the architect). A project design system or `DESIGN.md` that sets its face on body text wins.
- `design/03`, `usability/05`, `accessibility/02`, the architect and `apple-ui-reviewer` stop calling `Font.custom(_:size:)` non-scaling: Apple documents that it scales with the body text style. The defect is `custom(_:fixedSize:)` or `.system(size:)` on text, and `custom(_:size:)` without `relativeTo:` in a non-body role, which grows at body's rate instead of its role's. `usability/05`'s type grep now catches the `.custom(` and `fixedSize:` forms it missed.
- Counts no gate checked leave the manifests, README, USAGE, ARCHITECTURE, CLAUDE.md, ci/README and tests/README; ARCHITECTURE keeps the reference inventory, with its regenerate command. ARCHITECTURE's tree gains the missing `review/04-run-artifacts.md`.
- Acknowledgements (README): ideas re-expressed from impeccable (Apache-2.0, Copyright 2025 Paul Bakaus) and, through it, ehmo/platform-design-skills (MIT), with no text copied; the VibeCurb (MIT) motion choreography source is listed there too.

## 0.6.6 -- 2026-10-10

Serena was retired on 2026-10-09, and the plugin no longer names it.

- The `mcp__plugin_serena_serena__*` tool names leave all seven agents' `tools:` lines. A tool name with no server behind it was dropped at load, so no grant changes in practice.
- Mapping a project reads "with Glob, Grep and Read" in `craft-team-lead`, `apple-ui-reviewer`, `apple-ui-architect`, `accessibility-engineer` and `platform-engineer`, where it read "serena when it is available and helps". The rule that a specialist works from a map its dispatch already carries is unchanged.
- `README.md` (Backed by), `USAGE.md` (the intro and the FAQ row), the architect's description and the `plugin.json` description no longer list serena among the optional tools.

## 0.6.5 -- 2026-10-04

Five severity and dispatch rules that two files stated differently now read the same everywhere.

- `design-ios` follows `references/_scaffolding/dispatch-protocol.md#reading-what-comes-back`: a failed verification check gets one re-dispatch with the gap named, and on a second miss the session finishes the work itself, as `craft-ios-ui` does, instead of escalating the miss to the user.
- Reduce Motion tiers follow their owner. `apple-ui-reviewer`'s accessibility gate keeps its HIGH floor and CRITICAL rows and takes two tiers from `accessibility/05-motion-accessibility.md#severity-guide`: any ungated looping animation is CRITICAL, and an ungated decorative flourish is MEDIUM. `accessibility-engineer`'s Reduce Motion row gains the same MEDIUM tier.
- A compile failure is HIGH. `interaction/06` (a `reorderContainer` below its floor, a phantom `apply`), `methodology/02` (a get-only environment key injection) and `platform/07` (`WebView` as the only implementation below iOS 26) drop from CRITICAL to HIGH, matching `exemplars/01`, `patterns/10` and `patterns/01`; `methodology/03` defers compile-breaking bugs to the owning file without filing them under CRITICAL.
- `usability/04` grades a missing haptic on a consequential action HIGH, as `review/01`'s severity scale does.
- A disabled submit is allowed when the form says what is missing. `usability/02` forbids disabling only as the sole signal of incompleteness, matching its own anti-pattern row, `usability/04` section 6 and the `patterns/02` forms recipe; `patterns/09`'s sign-in button carries the same condition.

## 0.6.4 -- 2026-10-04

Files that disagreed on the same point now agree, severity grades follow the file that owns them, and history notes give way to the rules they explained.

- Severity follows its owners. `patterns/07` grades a cold permission or review prompt HIGH, as `review/01` and every other reference do. `methodology/02` grades a missing `#Preview` MEDIUM in both its severity guide and its anti-pattern row, since CRITICAL means a user-facing break and fails the CI gate. `patterns/01` sends Reduce Motion gaps to the tiers in `accessibility/05-motion-accessibility.md#severity-guide` instead of grading every gap CRITICAL, and no longer cites WCAG 2.3.3, an AAA criterion, as the violation.
- One finding format. `craft-ios-ui` drops its own worked example and four-part gate and checks the merged report against `references/review/01-finding-format.md`; its verdict list names animation and haptics separately, as its gate already did. `apple-ui-reviewer` and `USAGE.md` tag praise `[PRAISE]`, not `[+]`, and a finding cites `references/` always.
- Registry names verbatim. `accessibility-engineer`'s fifth dimension heading reads "Cognitive and hearing accessibility" and `performance-engineer`'s summary table uses the three registry names, which the CI schema enum requires. `review/04` says the schema's `dimension` enum carries the full registry; only the `verdicts` keys are coarser. `accessibility-engineer`'s read list names `08-wcag-2-2-mapping.md`.
- Preview injectability agrees across files: six writable keys, `accessibilityPrefersCrossFadeTransitions` included (`methodology/02`), and injecting a get-only key fails to compile rather than silently doing nothing (`accessibility/03`). `accessibility/05` dates `.task(name:file:line:)` to iOS 15.0, as the registry does; only the `executorPreference:` overload is 26.4.
- `craft-team-lead`'s fan-out map uses its own phases (no Phase 2 "evidence collection", no Phase 5), and `craft-ios-ui`'s phase map matches it. `apple-ui-architect`'s preview gloss points at step 6. `design-ios` accepts the one-line "none applies" form the architect writes for a lone component or a stateless view.
- Past-tense incident notes, a dated authorship stamp on the live-badge ban (now "off by default"), and "an earlier version of this log" corrections give way to the current rule in `dispatch-protocol.md`, `apple-ui-reviewer`, `craft-team-lead`, `patterns/01`, `patterns/02`, `exemplars/03` and `methodology/04`. The architect and the team lead state their no-slop rule positively.

## 0.6.3 -- 2026-10-02

Older-model residue is gone from the agents, and the model-naming rule is now checked on every change rather than only at mirror time.

- The memory step is optional everywhere. `craft-team-lead`, `apple-ui-reviewer`, `accessibility-engineer`, `platform-engineer` and `apple-ui-architect` drop their inlined `goodmem_memories_retrieve` call blocks (fixed result size, reranker, space list): when a memory tool is configured, one query is optional, and the space IDs live in one new section, `references/_scaffolding/dispatch-protocol.md#optional-memory-query`. `accessibility-engineer` had no guard on the step before.
- Mapping the project no longer opens with "Activate serena". The team lead maps once and passes the map to every specialist; a specialist whose dispatch carries a map works from it, and serena is used when it is available and helps.
- `TodoWrite` is gone from every agent's `tools:` line; the task tools replaced it and current models are not offered it.
- The agent openers drop invented experience ("decades", "every major iOS redesign since iOS 7", "since the original iPhone", "Your taste is earned", "These aren't guidelines. They're convictions."); each keeps its scope and how it judges the work.
- `design-ios` no longer stops to ask when scope is unclear: it designs the most likely reading, states the assumption in the dispatch and the result, and asks first only when the readings would produce materially different designs.
- `tests/run-all.sh` gains a model-naming gate: no versioned or dated model ID, no model class followed by a version number, no `model:` pin, anywhere outside `CHANGELOG.md` (dated IDs are refused there too). The mirror scrub gate gains the same `versioned model names` row; its old dated-ID row let versioned names through. The mirror's emoji row now runs on perl, because the BSD grep on macOS has no `-P` and the row passed vacuously.

## 0.6.2 -- 2026-09-29

A device-only launch crash is now designed out and reviewed for: SwiftUI running the main thread out of stack while building the first frame, which passes Debug builds, Release on the Simulator and archives, then crashes on users' phones.

- `references/performance/03-launch-memory-instruments.md` gains "Launch crash: stack exhaustion at first render": the crash signature, the three stack consumers (AttributeGraph naming any attribute type of 8,192 B or more, `ModifiedContent` nesting decoded at runtime on device Release builds, native `_makeView` depth from modifiers wrapped around the root), launch-path rules with a worked root view, and a runtime-measuring guard. Three anti-pattern rows and a CRITICAL severity line cover it.
- `performance-engineer` checks the root and first screen against that budget under launch-time impact, CRITICAL when a root change ships without a device Release launch.
- `apple-ui-architect` keeps the app root shallow by construction: observers on a zero-size sibling, heavy overlay content behind a nominal `View`, long modifier runs as one `ViewModifier`. Its read scope now includes the launch-crash section of `performance/03`.
- `review-ios-ui` adds a launch-path line to its report whenever the scope touches the app root or first screen, since its three specialists do not check it; `methodology/01`'s stored-closure rule names the launch-path size boundary as its one exception.

## 0.6.1 -- 2026-09-25

The dispatch notes are in plain words: no model version, no leftover control-layer wording, and no all-caps refusal in the team lead. Dispatch mechanics are unchanged.

- `craft-team-lead` drops its sequential-wave fallback for the harness session reset on parallel subagent spawns (anthropics/claude-code#44753); that issue closed on 2026-04-11.
- The dispatch notes name no model version: the six skills, the dispatch protocol, and the docs say the session picks the model per dispatch and stop there. The skills no longer forbid `model:` on a dispatch, since choosing a model per dispatch is exactly the session's call; the plugin still sets none and pins no effort.
- `references/_scaffolding/conductor-dispatch-protocol.md` is renamed `dispatch-protocol.md` and rewritten as plain mechanics. It now says which skills dispatch by plugin name and why `craft-ios-ui` goes through `general-purpose` (the team lead needs the `Agent` tool), and it explains judgment by where the whole picture is rather than by who holds it. `tests/check-references.mjs` resolves the old name through the rename for release history only.
- `craft-team-lead` and `craft-ios-ui` drop the "established orchestration contract" wording and the all-caps refusal: the lead states why it is dispatched as `general-purpose` and, without the `Agent` tool, tells the caller instead of refusing. The split-of-labor tables head their left column "Needs the whole scope in view", and two lines that contradicted the specialists grading their own dimension are gone.
- The Agent-tool reason for a `general-purpose` dispatch is now given for the team lead only. The dispatch protocol, `craft-team-lead` and ARCHITECTURE add that the lead inlines each specialist under `general-purpose` too, which drops the specialist's read-only tool grant, so the specialist's own read-only rule travels in its inlined body. Dispatch mechanics are unchanged.
- The version-lockstep gate in `tests/run-all.sh` fails when a `## Unreleased` heading sits below the newest release entry, so a version bump cannot leave released changes filed under Unreleased; a release folds that section into its own entry.

## 0.6.0 -- 2026-09-22

### iOS 27 is current, the app icon is a first-class craft, and every area was scored by Jev

iOS 27.0 shipped on 2026-09-14 with Xcode 27 and Swift 6.4. The library had last been verified on 2026-07-03, when iOS 27 was a developer beta, so it quarantined iOS 27 symbols behind `// SDK-verify`, kept them out of primary examples, and called iOS 26 the shipping baseline. This release brings every domain current, adds an app-icon craft layer, and records how both were checked.

**How it was checked.** Ten research passes re-derived the iOS 27 delta per domain from Apple's DocC symbol metadata (`introducedAt`, `beta`, `deprecatedAt`), the iOS 27 and Xcode 27 release notes, WWDC26 sessions and HIG change logs: 306 verified items, plus 57 verified app-icon facts. Eight writers and the lead rewrote the library against them, and ten verifiers re-checked every changed line against DocC (and against `xcrun actool` for the icon schema), which caught and fixed some 60 errors before release. TypeSafe Jev (`jev-1.13.0`) scored all ~1,480 sections of the shipped markdown with calibrated yes/no judgments, before and after:

| Jev measure | Before | After |
|---|--:|--:|
| iOS 27 items covered in their owning file | 29 / 306 | 296 / 306 |
| Verified app-icon facts covered | 3 / 57 | 56 / 57 |
| HIG topics covered | 111 / 125 | 116 / 125 |
| Sections treating iOS 27.0 as beta or unconfirmed | 24 | 3 (all correctly note Apple labels Siri AI beta) |
| Agent/skill sections that cap output, suppress reasoning, force a fixed design template, run unconditional rituals, or pin a model | 0 | 0 |

The HIG topics still below the line are a documented scope boundary (SharePlay, printing, HealthKit, HomeKit, Game Center, NFC, AR, photo-editing extensions), recorded in the what's-new log.

**The availability discipline changed.** iOS 27.0 APIs are current and may lead an example, gated `#available(iOS 27, *)` with a real iOS 26 fallback when the target is lower. Toolchain-only changes (the `@State` macro, `ContentBuilder`, item/error alerts) need Xcode 27, not a gate. Only symbols Apple still labels beta -- the iOS 27.1 iPhone Duo surface and 27.2 -- stay fenced. DocC stamps soft deprecations with the newest SDK, so "deprecated in 27.2" is never written. The registry gains shipped, toolchain, built-with-27-SDK and beta tables.

**Phantoms and wrong facts removed.** `toolbarMinimizeBehavior` (renamed before release to `toolbarMinimizationBehavior`), `ScrollHitchTimeMetric` (pulled before release; `HitchTimeMetric`), `ResultsSectionCollection` (never existed; `SectionedResults`), a framework `ReorderDifference.apply`, `.draggable(configuration:)`, `draggedItemIDs(type:)`, `preferredSubscriptionPricingTerms` -- all now on the PHANTOM list. Corrected floors include the drag-container modifiers (27.0 on iOS, not 26), `GlassButtonStyle.init(_:)` (26.1; the `.glass(_:)` factory is 26.0), `.task(id:)` (iOS 15), `appearsActive` (iOS 18), `ButtonStyleConfiguration.role` (iOS 15), the eight newer App Intents schema domains (27.0), and the Siri revamp (iOS 27, not 26.4). Icon Composer's "2027 operating systems" is Apple's model-year name for the 27 releases: design generation 27 renders today.

**New and rewritten coverage.** Toolbar overflow and minimization, prominent tabs, item/error alerts, `presentationPlacement`, `.crossFade`, `dismissalConfirmationDialog`, reordering and swipe actions in any container, `GestureInputKinds`, the `@State` macro and its source breaks, Swift MetricKit, `AsyncImage` caching, SwiftData sections, approachable concurrency, Siri AI and the App Intents entity model, the Foundation Models iOS 27 surface, scene-lifecycle and launch-screen requirements, the Liquid Glass slider and HIG guidance, iPad and iPhone Mirroring resizing, CarPlay 27, tvOS Dynamic Type, App Store Accessibility Nutrition Labels, Xcode 27 preview overrides, Apple Pencil and Scribble, `ColorPicker`, search tokens and scopes, and paged content.

**App icons.** New owner file `references/design/14-app-icons.md`: the layer/group model, six renditions from three authored appearances, design generations 26/27, concept exploration judged at the smallest size and in mono, every Icon Composer property, and an Icon Composer-ready deliverable (layer SVGs plus an `icon.json` using only `actool`-validated keys). The architect designs icons as that package; the reviewer gains an **App icon** dimension (registered in `review/01` and the CI schema enum); `design-ios` and `review-ios-ui` route icon requests.

**Prompt quality.** Agent personas keep the principal-engineer voice without invented authorship. The architect weighs two or three structural directions and designs one deliberate signature moment, scales its write-up to the request, and states that the project's own design system outranks the plugin's taste defaults. A contradiction between the accessibility engineer's 44pt rule and its WCAG calibration is gone; the platform engineer assesses Apple Intelligence, notifications, Maps, web content and Now Playing; the accessibility engineer reports Nutrition Label readiness. The `craft-ios-ui` worked example now follows the plugin's own Reduce Motion gate.

## 0.5.3 -- 2026-09-15

- Correct the delegation rationale: Agent access depends on runtime tool grants and nesting depth. Keep the established orchestration paths, tool grants, and model/effort policy.

## 0.5.2 -- 2026-09-02

### The Fable lane is withdrawn; every dispatched agent pins Opus 5 again

The lane that shipped the day before in 0.5.0 is reversed, because reviews on Fable used up
a model allowance too fast. Every dispatched agent -- the five specialist reviewers, the
architect, and `craft-team-lead` when it is dispatched as a subagent -- pins
`model: "opus"` (Opus 5 @ xhigh) at dispatch again, as does every stage that writes or
modifies UI code (component scaffolding, the post-approval apply step). The
`FABLE-ESCALATION` attestation lines, the `model: "fable"` pins, and the
no-`fable`-alias fallback are gone from the six skills, the seven agent files, the docs,
and the manifest description. The rule that code and reviews run on Opus 5 is current
again, and the clause that lets an orchestrator run a specialist review inline when the
session model is already the strongest tier and the scope is small comes back with it.

The lane table at
`references/_scaffolding/conductor-dispatch-protocol.md#model-lanes` keeps its anchor --
six files cite it -- and now names two dispatch lanes plus the conductor: Opus 5 @ xhigh
for every dispatched agent, Sonnet 5 @ xhigh for non-coding grunt only (data collation,
template-driven doc transforms, find-stages that never judge), and the session model as
orchestrator, never dispatched to itself. Agent frontmatter still carries no model pin,
no dated model ID appears anywhere, and `model` is still never omitted on a dispatch.

Everything else from 0.5.0 and 0.5.1 stands unchanged: the reference-library corrections,
the reviewers' XcodeBuildMCP tool sets and Runtime evidence mode, the `PLUGIN ROOT:` /
`REFERENCES:` dispatch lines, the verdict rows, the `NOT_ASSESSED` enums, and the
Context7 IDs. One incidental fix in the file being rewritten: the duplicated
`PLUGIN ROOT` / `REFERENCES` bullet 0.5.0 left in the dispatch protocol is now stated
once.

## 0.5.1 -- 2026-09-01

Reference-library corrections from the adversarial pass that 0.5.0 announced: five
Opus 5 executors read every file in five of the six domain clusters (motion,
accessibility + usability + review, design + methodology, patterns + exemplars,
performance) against the version-floor registry and Context7, and returned 72
evidence-backed findings; 140 edits across 55 files land here. The platform +
cross-platform cluster was not audited in this pass and is the next one.

### Examples that could not compile or did not do what their prose said

- `accessibility/05` -- the matchedGeometryEffect crossfade fallback was a ternary between
  two View types; the 26.4 availability block declared an `@Environment` property inside
  `if #available`. Both rewritten (if/else per branch; an `@available` wrapper view plus the
  UIKit static).
- `accessibility/03` -- the Reduce Transparency fallback put a bare `Material` in a
  ViewBuilder branch. Now one `.background(_:)` with an `AnyShapeStyle` ternary.
- `interaction/03` -- the momentum-throw example committed `position` outside an empty
  `withAnimation {}`, so the flick teleported. `interaction/02` -- `withAnimation` called
  with a `value:` label. `haptics/02` -- `Tab(...).tag(0) { }` (value-typed `Tab` takes
  `value:`). `interaction/05` and `/06` -- four unlabeled `.impact(...)` factory calls, the
  exact shape `haptics/01` says does not compile. `interaction/06` -- the segmented-pill
  example drove selection with `.onTapGesture`; it is a `Button` now.
- `performance/01` -- the "precompute" remedy rendered an empty list until `trips` next
  changed (`initial: true`); `performance/02` -- the "absolute heights" snippet set no
  height and the "prefetch" snippet loaded the appearing row; `performance/05` -- the
  `UIUpdateLink` example never enabled the link; `performance/08` -- the "off-main" pager
  fetched synchronously on `@MainActor` (now a `@ModelActor` returning `Sendable`
  snapshots).
- `design/06` -- `HStack(alignment: .leading)` in the RTL table; `design/11` -- a
  `PhotosPicker` with no label and a filter that admitted everything but videos, and the
  Objective-C spelling `PHLivePhotoViewPlaybackStyle`; `design/12` -- a `.middle`
  truncation comment showing head-truncated output; `methodology/01` -- a generic slot
  named `Body`; `methodology/03` -- an iOS 17 label on a recipe using the iOS 18
  `matchedTransitionSource`, with its `@Namespace` undeclared.
- `patterns/01` -- both "RIGHT" snippets: the shadow fix faded the whole card, the
  translucent fix filled with `.clear.opacity(0.9)`; `patterns/05` -- `.bar` and `.small`
  presented as built-in detents, and a dialog title interpolating an out-of-scope `item`;
  `patterns/07` -- `@State var body` beside `var body: some View`; `patterns/08` --
  `subscriptionStatusTask` documented with a product-id label and a `.userInitiated`
  default (it is a group id and `.medium`); `patterns/09` -- `.whiteOutlined`.
- Exemplars -- `01`: the indefinite `.variableColor` symbol effect ran ungated under
  Reduce Motion and the promised `.isHeader` trait was absent; `02`: the reorder
  "make-way" spring was the one ungated `withAnimation` in the file, the zoom hero claimed
  the system gates it, and the matchedGeometry toggle eased under Reduce Motion where the
  contract says `nil`; `03`: a memberwise call out of declaration order, two haptics bound
  to model state, and a pulse-ring indicator `patterns/01` bans by default; `04`: the
  fling gate called a method that did not exist and its environment key had no reader;
  `05`: three iOS-26 call sites at a stated iOS-18 floor, graded NIT where exemplar 01
  grades the same defect HIGH.

### Contradictions between files, resolved toward the owner

- Reduce Motion severity: `accessibility/05` grounded its CRITICAL on 2.3.3 (AAA, which
  `accessibility/08` forbids citing as required) and graded ungated parallax, zoom, and
  rotation MEDIUM while its own vestibular table calls them HIGH-risk and the scale owner
  calls them CRITICAL. The guide now grounds on 2.2.2 (A), keeps the HIGH-risk classes out
  of MEDIUM, and `interaction/01` defers the animated-drag grade to `interaction/03` (HIGH).
- "Never animate the follow": `animation/05` and `interaction/01` prescribed
  `.interactiveSpring` on the tracked drag value that `interaction/03` calls the number-one
  drag bug. The owner now states the carve-out once (a property that trails the gesture may
  carry it; the tracked value never does) and both files cite it.
- Animation cost table: two files each claimed OWNER with different rows. `performance/01`
  owns it (as `ARCHITECTURE.md` says), carries the animated-blur/shadow and `.fixedSize`
  rows it was missing, and `animation/01` and `/06` point there.
- Image memory: `AsyncImage` + `.frame()` was labelled the GOOD memory fix in
  `performance/01` while `performance/03` lists it as an anti-pattern; the 48 MB figure in
  two files ignored the Display P3 default `performance/03` puts at ~97 MB. Hitch bands in
  `performance/02` now carry their 60 Hz regime. The SwiftUI shadow rule is one sentence
  (`.clipShape` then `.shadow()`; the layer split is the UIKit fix).
- `accessibility/02` prescribed `.large` titles for AX5 truncation, the change
  `usability/03` files as a depth-cue defect; `patterns/05` and `/07` said sheets are
  "Reduce-Motion-safe with zero code", the claim the motion owner calls false; `patterns/06`
  rendered Sign Out destructive-red against `patterns/09`; `haptics/01` forbade a
  pull-to-refresh threshold haptic that `animation/06` requires for a custom pull, and
  called Vision Pro "None" where the registry lists visionOS 26 `.impact`;
  `methodology/02` called `legibilityWeight` get-only (it is writable, so the Bold Text
  preview the library recommends compiles).
- Floors and counts: `accessibilityScrollAction` is iOS 13 (was 16 in its owner),
  `accessibilityZoomAction` is iOS 16 (was 13 in `animation/05`) -- both registered;
  `.task(id:name:)`'s `name:` is 26.4 in `performance/04` as in `/06`; the custom hover
  effect closure family is visionOS 2 only, not iPadOS; `review/04` said four
  NOT_ASSESSED keys where the schema has five; `review/01` counted nine sequence
  dimensions where its registry marks ten; `usability/04` "other seven" states and
  `usability/01` "one of eleven" entrances recounted from their tables; the
  SwiftData-versus-Core-Data gap is twelve versions, not eleven; WCAG 2.2 added nine
  criteria, not seven.

### Pointers that led nowhere

`accessibility/08` sent 2.2.1 Timing Adjustable, 3.2.1 On Focus, 3.2.2 On Input, Bold Text,
and the Large Content Viewer to files that did not contain them (the focus/input rule now
lives in `usability/02`); `interaction/04` claimed `interaction/03` owns the
alternative-action catalog it forwards elsewhere; `animation/06` cited a pull-to-refresh
section for a `condition:` overload that lives under conditional feedback;
`methodology/04` named owners for iOS 27 symbols that carry none of them; `design/07`'s
pitfall named an `authChecker` its router never declared. Two self-containment leaks are
closed: `performance/08` delegated persistence internals to "the vault SwiftData note", and
`animation/05` offered only a vault path for `Transferable` conformance where
`patterns/10` owns it.

## 0.5.0 -- 2026-09-01

A review of the plugin's operative layer -- agents, skills, dispatch policy, docs --
for anything that degrades output quality, plus a bounded adversarial pass over the
reference library (its corrections follow in 0.5.1). No new domain ships; what ships is
made to function.

### The specialists move to the Fable lane

UI/UX, frontend, and design work (build, modify, review, verify, apply) and coding of
sufficient criticality or high-or-above difficulty dispatch a Fable 5.1 subagent
(`model: "fable"` plus `FABLE-ESCALATION: ui-ux-frontend -- <reason>` as the first prompt
line), never Opus 5, even under a Fable conductor. Every specialist
reviewer, the architect, and `craft-team-lead` when dispatched now pin that lane; recon,
evidence collection, and other non-UI grunt stay on Opus 5 @ xhigh (Sonnet 5 @ xhigh for
non-coding collection). The lane table, the Fable fan-out budget (10 per wave, 20 per
turn), and the no-`fable`-alias fallback (`opus`, never lower) live once, in
`references/_scaffolding/conductor-dispatch-protocol.md#model-lanes`; the six skills, the
team lead, and the docs point there instead of restating a rubric. The clause that let an
orchestrator run a specialist review inline "when the session model is strongest" is gone:
UI/UX judgment is never run inline in a deep session.

### Runtime evidence mode was unreachable by the reviewers

`references/review/02-evidence-pipeline.md` defines Mode A (Runtime) on XcodeBuildMCP and
calls `snapshot_ui` the single highest-value capture in an iOS review, but no reviewer
agent declared a single XcodeBuildMCP tool. A specialist dispatched through the plugin
namespace could therefore never enter the mode its own pipeline ranks first, and fell back
to Source mode without saying why. The five reviewers now carry the simulator set (build,
run, install, launch, stop, test, screenshot, `snapshot_ui`, tap / swipe / long-press /
type / key / button / gesture, `wait_for_ui`, `set_sim_appearance`), each with a
one-paragraph Runtime recipe. The architect carries the build set and a new step 5a that
builds what it wrote and reports `Build:` on the output header. The capture table gains the
`xcrun simctl ui` switches for Dynamic Type, appearance, and Increase Contrast, names the
settings that have no switch, and lists the sequence-driving tools.

### `references/` was unresolvable from a namespaced dispatch

Every agent told to read `references/_scaffolding/version-floor-registry.md` first was
handed a path relative to a plugin root it had no way to know: the reviewed repo is the
working directory. Only `craft-ios-ui` passed an absolute path. Each skill now resolves the
root from `${CLAUDE_PLUGIN_ROOT}` (substituted at skill load) and passes `PLUGIN ROOT:` and
`REFERENCES:` lines in every dispatch; each agent carries the same three-step ladder (the
prompt line, `${CLAUDE_PLUGIN_ROOT}`, the plugin-cache glob) and reports `References:
unresolved` rather than degrading silently.

### Dispatch blocks carry the pin the prose promised

The `craft-ios-ui` dispatch block and the team lead's Phase 2 block named no `model`, so on
a guarded machine the first dispatch was denied and elsewhere the pin depended on the
orchestrator re-deriving it from a paragraph. Both blocks, and the dispatch lists of the
other five skills, now carry the pin and the attestation line. The team lead's description
says outright that namespaced dispatch strips its Agent tool.

### Verdicts

- The craft report collapsed two specialist verdicts into one "Animation + Haptics" row
  carrying the animation vocabulary, which dropped the haptic verdict `review-ios-ui`
  forbids collapsing. Two rows now; the acceptance gate counts ten; the CI `motion` key maps
  each verdict through its own family and the lower colour wins.
- `NOT ASSESSED` was a legal value in the team lead's table and absent from the enums of
  the specialists that have to emit it. The animation, haptic, accessibility, and
  performance verdicts carry it, with the condition, in the agents and the skill outputs.
- Reduce Motion severity was "always CRITICAL" in two agents while the canonical scale
  grades "no Reduce Motion support" HIGH and reserves CRITICAL for nausea-trigger motion,
  and the owner's severity guide steps it CRITICAL / HIGH / MEDIUM. The merge keeps the
  higher grade, so the inflation stuck. Both agents and the README now follow the owner.
- The motion agent's spring table recommended a 0.15 s spring for "following the finger",
  the exact thing `references/interaction/03-direct-manipulation-drag.md` forbids. The row
  now names the gesture-coupled retarget case and points at the law.

### Also

- Context7 verification uses the verified library IDs directly in every agent
  (`/websites/developer_apple_swiftui`, `/websites/developer_apple_accessibility`,
  `/websites/developer_apple_updates`), scoped to APIs newer than iOS 17, absent from the
  registry, or uncertain to compile; the architect no longer resolves the library on every
  call.
- `USAGE.md` still described 82 files in 11 domains; the library is 93 in 13 plus
  `_scaffolding`. `.coderabbit.yaml` said ~95 across 14 domains. Both corrected.
- The architect's description named the author's own notes as a source, which nobody else
  has; it now calls them optional.
- `USAGE.md` troubleshooting covers the two new failure signatures: `References:
  unresolved`, and reviews that never reach Runtime mode.

## 0.4.1 -- 2026-08-24

Adversarial cohesion review of the 0.4.0 motion-choreography integration. No new
capability ships here; what shipped in 0.4.0 is made to agree with the files it
cites.

### Stagger numbers go back to their owner

`references/animation/07-motion-choreography.md` published 80-120ms stagger
increments and an ~800ms wave while naming
`references/interaction/02-fluid-transitions.md` -- which owns hero-then-secondary
tier timing at 40-60ms per tier, wave under ~150ms -- as the owner in the same
sentence. `animation-haptics-engineer` reads both files in one scope, so both
numbers were citable and mutually exclusive. The section now defers tier timing
to the owner and scopes its own rules to the case that file does not cover: N
peer elements arriving with no hero to trail (40-60ms increments, 6-8 staggered
then batch, entry inside ~800ms, once per arrival, above ~150ms per item reads
as buffering). The cinematic reveal keeps the slower ~80-120ms increment as a
named lane, capped at 4-6 items so it still lands inside the same budget. The
exemplar moves to `min(index, 5) * 0.06` -- 0.70s to last settle, where the old
`min(index, 7) * 0.08` breached the file's own 800ms rule at 0.96s.

### The three-spring cap is scoped to discrete-state motion

"A fourth spring means one of the first three was chosen wrong" condemned four
springs this library's own owner files mandate: the gesture-tracking interactive
spring (`animation/05`), the asymmetric press-in/press-out pair
(`interaction/05`), and the background depth variant demonstrated in
`animation/02#composing-springs` -- the section 07 cited as proof of containment.
Applied literally it would raise a MEDIUM finding against code that follows this
library correctly. The cap now governs discrete-state springs only, with those
exemptions enumerated in the same bullet and `#composing-springs` cited as their
precedent. Related: the frequency budget no longer hands press states a symmetric
`Motion.quick`, and the utility personality's compressed tuples now live in
`references/animation/02-spring-physics.md`'s house table -- the tuple owner --
as a utility row (0.2-0.3 duration, 0.0-0.1 bounce) that 07 cites instead of
restating.

### Wiring correction

`agents/apple-ui-architect.md` enumerated `animation/03`..`animation/06`, a closed
range that never reached the new file. The 0.4.0 note that "the agent reference
matrices already reach the file through `animation/*`" was therefore true for the
reviewer's glob and false for the architect -- the one agent that writes greenfield
screens, and so the one that most needs the personality lock before any spring
exists. The range now ends at `animation/07`, and
`agents/animation-haptics-engineer.md`'s directory enumeration names motion
choreography.

Also corrected: `ARCHITECTURE.md`'s tree line carries the `OWNER:` marker its
concept-owning siblings use; the reference line count reads ~23,500 (actual
23,510) in `ARCHITECTURE.md` and `README.md`; the bounce-ceiling citation reads
"guides production UI under bounce 0.5", matching the anti-pattern cell it cites;
the 400/30 overshoot figure is ~3% (2.84%, was ~2%); and the hold-to-delete
snap-back is ~250ms, matching `Motion.quick`'s 0.25s duration.

## 0.4.0 -- 2026-08-24

### Motion choreography reference (new)

`references/animation/07-motion-choreography.md` -- system-level motion doctrine
adapted from [VibeCurb](https://github.com/Yu-369/VibeCurb) (MIT, Copyright (c)
2026 Yu-369) and merged with this library's conventions: the locked motion
palette (three-spring maximum, personality lock, palette-as-tokens), the
frequency-gated motion budget (100+/day surfaces and hardware-keyboard paths
never animate; the delight budget is reserved for rare moments), the
asymmetric-timing principle (deliberate action slow, system response fast),
numeric stagger rules (80-120ms increments, hierarchy order, 6-8 cap, entry
under 800ms), and a verified web-spec conversion bridge: designer/Framer
mass-stiffness-damping triads to SwiftUI via `Spring(mass:stiffness:damping:)`,
checksummed against Apple's documented `(100, 10) -> (0.63, 0.5)` example. The
one imported triad that lands above this library's bounce-0.5 production
ceiling is flagged rather than silently adopted.

Wiring: `Spring` type registered in the iOS 17.0 floor section of the
version-floor registry; ARCHITECTURE tree, inventory (92 -> 93 files,
animation 6 -> 7), and README tables updated; the agent reference matrices
already reach the file through `animation/*`. Manifest descriptions corrected
from a stale "90 files" to 93.

## 0.3.1 -- 2026-07-27

Completes 0.3.0. Three items were deferred there on a judgement call about
value-per-effort; this release takes all three, because two were real gaps and
one was a half-finished audit.

### WCAG 2.2 coverage was uncountable

The plugin cited 29 distinct success criteria scattered across seven references
with no index, so `accessibility-engineer`'s standing instruction to "cite the
WCAG criterion where applicable" could not be discharged: **there was no way to
tell an unmet criterion from an uncited one.** Several of the most iOS-central
criteria were covered in prose and mapped to nothing at all -- `accessibilityLabel`
(1.1.1), `navigationTitle` (2.4.2), Voice Control naming (2.5.3), status changes
announced only visually (4.1.3), and `textContentType` (1.3.5).

New `references/accessibility/08-wcag-2-2-mapping.md` maps **every** Level A and
AA criterion to its iOS mechanism and its owning reference, and is now the
audit's checklist. It also records the three places WCAG and iOS genuinely
disagree, which is where wrong citations come from:

- **2.5.8 Target Size (Minimum) is AA and asks for 24pt, not 44.** 2.5.5
  Enhanced is the AAA criterion asking for 44. Apple's 44pt HIG rule is
  independent of both and is what this plugin enforces.
- **The keyboard criteria (2.1.1, 2.1.2) are real on iOS**, not web-only: iPad
  hardware keyboards, Full Keyboard Access and Switch Control drive the same
  focus system. The number-pad-with-no-dismissal trap is a genuine 2.1.2 failure.
- **4.1.1 Parsing was removed in WCAG 2.2.** Do not cite it.

### The review ledger

Every reviewing skill now writes `.claude/apple-ui-craft/last-review.json` in the
reviewed repo and reads any prior one first, so a repeat review answers the
second-most-useful question a user asks -- not "what is wrong" but **"what
changed since last time"**: NEW, RESOLVED, STILL OPEN, REGRESSED, IMPROVED.

Two fields keep a narrow run from lying about a wide one. `dimensions` carries
forward any prior finding whose dimension nobody looked at this run, rather than
counting it RESOLVED; without it, running `optimize-ios-ui` after `craft-ios-ui`
would report every accessibility finding as fixed. `notAssessed` does the same
for a dimension the evidence mode could not reach. `design-ios` writes no ledger
and says so: it generates rather than reviews, so it has no prior run to diff.

### The CI verdict gate

`ci/` is new: a gate a reviewed repo runs to fail a build when the craft review
covering the current UI change is missing, stale, unreadable, or not green.

Two design rules, both taken from watching a sibling plugin's gate ship broken
in exactly these ways:

- **The artifact binds to the last UI-touching commit, not `HEAD`.** An artifact
  can never name the commit it is committed into, so a `HEAD`-bound gate is
  unsatisfiable by its own documented happy path. The selftest pins this with a
  repo whose `HEAD` is deliberately a docs commit.
- **The gate fails closed.** A broken `git` query, an empty path list, a missing
  directory, a malformed artifact, or a history with no UI-adjacent commit all
  fail. "No UI-adjacent files changed, PASS" means a gate reports safety
  whenever its own inputs break.

`NOT_ASSESSED` is a first-class verdict value and it **fails**. Treating it as a
pass would make reviewing less the cheapest route to a green build, inverting the
evidence rule 0.3.0 just established.

`ci/gate.mjs` parses `ci/verdict-artifact-schema.json` at runtime rather than
reimplementing it, so the schema is the single source of truth for the enums.
`ci/selftest.mjs` is 30 cases and is now part of `tests/run-all.sh`.

Only `craft-ios-ui` may write the artifact, because it is the only skill that
runs every specialist and can fill the required verdict set honestly. A partial
pass points the user at it rather than writing invented verdicts -- which is the
entire reason the required set can be trusted.

### Counts

References 91 to 92. Gates: 1,140 reference citations, 46 scorer selftests, 30
CI selftests, 16 of 16 corpus labels.

## 0.3.0 -- 2026-07-27

Usability, adaptation, economy, and the plugin's first test surface. This
release ports what a 205-finding adversarial audit of the sibling `ui-craft`
plugin proved, applying only the parts that hold for iOS and re-deriving them
against SwiftUI rather than translating web copy.

### The structural gap: every review dimension was decidable from one screenshot

`apple-ui-reviewer` audited seven dimensions -- Liquid Glass, typography, color,
SF Symbols, navigation patterns, layout and spacing, micro-interactions -- and
all seven could be judged from a single rendered frame. A flow defect is not in
any frame: a three-step sheet whose step 2 discards step 1's input renders
identically to one that keeps it, so a screen-perfect app could pass every
dimension and still be a product nobody can finish a task in. Repo-wide, "flow
map", "wayfinding" and "viewport utilisation" appeared in zero files, and "task
flow" in one, incidentally, about CarPlay.

The reviewer now audits **twelve** dimensions. Five are new:

- **Density and economy** (dimension 8) -- the only rule against WASTE rather
  than excess, with thresholds and measurement recipes. `references/design/06`
  has listed "Same layout iPhone + iPad -- wastes iPad screen" as an
  anti-pattern for eight releases; with no number attached it never once
  produced a finding, because a reviewer with no measurement cannot rank a
  well-rendered screen as broken.
- **Task flow and journey** (9) -- needs a sequence.
- **Information architecture and navigation structure** (10) -- needs a sequence.
- **Error recovery and state integrity** (11) -- needs a sequence.
- **Adaptive layout and Dynamic Type** (12) -- needs a configuration change.

### Two new reference domains, and one new discipline

- **`references/usability/` (5 files, ~1,800 lines).** Task flows and journeys,
  forms and error recovery, navigation and information architecture, states and
  feedback and affordances, and the adaptive review method. Written against
  SwiftUI, not ported: the eleven break tests are iOS-specific (terminate the
  app from Xcode, swipe the sheet down, trigger a system permission sheet
  mid-flow, enter by widget or Siri or Handoff), because on iOS the system is a
  participant in every flow -- it backgrounds the app, terminates it under
  memory pressure, and hands it eleven entry points that land mid-task rather
  than at the front door.
- **`references/review/` (3 files, ~600 lines).** The finding format, the
  evidence pipeline, and density and economy.

### The evidence rule

Reviews now declare their evidence mode and coverage as the first line of the
report, and **return `NOT ASSESSED` rather than a clean verdict on a dimension
the evidence could not reach.** A clean flow or adaptive verdict from a static
screenshot is a false negative on precisely the class a screenshot cannot
contain. `craft-team-lead` and `review-ios-ui` carry that value through the
merge unchanged; promoting it during synthesis is now called out as the worst
thing the orchestrator can do.

Measured claims carry their measurement: geometry from element frames in the
accessibility hierarchy, never a pixel estimate; contrast from resolved colour
values against the trait collection they render in, never a colour sampled from
an image, because semantic colours resolve differently per appearance and per
Increase Contrast.

### One canonical finding format

Five agents write findings and one merges them, and only two of the seven agent
files defined a template -- so the merge keyed on field names three agents never
declared. `references/review/01-finding-format.md` is now the single source of
truth for the template, the severity scale, a four-class confidence enum, and
the dimension registry that dedup and the verdict table key on. Every agent
points at it instead of restating it, and `craft-team-lead` gained a
format-validation step before the merge plus an overlap-ownership table for the
collisions the new dimensions create by design.

The three agents that emitted no summary block now have one.

### The architect designs the flow before the screen

`apple-ui-architect` went from philosophy straight to components. It now maps
the task first (actor, trigger, task, observable success condition, every entry
surface, exits, frequency) and writes a flow map whose empty cells are defects
being designed in; states an explicit adaptive contract per component before
writing the layout; ships every reachable state rather than only the loaded one;
and emits previews for its states and hard configurations rather than two token
ones. Fixed geometry on content, `UIScreen.main.bounds`, and idiom branching are
now hard rules against, and user input must outlive the view.

### The plugin's first test surface

The stated definition of done was "manifest JSON valid, cross-file consistency,
cache sync" -- there was no quality gate at all, and no `tests/` directory.
`bash tests/run-all.sh` is now the definition of done. Zero dependencies, Node
>= 18 stdlib only.

- **`tests/check-references.mjs`** -- all 1,105 `references/...#anchor`
  citations resolve, and it warns about reference files nothing cites. It caught
  two broken citations on its first run, one of them pre-existing. A citation
  that does not resolve is a silent capability loss: the agent follows the
  pointer, finds nothing, and degrades without reporting it.
- **`tests/corpus/`** -- 10 SwiftUI fixtures with planted defects plus a clean
  control, and `labels.json` with 16 labels, each naming the reference that
  defines it. The clean control is the mirror guard: it uses what the references
  prescribe and must produce zero findings, so a reviewer that learns to match
  constructs rather than defects fails there.
- **`tests/harness/score-review.mjs`** -- recall and precision floors of 0.8,
  with clean-control findings counting against precision.
- **`tests/harness/selftest.mjs`** -- 46 cases verifying the scorer itself,
  because a gate nobody tests can silently pass everything.

Coverage is concentrated on the five new dimensions, which had no regression
protection. The visual dimensions, animation, haptics, VoiceOver, performance
and platform integration have **no labels**; read any recall number as recall
over the labelled dimensions. The example findings file was written alongside
the labels, so it measures the harness, not the reviewer -- **there is no blind
baseline yet**, and 1.000 is an answer-key ceiling rather than a detection rate.
Producing the first blind baseline is tracked in `tests/README.md`.

### Repo hygiene

- `CLAUDE.md` gained an `**Extends ~/.claude/CLAUDE.md**` header and a real commands
  table; "No build/test toolchain" is no longer true.
- `.coderabbit.yaml` added, encoding every repo invariant as a BLOCKING rule and
  excluding the intentionally-defective corpus fixtures from review.
- The one place an agent depended on the external vault now states a
  graceful-degradation rule, and self-containment is a documented constraint.
  The plugin's depth must live inside the plugin.

## 0.2.8 -- 2026-07-16

- `references/design/09-swift-charts.md` gains the one-axis rule: a dual-axis anti-pattern row (two y-scales overlaid via stacked `Chart`s or a rescaled second `yStart` -- the alignment of two scales is arbitrary, so the chart invents a correlation; the fix is two stacked charts sharing an x-domain, small multiples, or indexing both series to a common base) and a matching HIGH severity note. Closes the one gap found when auditing the chart-craft references against the dataviz method now owned by ui-craft 0.2.0.

## 0.2.7 -- 2026-07-16

- `references/design/11-media-content.md` gains a "Text over images: scrim and progressive blur" section: bottom-weighted `LinearGradient` scrim as the default treatment, masked-material progressive blur (`Rectangle().fill(.regularMaterial).mask { LinearGradient }`, the Apple media-catalog sample pattern -- context7-verified; no public variable-blur modifier exists) as the premium layer, contrast checked against the darkest converged region, gradient onset kept below the focal subject, and the Reduce Transparency degradation note. Matching anti-pattern row and severity entries (text-on-raw-photo HIGH; full-frame dim where a scrim was warranted MEDIUM).

## 0.2.6 -- 2026-07-05

- Executor model selection v2: executors are conductor-selected Sonnet-5-xhigh or Opus 4.8 per rules/conductor.md rubric. Replaced every "Sonnet-5-xhigh executor(s)" / "Sonnet 5, ALWAYS `effort: xhigh`" phrasing across CLAUDE.md, README.md, ARCHITECTURE.md, USAGE.md, `references/_scaffolding/conductor-dispatch-protocol.md`, `agents/craft-team-lead.md`, all 6 skill split-of-labor tables, and the plugin manifest description.
- Dispatch mechanics now show `model: "opus"` as the conductor's alternative to `model: "sonnet"` alongside the existing `xhigh`-effort example.
- Fan-out exemption text updated: conductor-managed executors (Sonnet or Opus) are exempt from the session-model agent caps; more than 20 Opus executors in one turn still needs user sign-off.
- Invariant lines updated to "Never Haiku. Never Sonnet below `xhigh`. Never an executor verdict."

## 0.2.5 -- 2026-07-05

- Un-pinned every agent's `model: fable` frontmatter; agents now inherit the session model (always the strongest available Claude) instead of a named model, so the plugin keeps working across model transitions.
- Rewrote every "Fable 5" / "Fable 5 or Opus 4.8" reference in agent descriptions, skill bodies, and docs to session-model language.
- Added an "Execution mode" note to all 6 skills clarifying that agents inherit the session model and may run inline (foreground) instead of dispatching when the session model is already the strongest tier.
- `craft-ios-ui`: added a worked finding-format example and a 6-point report-acceptance gate for the merged team-lead report.
- `design-ios`: added a project-context-gathering table (deployment target, navigation model, color/type conventions, component conventions) before dispatch, a worked Stage-2 accessibility-handoff prompt, and a pre-presentation verification checklist (phantom APIs, hard-coded colors/fonts, Reduce Motion gating, Stage 2 completion).
- Simplified the ultracode conductor-mode sections in `ARCHITECTURE.md`, `README.md`, and `craft-team-lead.md` to point at the single shared dispatch-protocol file instead of restating its rules.
- Docs refresh: `USAGE.md` gained a troubleshooting table; README/USAGE model-policy language brought current.

## 0.2.4 -- 2026-07-03

- Added proactive trigger descriptions to `design-ios`, `review-ios-ui`, and `optimize-ios-ui` so the skills fire from natural-language requests that don't name the skill.

## 0.2.3 -- 2026-07-03

- Applied a 12-executor skill-layer quality audit (29 confirmed findings) across skills and agents.

## 0.2.2 -- 2026-07-03

- Set the plugin author to TheMizeGuy with the `ben@meipath.com` contact.

## 0.2.1 -- 2026-07-03

- Documented the session model as a co-equal Fable 5 / Opus 4.8 conductor under ultracode (superseded in 0.2.5 by fully model-agnostic language).
- Thorough documentation pass across README/ARCHITECTURE/USAGE.

## 0.2.0 -- 2026-07-03

- Initial structured release: 7 agents, 6 skills, and the 82-file, 12-domain reference library (design, animation, interaction, haptics, accessibility, patterns, performance, platform, cross-platform, exemplars, methodology, `_scaffolding`).
- Added the ultracode conductor-executor mode to all 6 skills and the `craft-team-lead` orchestrator.
- Regenerated README/ARCHITECTURE and added the USAGE guide.
