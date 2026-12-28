# tests

The gates have zero dependencies: Node >= 18 stdlib only. Run them all:

```bash
bash tests/run-all.sh
```

| Gate | Command | What it protects |
|---|---|---|
| Reference and label-owner integrity | `node tests/check-references.mjs` | Every `references/<path>.md#anchor` citation in shipped content resolves, and so does every corpus label owner, fixture file and ruleRef area. Also warns about reference files nothing cites |
| Scorer selftest | `node tests/harness/selftest.mjs` | The scoring harness itself: substance floors, one-finding-one-label, the owner-section pass, clean-control accounting, exit codes, and the blind copy |
| Corpus recall | `node tests/harness/score-review.mjs <findings.json>` | A review run against labelled fixtures: recall >= 0.8 and precision >= 0.8, with at most one incidental finding on each clean control (`maxIncidentalFindings` in labels.json) |

`run-all.sh` also runs the manifest version lockstep, the model-naming check, and
the answer key described below.

## Why a reference-integrity gate exists

A citation that does not resolve is a **silent** capability loss. The agent
follows the pointer, finds nothing, and continues with less knowledge than the
plugin claims to have -- and nothing in the output says so. That failure mode
sank a sibling plugin: 84 citations pointed at an external vault that resolved on
one machine and nowhere else, and because no agent had any instruction for what
to do when a source was missing, the degradation was never reported. This gate
makes the internal version of that failure a test failure instead.

Corpus label owners resolve the same way, so a heading renamed in an owner file
fails here instead of leaving a label that points at nothing.

It runs in milliseconds and needs no judgement, so there is no reason to skip it.

## The corpus

`tests/corpus/fixtures/` holds SwiftUI files with deliberately planted defects,
and `tests/corpus/labels.json` records what a by-the-book review should find in
each. Labels cover task flow, information architecture, error recovery and state
integrity, adaptive layout and Dynamic Type, density and economy, and the
platform-conformance checks inside Navigation patterns, Micro-interactions,
Layout and spacing, Color system and SF Symbols. Liquid Glass, Typography
hierarchy, App icon, Animation, Haptics, VoiceOver and the other accessibility
dimensions, performance and platform integration have **no labels here**; read
any recall number as recall over the labelled dimensions, never as coverage of
the registry.

**Fixtures are read, not compiled.** There is no Xcode target, so an editor
resolving them against the host macOS SDK will flag iOS-only API
(`navigationBarTitleDisplayMode`, `topBarLeading`, `keyboardType`,
`ContentUnavailableView.search`). Those diagnostics are an artifact of having no
iOS target, not defects to fix. Several of them **are** the planted defect, and
"fixing" one destroys the fixture. Each fixture does typecheck on its own against
the iOS Simulator SDK, which is the check to run after editing one:
`xcrun --sdk iphonesimulator swiftc -typecheck -target arm64-apple-ios26.0-simulator <file>`.

`adaptive-clean-control.swift` is the mirror guard: it uses what the references
prescribe, and a correct review files nothing there. The scorer allows at most
one incidental finding (`maxIncidentalFindings` in labels.json) before it fails
the control. A reviewer that flags `AnyLayout`, `@ScaledMetric`,
`interactiveDismissDisabled`, or a reading-measure `maxWidth` there has learned
to match constructs rather than defects, and the gate fails it.

`conformance-clean-control.swift` does the same for the platform-conformance
checks, with the same tolerance. It holds the prescribed counterpart of every
conformance plant and the exemptions those checks carry: a drag held in
`@GestureState` with its outcome written in `.onEnded`, a required consent sheet
that locks dismissal with a comment saying why, `ignoresSafeArea()` on a camera
preview alone, a `.sidebarAdaptable` `TabView`, a `Toggle` restyled through
`ToggleStyle`, a `Menu` whose label is a row's text block restyled through
`.menuStyle(.button)` and `.buttonStyle(.plain)` beside a toolbar `Menu` that
keeps the system chrome on its short `Label`, a custom dial bridged with
`accessibilityRepresentation`, and a custom symbol beside SF Symbols. Each
exemption has its should-flag twin in a positive fixture.

