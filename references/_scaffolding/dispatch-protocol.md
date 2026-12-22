# Dispatch protocol

Shared dispatch mechanics for every apple-ui-craft skill. Skills state WHAT to scope; this file
states HOW to dispatch. The last section, the optional memory query, is the one part the agents
read too.

## Dispatch policy

1. **The session picks the model for each dispatch.** Nothing in this plugin sets a model or
   an effort level: agent frontmatter carries no model pin, and no skill or agent names one.
2. **Judgment happens where the whole picture is.** Severity calibration across screens,
   dedup, conflict resolution, rankings, and apply/no-apply decisions need every result in
   view, so they happen where the results come together: each specialist grades its own
   dimension, and the merge reconciles them. An evidence sweep on a wide scope sees only its
   slice, so it returns what it found rather than a verdict.
3. **Output goes in the final message**, whatever its length. A read-only agent writes no
   report file. Captures and other artifacts that cannot travel in a message go in a run
   directory outside the reviewed repository
   (`references/review/02-evidence-pipeline.md#run-directory`), and the message gives its
   absolute path.

## Dispatch mechanics

- The skills dispatch specialists by their plugin name (`apple-ui-craft:<agent>`). The
  exception is `craft-ios-ui`: `craft-team-lead` needs the `Agent` tool to dispatch its team,
  and `Agent` access depends on runtime tool grants and nesting depth, so the lead is
  dispatched as `general-purpose` with its agent-file body inlined as the prompt prefix.
- The lead also inlines each of its five specialists' bodies under `general-purpose`. That drops
  the specialist's read-only tool grant, so the read-only rule in its body is what keeps it
  read-only: inline the body whole.

```
Agent({
  subagent_type: "general-purpose",
  prompt: "<body of agents/apple-ui-reviewer.md>\nPLUGIN ROOT: <abs-path>\nREFERENCES: <abs-path>/references/  SCOPE: <files>",
  description: "Apple UI review"
})
```

- Every dispatch prompt carries `PLUGIN ROOT: <abs>` and `REFERENCES: <abs>/references/`;
  a specialist that cannot resolve `references/` reviews from memory and says so.
- A small stage can run inline in the main context, still read-only. The author of a change does
  not review it alone: the session or agent that wrote it dispatches at least one specialist, or,
  when it cannot dispatch, reports its result as a self-check and writes no review ledger.

## Fan-out

- Size the team before dispatching it and say the count. On a diff, read the diff first and
  dispatch the specialists whose dimensions it can change; the report names the others as
  unaffected, with the reason, and gives them no verdict. When unsure whether the diff reaches a
  dimension, dispatch it.
- Split a scope only when one agent cannot read it carefully, into groups of related screens,
  surfaces, component families or files, inside any agent ceiling the session's rules set.
- Every dispatch loop carries a hard iteration cap.
- Agents writing files in parallel use `isolation: "worktree"`; read-only sweeps do not.

## What a dispatch prompt carries

Every specialist prompt inlines this much (the invoking skill adds its dimension-specific
items on top):

1. The exact file or surface set the agent owns -- non-overlapping -- and the deliverable
   format.
2. Absolute paths of the reference files for its dimension, plus
   `references/_scaffolding/version-floor-registry.md`.
3. Whether it is collecting evidence or forming a verdict, so it knows which one to return.
4. What to do when blocked: on genuine spec ambiguity or a step that will not yield, report
   the blocker, the options, and a recommendation instead of guessing.

## Reading what comes back

Spot-check the claims against the files before anything reaches the user, and read the
`git diff` when the agent wrote files. A dispatch has failed when its result has a gap you
can name, or when it brings back nothing to check: a refusal, an empty or cut-off final
message, a tool or API error. Nothing back is a failed dispatch, never a clean review.
Re-dispatch a failed dispatch once with the gap named; after an outright refusal, the
session's own rules choose the model for that re-dispatch. On a second failure, do not try a
third time: take the work over directly, or, when your own rules keep you from doing that work
(an orchestrator that does not review), report the dimension as not reviewed, naming the agent
and what came back. A verdict is never filled in for a dimension whose agent returned nothing.

## Optional memory query

Nothing in this plugin depends on a memory service, and no agent has to query one. When a
GoodMem MCP is configured in the session and prior context on the project would help, an agent
may run one `goodmem_memories_retrieve` query whose `message` names the project, the surface
under review or design, and the technologies involved. What comes back is a lead to check
against the code, never a finding. Skip the query when the tool is missing or the call fails,
and do not report the skip.

Fill in your own space IDs below.

| Space | ID | Holds |
|---|---|---|
| Learnings | `<your-goodmem-learnings-space-id>` | Cross-project debugging and audit findings |
| AppleUICraft | `<your-goodmem-project-space-id>` | The iOS research corpus this reference library was distilled from |
| UserContext | `<your-goodmem-usercontext-space-id>` | The owner's stated preferences; useful for design work |
