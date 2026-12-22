---
name: audit-accessibility
description: |-
  Deep iOS accessibility audit (VoiceOver, Dynamic Type through AX5, contrast, targets, Reduce Motion and Transparency, Switch and Voice Control, hearing, cognitive, WCAG 2.2). Use instead of review-ios-ui when accessibility is the whole ask.
---

# Audit accessibility

Read `${CLAUDE_PLUGIN_ROOT}/references/_scaffolding/dispatch-protocol.md` first: the scope, how to
dispatch, what evidence to hand over, how to put the results together.

Dispatch `apple-ui-craft:accessibility-engineer` on the scope. Ask for every Level A and AA criterion
of WCAG 2.2 on the screens in it (`references/accessibility/08-wcag-2-2-mapping.md`), not only the
ones a diff can affect. That is what sets an audit apart from the accessibility part of
`review-ios-ui`.

VoiceOver, Switch Control and Assistive Access run only on a device. Without one, the audit reports
the structure they would read and lists their behaviour as not exercised. A setting nobody turned on
is never reported as fine.

## Report

Findings by severity, each with who is shut out, the WCAG criterion and the fix. A defect that recurs
across screens appears once, with every place and the one change that removes it. Then the verdict and
what was not exercised. For a whole app, also say which App Store Accessibility Nutrition Labels it
could honestly claim, and what blocks each of the others.