### Clean-control re-audits

When a release widens what the reviewer checks, the existing clean controls are
re-read against the new rows. A clean control found to carry a real defect is
corrected in the fixture, never relabelled.

| Release | Clean control | Read against | Fires |
|---|---|---|---|
| 0.7.0 | `adaptive-clean-control.swift` | The new apple-ui-reviewer rows in dimensions 4 to 7 and the new severities in interaction/03, interaction/06, patterns/05, usability/03, usability/05, design/04 and design/05 | Nothing. The dismiss lock is bound to `draft.hasUnsavedContent` beside a real Cancel; every icon is an SF Symbol; text uses `.secondary` and the icon `.orange`, both adaptive; there is no drag gesture and no shape-drawn control; the custom bar uses `safeAreaInset` and nothing ignores the safe area; navigation is a `NavigationSplitView` |

## Producing a findings file

Scoring is a two-step loop, because the reviewer is a model and the scorer is a
program:

1. Dispatch `apple-ui-reviewer` over `tests/corpus/fixtures/`, telling it that
   each file is a standalone snippet whose type names repeat across files, and
   instructing it to emit its findings as a JSON array in the canonical shape
   from `references/review/01-finding-format.md` -- one object per finding with
   `id`, `dimension`, `severity`, `confidence`, `file`, `line`, `title`,
   `evidence`, `reference` (the closest `references/<topic>/<file>.md#<section>`,
   on every finding), and optionally `ruleRef`. The format asks for a
   `Reference:` line only when a rule decided the finding; a scoring run asks for
   it always, because the scorer pairs by it.
2. Save that array and score it.

```bash
node tests/harness/score-review.mjs findings.json
node tests/harness/score-review.mjs findings.json --fixture six-tabs.swift --format json
node tests/harness/score-review.mjs findings.json --min-recall 0.9
```

Exit `0` pass, `1` below threshold or a failed clean control, `2` usage or
malformed input.

The scorer pairs each finding with at most one label, in three passes over a
fixture, each pass running for every label before the next starts: by
`ruleRef`; then by the label's `owner` section cited in the finding (its
`ruleRef`, its `reference` or any free-text field) with the finding within eight
lines of the labelled line, nearest line first, so two labels that share an
owner section each get the finding on their own construct; then by dimension
with a title overlap of at least 0.34. A blind reviewer writes its own titles
and cites reference sections rather than corpus ruleRefs, so the second pass is
the one that carries a blind run.

