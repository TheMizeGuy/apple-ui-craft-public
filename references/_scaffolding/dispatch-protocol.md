# Dispatch protocol

What every skill in this plugin shares: the scope, how work goes to an agent, what evidence goes
with it, and what happens to the result.

## Scope

The scope is what the request names: a screen, a file, a directory, `staged`, `pr` with or without a
number, or `all`, which is the whole project without generated code and packages. When it names
nothing, the scope is the current branch against its merge base, uncommitted and untracked files
included. If that is empty too, ask what to look at.

## Sending work

Dispatch each agent by its plugin name, `apple-ui-craft:<agent>`, all of them in one message. They
find the reference library themselves. An agent knows nothing of this conversation, so give it:

- the request in the user's words
- its files, or the diff with the base it is measured against
- which other agents look at the same files, so that `apple-ui-reviewer` leaves the accessibility
  and motion checks to them
- the deployment target, and the paths of the project's own UI rules
- the path of `DESIGN.md` or `PRODUCT.md` when the project has one. What it documents is a choice,
  not an oversight, though it excuses no accessibility defect
- the paths of the captures this change already has
- what is already decided, so that it does not reopen it

When a scope is too large for one careful reading, split it into groups of screens and send each
agent once per group.

The author of a change does not review it alone. If you wrote it, at least one agent looks at it; if
you cannot dispatch, call your result a self-check.

## Evidence

Reviewers work from the source and the captures you name, and compile, build or boot nothing unless
their prompt says so: several of them doing that at once can stall the machine and the builds beside
them. Code in a fix therefore arrives without a typecheck: whoever applies it compiles it. When the
user asks for a driven review, boot one simulator, on the machine the project's rules name, and
put `SIMULATOR: <UDID>` in one agent's prompt; the others get its captures. A device goes to one
agent in the same way.

Hand over the element frames with a capture (`axe describe-ui --udid <UDID>`): a size or a position
cannot be judged from the image.

## Putting it together

- The same defect from two agents is one finding. Keep the fuller one, at the grade of the agent
  whose dimension it is (`references/review/01-finding-format.md#dimension-registry`). Taking the
  higher grade every time turns polish into blockers.
- Open the cited lines of every CRITICAL and HIGH finding before you act on it or pass it on. Those
  hold a merge, and a wrong one costs a round.
- On a diff, defects that were there before go in a list of their own and decide nothing.
- When two agents pull in opposite directions, recommend one and say what it costs. A measured hitch
  outranks a preference for a livelier spring.
- What nobody could see stays not assessed. It is never reported as clean.
- An empty, cut-off or refused answer is a failed dispatch, not a clean review. Send it once more. If
  it fails again, review that part yourself or report it as not reviewed.

## Acting on it

A request to review ends with the report, and nothing in the project changes. When you are checking
your own change, or the request was to improve the UI, fix what is real and carry on. Leave the user
the choices that are theirs: taste, product behaviour, a new integration, a departure from the
project's design system.