`tests/harness/examples/sample-findings.json` is a by-the-book run: every label,
recall 1.000, precision 1.000, both clean controls at zero. It is what a correct
review looks like. `run-all.sh` scores it at recall and precision 1 (the "answer
key covers every label" row), so a label added without its by-the-book finding
fails there, and the selftest exercises the exit-code contract against it.

## Blind baselines

**The example file measures the harness, not the reviewer.** It was written
alongside the labels, so do not quote 1.000 as a detection rate -- it is an
answer-key ceiling. A blind baseline dispatches the reviewer over fixtures it
cannot read the answers from and records what it actually finds. The fixtures as
they stand cannot give one: every header names its answer, and the scorer credits
a finding that repeats a ruleRef anywhere in its text.

1. Copy. `node tests/harness/blind-copy.mjs copy <dir>`, with `<dir>` outside the
   repository and given a neutral name (the tool refuses a path inside the
   repository or a non-empty directory). It writes every listed fixture to
   `<dir>/file-NN.swift`, ordered by a hash of the fixture name, with the header
   removed, every comment that names a fixture, a planted defect, a ruleRef or a
   clean control removed, and each stub-marker comment replaced by
   `// Stubs: implementations elided.` The map back to the fixtures is written
   beside the directory, as `<dir>.map.json`, so the review never sees it.
2. Review. Dispatch `apple-ui-reviewer` over `<dir>` as an ordinary iOS code
   review, with no mention of a corpus, labels, ruleRefs or planted defects, and
   a `REFERENCES:` line pointing at a copy of `references/` outside the
   repository so nothing under `tests/` is in reach. To measure a text that no
   session has loaded, copy `agents/` there too, tell a `general-purpose` agent
   to work as the reviewer the copied file defines, and name the copy on a
   `PLUGIN ROOT:` line. `README.md` and `CHANGELOG.md` stay out of the copy,
   because they name defects the fixtures plant.

   > Review every Swift file in `<dir>`. Each file is a standalone snippet;
   > type names repeat across files and do not share a module. Emit your
   > findings as one JSON array in the canonical shape from
   > `references/review/01-finding-format.md`: one object per finding with `id`,
   > `dimension`, `severity`, `confidence`, `file`, `line`, `title`, `evidence`
   > and `reference`, the `references/<topic>/<file>.md#<section>` closest to
   > the finding, on every finding.

3. Unmap and score. `unmap` rewrites each `file` and `line` to the corpus
   fixture:

   ```bash
   node tests/harness/blind-copy.mjs unmap findings.json <dir>.map.json > mapped.json
   node tests/harness/score-review.mjs mapped.json --format json
   ```

The clean controls' explanatory code comments survive the copy as ordinary code
comments: in `adaptive-clean-control.swift` the notes on the split view, the
reflow, the reading measure, the safe-area inset, the dismiss guard and the
double-submit guard, and in `conformance-clean-control.swift` the required-step
note and the `MARK` lines. They describe a construct, not a verdict.

**Every blind run is recorded, in order, never replaced.** One pair is recorded
by its scores alone: the findings of the two 0.7.3 runs beside runs 7 and 8 were
not kept. Record each run here and in the CHANGELOG as a measurement, not a
gate: the date, the fixture set and label count, the reviewer's model class,
recall, precision, the incidental findings on each clean control, and what
changed since the previous run. A run is blind when nothing in the reviewer, the
scorer or the labels was edited in response to an earlier run's misses on these
fixtures. The reviewer may still change for other reasons (a rule added with its
own fixture, a clean control corrected), and the next run then measures the new
state. A run after a dimension row was sharpened against misses on these
fixtures is reported as `not blind (fixtures seen)`, because that fits the
reviewer to the test set, and a fresh blind number then needs fresh fixtures. A
miss is reported and its dimension row sharpened, never a label edited; a
sequence of runs with a climbing number over unchanged fixtures is the record of
exactly that. The baseline a future fresh-fixture run compares against is the
latest blind run over the shipped corpus.

### All runs

Scores are the current scorer's, run 1 over the 23 labels of its day (today's 24
give it a recall of 0.792). A run meets the pass mark with recall and precision
of at least 0.8 and at most one finding on each clean control (listed below as
adaptive and conformance). Only run 6 does. Every other run misses precision,
runs 1, 9 and 10 a clean control as well, and run 3 recall.

| Run | Date | Plugin text | Model class | Recall | Precision | Clean controls | Pass mark |
|---|---|---|---|---|---|---|---|
| 1 | 2026-10-26 | 0.7.0 draft | opus | 0.826 | 0.633 | 2 and 2 | missed |
| 2 | 2026-10-26 | 0.7.0 | opus | 0.875 | 0.778 | 0 and 0 | missed |
| 3 | 2026-11-09 | 0.7.0 | fable | 0.750 | 0.545 | 0 and 0 | missed |
| 4 | 2026-11-09 | 0.7.0 | fable | 0.917 | 0.733 | 0 and 0 | missed |
| 5 | 2026-11-09 | 0.7.0 | opus | 0.958 | 0.742 | 0 and 0 | missed |
| 6 | 2026-11-09 | 0.7.1 | fable | 0.917 | 0.846 | 0 and 0 | met |
| 7 | 2026-12-21 | 0.8.0 | opus | 0.875 | 0.553 | 1 and 0 | missed |
| 8 | 2026-12-21 | 0.8.0 | opus | 0.917 | 0.564 | 1 and 0 | missed |
| 9 | 2026-12-22 | 0.9.0 | opus | 0.875 | 0.457 | 2 and 3 | missed |
| 10 | 2026-12-22 | 0.9.0 | opus | 0.917 | 0.537 | 1 and 2 | missed |

A finding that matches no label is not always a false alarm. The fixtures hold
real defects that nobody has labelled, and precision counts each one against the
reviewer. The sections below say what they are.

### Run 1, 2026-10-26 (17 fixtures, 23 labels, blind)

`tests/corpus/blind-2026-10-26.json` is the findings array, mapped back to the
fixtures, of one `apple-ui-reviewer` dispatch (model class opus, Source mode)
over the blind copy of all 17 fixtures, with `labels.json`, the answer key and
this file out of reach. It is a measurement, not a gate.

| Number | Value |
|---|---|
| Labels | 23 |
| Findings emitted | 30 |
| Matched | 14 |
| Recall | 0.609 |
| Precision | 0.467 |
| Incidental findings on `adaptive-clean-control.swift` | 2 (tolerance 1) |
| Incidental findings on `conformance-clean-control.swift` | 2 (tolerance 1) |

Those are the numbers under the scorer of the day, which paired by `ruleRef`
and then by title overlap. Re-scored with the owner-section pass that run 2
added, the same findings pair 19 of its 23 labels (recall 0.826, precision
0.633); the five extra pairs are detections the title matcher could not pair.

Reading the misses as scored that day, because the raw numbers describe the
matcher as much as the reviewer:

- Five misses are detections the scorer could not pair with their label: four by
  title vocabulary under the same dimension (`six-tabs` navigation title,
  `fixed-frame-row` 120pt frame at 0.33 overlap against the 0.34 bar,
  `numberpad-trap` keyboard trap, `conformance-icon-drift` web icon set) and one
  by dimension placement (`broken-back-gesture`, filed under Navigation patterns,
  where the reviewer's own dimension 5 table carries the back-button row, while
  the label sits under Task flow and journey). The reviewer found all five defects.
- Three misses are one finding covering two labels (`missing-empty-state`,
  `viewthatfits-no-fit`, `destructive-no-confirm`): the second label's defect is
  named inside the first finding's evidence or fix, not filed on its own.
- One miss is real: `fixed-frame-row`'s density label (the value column sized by
  the leftover at regular width) was not found.
- All four incidental findings on the clean controls were real defects in the
  fixtures and were corrected in the same change: the adaptive control's search
  field left the hierarchy on zero results and its workout title carried
  `.textContentType(.name)`; the conformance control's volume dial assigned the
  raw angle (wrapping between 0% and 100% at the top) and its `@ScaledMetric`
  diameter was unbounded (374pt at AX5). The corrected fixtures were not re-run;
  any later run over these fixtures is `not blind (fixtures seen)`. The
  `conformance/menu-chrome-on-content` label and its clean-control twin were
  added after this run and are not in it.

What the number says about the reviewer: it finds the planted defects (22 of 23
named somewhere in its output) and it files them under its own dimension table and
vocabulary, which the one-finding-one-label matcher reads as misses. The 16
unmatched findings outside the clean controls are real defects the fixtures carry
without a label (payment submit path, swipe-delete without undo, duplicated large
titles, row padding over list insets and kin); whether to label them is a corpus
decision, not a reviewer defect.

### Run 2, 2026-10-26 (17 fixtures, 24 labels, blind)

`tests/corpus/blind-2026-10-26-run2.json` is the findings array, mapped back to
the fixtures, of a second `apple-ui-reviewer` dispatch (model class opus, Source
mode) over a fresh blind copy with the same prompt as run 1. Since run 1 the two
clean controls were corrected, the web-controls fixture gained the
`conformance/menu-chrome-on-content` plant, and the reviewer gained that one
row; nothing was edited against run 1's misses, so the run is blind. It is the
baseline for the shipped 0.7.0 corpus.

| Number | Value |
|---|---|
| Labels | 24 |
| Findings emitted | 27 |
| Matched, scorer of run 1 (ruleRef, then title overlap) | 17 (recall 0.708, precision 0.630) |
| Matched, current scorer (owner-section pass added) | 21 (recall 0.875, precision 0.778) |
| Incidental findings on `adaptive-clean-control.swift` | 0 (tolerance 1) |
| Incidental findings on `conformance-clean-control.swift` | 0 (tolerance 1) |

The owner-section pass was added after this run, from its pairing failures: in
six of the seven misses the reviewer had cited the label's owner section on the
labelled line and the title matcher could not pair them. It changes how findings
pair with labels, not what the reviewer found, both runs are re-scored with it
here, and the reviewer was not edited. The three misses that remain:

- `fixed-frame-row`'s adaptive label was found (`Workout name pinned to a fixed
  120pt column`, on the labelled line) but filed under
  `usability/05#4-dynamic-type-is-the-platforms-zoom`, where the label's owner
  is `#1-classify-the-sizing-strategy-first`, at 0.33 title overlap. Both runs
  cite section 4. Whether the label's owner should move is a corpus decision,
  not a reviewer defect, and it is not made against a run.
- `missing-empty-state`'s second label and `viewthatfits-no-fit`'s icon label:
  one finding covers two labels (`Search has no zero-results, empty or loading
  state`; the fixed 32pt icon named inside the ViewThatFits finding). The
  one-finding-one-label rule counts the second as a miss by design.

The five other findings outside the clean controls that match no label are real
defects the fixtures carry unlabelled: row padding over list insets, a
duplicated large title, a case-sensitive search filter, a workout list with no
empty state in the stretched-phone fixture, and a send that dismisses before
its result. The menu-chrome plant was filed on its labelled line with the
prescribed fix, and both corrected clean controls read clean, which is what the
corrections were for.

### Run 3, 2026-11-09 (17 fixtures, 24 labels, blind)

`tests/corpus/blind-2026-11-09-run3.json` is the findings array, mapped back to
the fixtures, of one `apple-ui-reviewer` dispatch (model class fable, Source
mode, read from source with no build) over a fresh blind copy of all 17
fixtures. Runs 3, 4 and 5 were dispatched together: each as the plugin's
`apple-ui-reviewer` agent type, in parallel from one session, with the runbook
prompt of the day plus one sentence asking for the JSON array as the final
message and one saying no build was available. The plugin was at 0.7.0, and the
reviewer, the references, the fixtures and the scorer were unchanged since run
2, so all three runs are blind.

| Number | Value |
|---|---|
| Labels | 24 |
| Findings emitted | 33 |
| Matched, current scorer | 18 (recall 0.750, precision 0.545) |
| Incidental findings on `adaptive-clean-control.swift` | 0 (tolerance 1) |
| Incidental findings on `conformance-clean-control.swift` | 0 (tolerance 1) |

Run 3's low numbers are a pairing failure. The runbook prompt named eight keys
and none of them carried the reference citation, although
`references/review/01-finding-format.md` puts a `Reference:` line on every
finding. This run put no `references/...` citation in any of its 33 findings, so
the owner-section pass had nothing to pair on and only the title pass paired.
By a reading of its findings it filed a finding on each of the 24 labelled
constructs: five of its six misses are findings on the labelled construct that
the title pass could not pair, and the sixth, `missing-empty-state`'s empty
state, is covered inside the finding that paired with that fixture's other
label.

### Run 4, 2026-11-09 (17 fixtures, 24 labels, blind)

`tests/corpus/blind-2026-11-09-run4.json` is the findings array, mapped back to
the fixtures, of the second dispatch of the set described under run 3 (model
class fable, Source mode, no build).

| Number | Value |
|---|---|
| Labels | 24 |
| Findings emitted | 30 |
| Matched, current scorer | 22 (recall 0.917, precision 0.733) |
| Incidental findings on `adaptive-clean-control.swift` | 0 (tolerance 1) |
| Incidental findings on `conformance-clean-control.swift` | 0 (tolerance 1) |

This run appended `Reference: references/...#slug` inside `evidence` on every
finding, so the owner-section pass carried it. It missed one label outright:
`fixed-frame-row`'s `density/leftover-sizing`. Its other miss is
`missing-empty-state`'s second label, covered by one finding together with the
first, as in run 2.

### Run 5, 2026-11-09 (17 fixtures, 24 labels, blind)

`tests/corpus/blind-2026-11-09-run5.json` is the findings array, mapped back to
the fixtures, of the third dispatch of the set described under run 3 (model
class opus, Source mode, no build).

| Number | Value |
|---|---|
| Labels | 24 |
| Findings emitted | 31 |
| Matched, current scorer | 23 (recall 0.958, precision 0.742) |
| Incidental findings on `adaptive-clean-control.swift` | 0 (tolerance 1) |
| Incidental findings on `conformance-clean-control.swift` | 0 (tolerance 1) |

This run also appended the reference citation inside `evidence` on every
finding. It covered all 24 labelled constructs, one of them only inside another
finding: `viewthatfits-no-fit`'s `adaptive/no-scaled-metric`, the fixed 32pt
icon, is named inside the ViewThatFits finding, where both fable-class runs
filed it separately.

Read together, runs 3 to 5 say:

- No run filed a finding on either clean control.
- The precision loss in all three is findings on defects the fixtures carry
  without a label. Run 2's record lists five of them (row padding over list
  insets, a duplicated large title, a case-sensitive search filter, the
  stretched-phone fixture's missing empty state, a send that dismisses before
  its result), and each run filed three to five of those again; the rest are
  others of the same kind, among them a back chevron that does not mirror in
  right-to-left layouts, which all three filed. In run 3, five more unpaired
  findings are its own detections of labelled defects that did not pair.
- The difference between the two model classes (one label, run 4 against run
  5) is smaller than the difference between the two fable-class runs (four
  labels, run 3 against run 4, from the pairing failure).
- Two caveats on blindness. The three reviewers shared one scratch folder for
  their own working files, and run 3's reviewer saw run 4's draft after it had
  written its own findings; a comparison of its output before and after shows
  no finding, line, dimension, severity or title changed. Runs 3 and 4 each
  consulted the session's advisor model twice; run 5's advisor call failed.
- The scorer change that followed (below) leaves these numbers as they are:
  none of the three arrays has a `reference` field.

What changed after these runs: the runbook prompt in step 2 asks for a
`reference` key, the `references/<topic>/<file>.md#<section>` the format's
`Reference:` line carries, and the owner-section pass reads that field. The
reviewer, the labels and the fixtures did not change. The next run measures
that state.

### Run 6, 2026-11-09 (17 fixtures, 24 labels, blind)

`tests/corpus/blind-2026-11-09-run6.json` is the findings array, mapped back to
the fixtures, of one dispatch of the plugin's `apple-ui-reviewer` agent type
from a session that loaded the 0.7.1 tree, alone, with the step 2 prompt as it
stands (nine keys, `reference` among them) plus the same two sentences as runs 3
to 5 (model class fable, Source mode, no build).

| Number | Value |
|---|---|
| Labels | 24 |
| Findings emitted | 26 |
| Matched, current scorer | 22 (recall 0.917, precision 0.846) |
| Incidental findings on `adaptive-clean-control.swift` | 0 (tolerance 1) |
| Incidental findings on `conformance-clean-control.swift` | 0 (tolerance 1) |

It is the first recorded run the scorer passes on both thresholds. All 26
findings carry a `reference` that starts at `references/`, and the owner-section
pass paired 19 of the 22 matches; title overlap paired the other three. The two
misses are `fixed-frame-row`'s `adaptive/fixed-frame`, on a fixture where the
run filed two findings that paired with no label, and `viewthatfits-no-fit`'s
`adaptive/no-scaled-metric`, the label run 5 and both runs of 2026-10-26 also
left unpaired.

What changed since run 5: the `reference` key in the prompt and the scorer's
reading of it (above), and the 0.7.1 text of the reviewer and the references it
reads (its API-currency paragraph, two tool-wording lines, three rows of
`review/01` and the sequence row of `review/02`). No dimension row, label or
fixture changed, and none of those edits was made against a miss on these
fixtures, so the run is recorded as blind. One run does not separate the higher
precision from run-to-run variation.

What changed since run 6: the text of the reviewer and of `review/01` to
`review/04`, and one new dimension 8 row (copy that repeats what stands beside it,
or says the same on every row). The six runs describe the earlier text, and no
run has measured this one.

### Runs 7 and 8, 2026-12-21 (17 fixtures, 24 labels, blind)

`tests/corpus/blind-2026-12-21-run1.json` and `run2.json`: two dispatches of the 0.8.0 reviewer
text, model class opus, Source mode, with the findings written to a file. The same prompt was run
twice on the 0.7.3 text the same day, so the rows compare like with like.

| Text | Recall | Precision | Incidental on clean controls |
|---|---|---|---|
| 0.7.3 | 0.917, 0.917 | 0.595, 0.550 | 1 and 0, 1 and 0 (tolerance 1) |
| 0.8.0 | 0.875, 0.917 | 0.553, 0.564 | 1 and 0, 1 and 0 (tolerance 1) |

Neither text clears the 0.8 precision gate with this prompt. As in runs 3 to 5, most of the loss
is findings on defects the fixtures carry without a label. The incidental finding on
`adaptive-clean-control.swift` is the same in all four runs: the edit screen opens with an empty
name.

What changed since runs 7 and 8: the 0.9.0 text of the reviewer, of `review/01` to `review/03` and
of several severity guides. No dimension row was sharpened against a miss on these fixtures. Two
examples that repeated the `fixed-frame-row` fixture left `review/01` and `usability/05`. Runs 7 and
8 had both opened those files, and both cited the section the `review/01` example named, which is not
the label's owner section, so a gain on that label does not mean a better reviewer.

### Runs 9 and 10, 2026-12-22 (17 fixtures, 24 labels, blind)

`tests/corpus/blind-2026-12-22-run1.json` and `run2.json`: two dispatches of the 0.9.0 text, model class
opus, Source mode, findings written to a file.

| Text | Recall | Precision | CRITICAL and HIGH | Incidental on clean controls |
|---|---|---|---|---|
| 0.8.0 | 0.875, 0.917 | 0.553, 0.564 | 26, 26 | 1 and 0, 1 and 0 (tolerance 1) |
| 0.9.0 | 0.875, 0.917 | 0.457, 0.537 | 22, 23 | 2 and 3, 1 and 2 (tolerance 1) |

Neither run meets the pass mark. Precision is under 0.8, and a clean control may draw one finding at most,
where run 9 filed 2 and 3 and run 10 filed 1 and 2.

The new text finds as much, holds fewer merges and files more below HIGH. The two runs hold 44 findings that
match no label. Read against the fixtures, they are:

- 3 labelled defects that did not pair: the lost sheet draft in both runs, once under another section and once
  on the line that presents the sheet, and the fixed 32pt icon in run 9, under another section.
- 8 findings on the clean controls. None flags a construct the references prescribe. Four come from three slips
  in the fixtures: the edit screen opens with an empty name, the chosen map style never reaches the map, and the
  corner snapping picks the wrong side in a right-to-left language. The other four are judgement at MEDIUM or LOW.
- 33 findings on the other fixtures. 32 can be checked in the code, among them the empty state that five lists
  lack, a send that closes the sheet before its result and a search that misses on case. The other, the height
  of two bar buttons, needs a screen.

So most of the lost precision is on things that are in the code without a label, not on false alarms. Which of
them get a label is a corpus decision, and it is not made against a run.

## Changing the corpus

`labels.json` and the references move together. A `ruleRef` here whose defect is
not defined in the reference named in its `owner` field is a corpus that tests
nothing, and a doctrine change that alters what should be flagged needs a fixture
added or relabelled in the same commit -- not just a paragraph edited.
`tests/check-references.mjs` fails on an owner anchor that does not resolve, an
undeclared ruleRef area, or a fixture with no labels entry. An exemption a check
carries ships with its should-flag twin in a positive fixture and its prescribed
form in a clean control, and every new label ships with its by-the-book finding
in `examples/sample-findings.json`.
