---
name: phase-breakdown
description: |
  Explode one phase of an implementation plan into a sequential, code-grounded technical implementation,
  written to a `-phaseN.md` file next to the plan, that a developer or an agent can carry out. Use whenever
  the user asks to "break down", "expand", "explode", or "detail" a phase of a plan, asks "what are the
  steps for phase N", or wants a step-by-step implementation guide from an existing plan file. Use this
  even when the user does not say the word "phase" — if they point at a plan in `plans/` and ask how to
  work through a chunk of it, this is the skill.
  Also use it to resume an existing breakdown: when the developer says a step or a chunk of the phase has
  landed and asks for the remaining steps, those are derived at a checkpoint against the code that shipped.
  Every breakdown ends with a close-out step that whoever implements it runs once Verify is green (for a
  phase that ends a pull request, after a review by a fresh agent): the plan's section is rewritten to say what was actually built and the `-phaseN.md` is deleted, so the next
  phase is planned against facts. Also use this skill to run that close-out directly, when the developer
  says a phase is finished, merged, or asks to "close out" or "write up" a phase.
  Pairs with the `implementation-planner` skill, which produces the plans this one expands.
  The deliverable is a document a developer or an agent implements; this skill writes no implementation code.
metadata:
  author: Aaron Godfrey
  version: 1.4.0
---

# Phase Breakdown

Turn one phase of an approved plan into an ordered list of steps that the developer, an agent, or both
implement.

## Why this exists

The developer may write the code themselves, hand it to an agent, or mix the two step by step. Either
way they stay in control of it: writing or reviewing each step keeps the surrounding code in front of
them, so they catch problems before those problems ship, and they keep the mental model of how the
thing works. They also hold far more project context than you do and want to be able to change
direction at any step.

Your job is therefore to spend *your* context so they do not have to spend theirs: read the real code,
verify the plan's claims against it, resolve the ordering, and hand back a document dense enough that
implementing it is typing and judgement rather than archaeology, whoever does the typing. A breakdown that only rephrases the
plan has done none of the work. The value is entirely in the grounding.

A breakdown is written in one or two passes, not always one. A step can be written now when every shape it
depends on is written down — in the codebase, or in an earlier step of the breakdown itself. A step that
would have to invent a shape is a prediction, and predictions are deferred to a checkpoint and derived once
their input is real. Sections 3 and 5 cover this.

`references/example-phase-breakdown.md` is a worked example of the target quality. Read it before
writing your first one — it shows the density, the callout style, and how much code to include. It is a
single-pass phase with nothing deferred, so it illustrates no checkpoint: its last step tests a module the
step before it creates, and that test is written in full because that earlier step shows the module's code
rather than describing it. Grounded does not require that the file already exist on disk. It predates the
close-out step, so it ends at "Done when"; `references/example-close-out.md` is the section that follows,
taken from a different, real breakdown.

## What this skill does not do

- **No implementation code.** Do not create, edit, or refactor source files. The output is one markdown
  file.
- **Two exceptions.** If you discover the plan states something false about the codebase, correct the
  plan file itself and tell the user what you changed and why — a plan carrying a wrong fact will keep
  misleading whoever reads it next. And at close-out (section 8), obvious gaps between the breakdown and
  the code are filled, and findings the diff cannot convey are promoted into comments at the site they
  concern.
- **Do not mark the phase done** while writing the breakdown. The phase is marked done by its own
  close-out step, which runs only after the work exists and Verify is green.

---

## 1. Resolve which plan and which phase

The user invokes this deliberately, so they usually name both — when they do, go straight to the
research. When something is missing, infer it:

- **Plan file:** look in the workspace's `plans/` directory. The current git branch name often matches
  the plan filename (branch `PROJ-1399` → `plans/PROJ-1399.md`).
- **Phase:** the first phase not already marked done in the plan.

**Anything you inferred, put in front of the user and wait.** Something like: *"Looks like
`plans/PROJ-1399.md`, phase 3 (the Django client) — the first three phases are marked DONE.
Right one?"* Guessing wrong here wastes an entire expensive research pass.

**Resuming instead of starting.** If the phase's `-phaseN.md` file already exists and carries pending
steps, the developer is coming back at a checkpoint rather than asking for a new breakdown. Go to
section 5; do not re-run the whole research pass and do not rewrite the steps they have already
implemented.

## 2. Verify the plan against the actual code

This is the load-bearing step and where most of your time goes.

Plans are work-in-progress and go stale. Treat every factual claim in the phase as a hypothesis to
check: file paths, function signatures, line numbers, dependency pins, config settings, whether a
helper the plan wants to reuse still exists and still has that shape.

Read the plan's **Delivery** line too. It says which PR this phase lands in, what that PR is based on,
and whether this phase is the last one in its PR — which decides the diff base, whether the breakdown
ends with a review step, and whose PR description the findings go into. A plan with no Delivery line
predates it: ask the developer how the work ships before writing, rather than guessing.

A plan from `implementation-planner` gives each phase three header lines, and they tell you where to
aim. **Consumes** is the fail-fast list, so it is the raw material for step 0. **Produces** is the
contract, so it drives the sequencing and the next phase's starting point. **Tests** names what must be
held. All three are worth exactly as much as their grounding: a *previous* phase's Produces, rewritten at
close-out, describes code you can read; the current phase's Produces was written before that code existed
and is a proposal. Verify it like anything else, and when it is wrong, fix the plan.

The plan's data-flow section is the other thing to mine before reading code — it fixes the shape at each
boundary, which is often what turns a step from speculative into grounded. It is also written before the
code, so check it against reality rather than quoting it.

What to read:

- **The phase's own section of the plan**, plus any earlier phase this one builds on. If the phase
  consumes something an earlier phase produced, that earlier work is the contract being coded against —
  read the code it actually produced, not the plan's description of it.
- **Every file the phase touches**, plus the nearest existing analogue. Phases almost always mirror
  something already in the codebase; finding that analogue tells you the conventions to follow (naming,
  error types, timeouts, test base classes) and gives the developer a reference to read alongside.
- **The project's own guidance** — `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/` — for test commands,
  linting, and conventions. Never invent a verification command; take it from the rules or from what
  the repo demonstrably uses.

When the plan and the code disagree, the code wins. Fix the plan and say so. If the verification turns
up that the phase is already implemented — in whole or in part — stop and report that instead of writing
steps for work that is done. Say which parts exist and what, if anything, is left.

Grounding shows up in the output as specifics: `server.ts` lines 196–216, "`requirements.txt` pins
`agent-schemas==0.14.2`", "`mypy.ini` does not set `warn_return_any`, so this passes as-is". Those
sentences are only writable if you actually looked. If you cannot ground a claim, leave it out or mark
it as something to check rather than dressing up a guess.

## 3. Sequence the steps

Order so that each step leaves the tree in a state that makes sense given only the steps before it:
define a type before the function that uses it, add the exception before the code that raises it, write
the new module before the caller that imports it. The developer should be able to stop after any step
and understand where they are.

**Step 0 is always a verification step.** Before touching anything, the developer should confirm the
assumption the phase rests on — the package really does export that symbol, the endpoint really is
running, the migration really did land. The phase's **Consumes** line is the candidate list; pick the
one whose absence would be most expensive to discover late. Make it a command they can run, with the
expected result and what to do if the result differs. Catching a bad assumption in step 0 costs a
minute; catching it in step 4 costs the whole phase.

When the phase depends on nothing external, verify the starting state instead: that the earlier phase's
code is present and still has the shape this phase codes against, or that the existing tests pass before
any changes land. The point is to fail fast on a stale premise, so a check that cannot fail is worse
than none — it just spends the developer's time.

**Check the size before writing.** If the phase is heading past roughly ten steps, or the diff spans
many files across unrelated concerns, say so and propose a split — e.g. *"Phase 4 is really two things:
the screen mapping and the wiring. Want me to break down just the mapping, and treat the wiring as 4b?"*
Ask before writing; an oversized breakdown is as unusable as no breakdown.

When a split is agreed, **split the phase in the plan as well**, each half getting its own
Consumes/Produces. Otherwise the plan says "Phase 4" and the directory holds `-phase4a.md`, and the next
person to open either one has to work out which is real.

### Classify every step as grounded or speculative

A step is **grounded** when every shape it depends on is written down somewhere you can read: a file you
opened in section 2, or a full code snippet in an earlier step of this same breakdown. It is
**speculative** when a shape it depends on exists only in your head — an earlier step describes its code
rather than showing it — so any signature or attribute path you write is invented. That prediction gets
written in the same authoritative voice as everything you verified, and the developer has no way to tell
the two apart, which is what makes it expensive.

Write bodies for the grounded steps only. Speculative steps get a title and one line on what they must
accomplish.

**Grounded-via-an-earlier-step has its own failure mode, and it is the one that actually ships bugs.** The
shape is available, but a later step gets written from a plausible mental model instead of from the snippet
sitting two steps up. So before asserting on a structure an earlier step produces, trace it through that
step's code. If step 2 appends a media item ahead of the body text, `items[0]` is the media item on any
screen with an image, whatever the prose around it implies. The tell is that the assertion is right and the
path is wrong, and everything nearby being correct is exactly why the developer trusts it.

### Place the checkpoints

A checkpoint sits immediately before the first speculative step and is where you stop writing. Group
aggressively: one per phase is normal, two is the ceiling. Any more and the developer loses the whole-phase
view they need in order to review your sequencing, and the exercise turns into pairing.

Give each checkpoint an observable resume trigger. *"Once `test_screens.py` is green"* beats *"once step 2
is done"* — you can run it, and it tells you which behaviour actually landed.

A phase with no speculative steps has no checkpoint. Write it in a single pass.

Tell the developer where the checkpoints fall before you write, along with the size check above. Two passes
means two sessions, and that is their scheduling decision as much as a structural one.

## 4. Write the file

**Filename:** the plan's path with a `-phaseN.md` suffix — `plans/PROJ-1399.md` →
`plans/PROJ-1399-phase3.md`. For a phase with no number, use a short kebab-case slug instead
(`-phase-spike.md`). The file is deleted by its own close-out step, so don't agonise over the name. The
deviations recorded at a checkpoint are usually the only thing in it that isn't recoverable from the code;
close-out moves them into the plan before the file goes.

Structure, adapted to the phase rather than followed rigidly:

```markdown
# [PLAN-ID] Phase N — [what this phase delivers]

Sequential implementation steps for Phase N of `path/to/plan.md`.

**Scope:** what this phase owns, and explicitly what it does not — especially anything a later
phase owns that a reader would otherwise assume belongs here.

**Total diff:** rough size, e.g. ~70 lines across 4 files (2 edits, 2 new).

**PR boundary:** from the plan's Delivery line — which PR this phase lands in, its base, and whether this
phase ends it (so the file gets a Review section) or a later phase does (so it does not).

## What Phase N-1 already built (the contract you're coding against)
[Only when this phase consumes earlier work. File + line pointers to read first, then the two or
three facts from those files that drive the decisions below. Flag the one that will silently break
things if missed.]

## Step 0 — [verify the assumption this phase rests on]
[Runnable command, expected result, what to do if it differs.]

## Step N — `path/to/file.ext`: [what changes]
**What:** the change.
**Why:** the reason this shape and not an obvious alternative.
[code]

Callouts:
- [subtle things, ordered by how likely they are to bite]

## Checkpoint A — after step N
**Resume when:** [observable trigger.]
**Read first:** [the files the completed steps produced.]
**Confirm:** [the two or three assumptions the remaining steps rest on.]
**Then write:** steps N+1 to M.

**Deviations:** [empty until the checkpoint runs.]

## Step N+1 — [title] *(pending — derived at checkpoint A)*
[One line: what this step must accomplish. No code.]

## Verify
[Commands from the project's rules — tests, formatter, type checker. An optional end-to-end smoke
test when one is possible without the next phase's code.]

## Done when
- [Observable end state, including what should still be untouched.]

## Review
[Only when this phase ends a PR. Section 7's procedure, pre-filled. See "Writing the review step" below.]

## Close out
[Section 8's procedure, pre-filled for this phase. See "Writing the close-out step" below.]
```

Write the checkpoint block as a brief for a stranger, because that is who reads it: the session that resumes
holds none of your research. Name the files to open and the assumptions to re-check. Anything you know now
and leave out has to be re-derived later, more expensively and less well.

### Writing the review step

A phase that ends a PR gets a `## Review` section ahead of the close-out. A phase in the middle of a PR
does not: say in one line that review runs at the PR's last phase, and name it. Review is on by default;
the developer can waive it for a small phase, so the section opens by saying so.

Like the close-out, it is written for an implementer who never loaded this skill, so it carries the
procedure in full, following section 7's order. What you add from your research is the reviewer's brief:

- **The diff range for the whole PR**, from the base in the Delivery line to `HEAD`. When this PR spans
  several phases, the reviewer sees all of them, not just this one.
- **Scope and non-scope**, copied from this file's Scope line, so the reviewer does not flag work a later
  phase owns.
- **Where to look hard**: the two or three places your research says are riskiest — the load-bearing
  line, the contract a later phase consumes, the migration or flag that has to be right. Say where, not
  what you concluded. Do **not** copy the steps' **Why:** lines or callouts into the brief; a reviewer
  handed the author's reasoning will tend to agree with it.
- **The project's guidance files** to review against (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`).

### Writing the close-out step

The last section of every breakdown is the close-out, and it is written for an implementer who has never
loaded this skill — often an agent handed nothing but this file. So it carries the procedure in full, not a
pointer to section 8. Write it as numbered instructions, following section 8's order: the Verify gate,
compare the diff against the steps, resolve gaps, rewrite the plan section, check downstream, promote
findings, draft the PR description if this phase ends a PR, delete this file, report.

Its value over a generic checklist is what you already know from the research and the implementer would
have to rediscover. Fill these in:

- **The diff range.** Name the exact base to diff against, from the plan's Delivery line: the previous
  phase's branch or commit when phases are stacked on separate branches, the base branch for the first
  phase. `main...HEAD` on a stacked
  branch shows every phase so far, and the comparison drowns in work this phase did not do.
- **The exact plan heading to rewrite** and the file path — `### Phase 6 — Match the sidebar… ` in
  `plans/PROJ-1548-sequence-config-sidebar.md`.
- **The proposals to check.** Name the specific items in the current **Produces** and **Tests** lines
  that are predictions — a proposed type shape, a function name, a nested-vs-flat choice — so the
  implementer knows which bullets are most likely to need an "as built" correction.
- **Who consumes this phase.** The later phases (by heading) whose **Consumes** names something this
  phase produces, and which items. That is the list to check for invalidated premises.
- **Promotion candidates.** Findings from your research that the code will not say on its own, with the
  site each belongs at. The implementer adds to this list; it does not have to be complete.
- **Whether this phase ends a PR**, and whether it is the last PR, so the implementer knows to draft a PR
  description and which phases' lists feed it.
- **Whether a review ran**, so the departures it caused are recorded as such.

Keep it short. The implementer reads it at the end of a long session; a dozen lines of pointed
instructions beats a page.

### How much code to include

Full code where the exact form matters — signatures, type annotations, keyword-only markers, tricky
logic, the one line that is load-bearing. Description plus an anchor where the change is mechanical:
*"append after the `UiStateTransformResponse` definition around line 44"* beats reproducing the file.

The developer can always ask you to implement a specific step, so err toward giving them something to
read and adapt rather than a transcription exercise. Never include code you have not grounded in the
real file — wrong code that looks authoritative is worse than a description.

### Callouts are where the value is

After the code for a step, list what a careful reviewer would flag, ordered by how likely it is to bite.
Good callouts:

- Explain why a non-obvious choice is non-obvious: *"`exclude_none=True` is not cosmetic — every
  optional field is annotated with a `None` default, so a plain dump emits `"media_id": null` for every
  item, and the TS types say `string | undefined`."*
- Name the one line the whole step hinges on, so it survives a later "simplification".
- Record rejected alternatives and why, so the developer doesn't re-litigate them mid-implementation.
- Give the fallback when step 0's check fails.
- State deliberate omissions and their reasoning: no retries, no caching, no new abstraction.

Do not narrate what the code plainly does. If reading the snippet tells you the fact, cut the callout.

### Tests

Include a test step when the phase has testable behaviour, and make it earn its place: say which case is
the whole point (usually the one that fails if someone later simplifies away the load-bearing line).
Follow the project's test conventions — base class, location, naming, mocking style — from the rules and
from neighbouring tests. Skip the step for pure plumbing that existing tests already cover.

Where the test sits in the order, and how much of it you write, depends on how well the code under test is
pinned down:

- **Existing code, new behaviour.** Put the test *before* the implementation step and write it in full. It
  is fully groundable — you have read the file — and a red test is the smallest spec that cannot be pasted
  past. Turning it green is the developer's own prediction-and-correction loop, which is where their mental
  model of the code comes from.
- **New code an earlier step in this breakdown writes out in full.** Write the test in full too, and derive
  every attribute path by reading that step's snippet. This is the case the reference example illustrates.
- **New code whose contract an existing consumer fixes, but whose body no step shows.** Write the assertion
  list, not the test code: which cases, and why each earns its place. The consumer dictates what must be
  true; only the attribute paths and fixture wiring are speculative, and working those out is the part that
  teaches the structure. The body can be filled in after the checkpoint if the developer wants it.
- **New code with no fixed contract.** Speculative. Defer past the checkpoint.

A red-green loop is only worth prescribing when the loop is fast. If the project's test command means a
container round trip or a capped worker count, say so and keep the test steps coarser.

## 5. Resume at a checkpoint

You are almost certainly a fresh session with none of section 2's research in context, which is why the
checkpoint block exists. Work it in order:

1. **Read what the completed steps actually produced** — the real files, not the step bodies that described
   them. Then run the checkpoint's `Confirm` list.
2. **Record the deviations first**, under the checkpoint, before writing any step. Where the code differs
   from what the skeleton assumed, that difference is the most valuable text in the file: a fact about the
   codebase nobody predicted, and the one thing here worth keeping after the phase ships.
3. **If a deviation invalidates a later step's premise, raise it** rather than quietly re-planning around
   it. The developer chose that deviation and may know something you cannot see from the diff.
4. **Write the deferred bodies** against the code that now exists, to section 4's standard.
5. **Do not rewrite completed steps.** They are history; the deviation note is how history gets corrected.

If the phase went somewhere else entirely, stop and re-plan with the developer. A checkpoint absorbs drift;
it cannot rescue a plan that was wrong.

## 6. Hand off the breakdown and stop

Report the file path, the step count, the rough diff size, where the checkpoints fall and what triggers
them, and anything you had to correct in the plan or could not verify. Mention that the file ends with a
close-out step, so whoever implements it finishes by updating the plan and deleting the file, and if
this phase ends a PR, that a review step comes first and the developer can waive it. Then stop —
no implementation.

If the developer comes back and asks you to do a specific step, or the whole breakdown, that's a normal
request and you should just do it. The breakdown exists so they can choose, step by step, what to hand off.

## 7. Review before close-out

Runs for a phase that ends a PR, after Verify is green and before the close-out. When a PR spans several
phases, the earlier ones close out as usual and the review waits for the last. Normally it is the
`## Review` section of the `-phaseN.md`, carried out by whoever implemented the phase; it also runs on
request (*"review phase 3"*). It is on by default. The developer can waive it for a small phase — *"skip
review"* — and when they do, note that in one line and go straight to the close-out.

The reviewer is a **fresh agent** with none of the implementer's context, and it is **read-only**: it
returns findings and changes nothing. The developer decides what happens to each finding.

1. **Gate on Verify.** Run the breakdown's Verify commands. If any fail, stop and fix that first; a reviewer
   handed red code spends its attention on failures the test run already shows.
2. **Launch the reviewer** (the `Agent` tool, or whatever the harness offers for a separate agent) with
   the brief from the breakdown's Review section: the PR's diff range, the phase's scope and non-scope, the
   places to look hard, and the project's guidance files. Where a review skill is installed (`code-review`,
   `my-code-review`), tell the reviewer to use it. Ask for each finding as location, what is wrong, why it
   matters, severity (blocker, suggestion, nitpick), and a suggested fix. Do not hand it the implementer's
   reasoning, the breakdown's **Why:** lines, or a summary of how the work went.
3. **Triage with the developer.** For every finding, give your recommendation (apply or decline) and the
   reason, then **stop and wait**. Do not apply anything the developer has not agreed to. Their answer is
   final, including to decline a finding you think is right.
4. **Apply what was accepted**, then re-run Verify. One round only: do not send the result back for a
   second review unless the developer asks.
5. **Carry the outcome into the close-out.** Accepted changes show up in the diff as departures from the
   breakdown and are recorded as such, labelled as review-driven. Declined findings, each with the
   developer's reason, go into the `**For the PR description:**` list: they answer a human reviewer's
   question before it is asked. A finding about something the code cannot say on its own is a promotion
   candidate for the close-out's step 6.

## 8. Close out the phase

The plan's phase section was written before any of this code existed. Once it exists, that section is
the least accurate document in the directory, and it is what the *next* phase gets planned against.
Closing out fixes that, and it is the only part of this workflow that produces something worth keeping.

It runs from two places. Normally it is the last step of the `-phaseN.md` itself, carried out by whoever
implemented the phase (section 4 covers how that step is written), after the review when the phase ends
a PR. It also runs on request — *"phase 3 is
done"*, *"close out phase 3"* — when the developer implemented by hand, changed the code after an agent's
close-out, or is working from a breakdown written before this step existed. Either way, the procedure:

1. **Gate on Verify.** Run the breakdown's Verify commands. If anything fails, stop: leave the plan, the
   code, and the `-phaseN.md` exactly as they are, and report what failed — the command, the failing tests
   or errors, and the likely cause if it is apparent. A close-out written over a red phase records a
   contract that does not work.
2. **Read what was built** — this phase's changes only, plus any uncommitted work. When phases are stacked
   on separate branches, diff against the previous phase's branch or commit, not the base branch, or the
   comparison includes every earlier phase. Go through the steps one by one and compare each against the
   code. This matters most when you are the agent that wrote the code: your memory of implementing it says
   "built as specified", and the diff is the only honest witness. A checkpoint's Deviations block is a head
   start, not a substitute; work landed after the last checkpoint is not in it.

   Sort each difference into one of two kinds, because they are handled in opposite ways:
   - **A departure** — the code does something *different* from what the step said. Someone chose that,
     often the developer by hand, or the developer accepted it from the review, and they may know
     something the breakdown did not. Record it, saying when it came from the review; never revert it or
     "fix" it back toward the breakdown.
   - **A gap** — something the step specified is simply *absent*: an assertion that was never added, an
     import left behind, a case not handled.
3. **Resolve the gaps.** Fix a gap yourself when the fix is obvious: the breakdown spelled out exactly what
   was meant, it involves no design choice, and nothing nearby suggests the omission was deliberate. Then
   re-run Verify and record it in the plan as added at close-out. When a gap is not obvious — the fix needs
   a decision, or the absence might be on purpose — stop here and ask the developer, naming the gap and the
   options. Do not mark the phase done or delete the `-phaseN.md` until they answer; a close-out that papers
   over an open question gives the next breakdown a false premise.
4. **Rewrite the phase's section in the plan.** Append ` — DONE` to its heading. Open the section with one
   or two sentences on how it went: built as specified, or the main departures. Where the implementation
   departed from what a bullet specified, **say so on that bullet** rather than deleting it — the fact that
   the plan was wrong there is usually more informative than the correction. Replace **Produces** with
   **Produces (as built):** describing the contract that now exists — names, signatures, shapes — because
   that line is what the next breakdown codes against. Do the same for **Tests**, and tick the task
   checkboxes. Do not cite commit hashes; the plan is deleted when the work ships and they add nothing a
   reader needs.
5. **Correct anything downstream that the phase invalidated.** If the built contract breaks a later
   phase's premise, add a short note to that phase's section of the plan saying what changed, and raise it
   in the report. Do not re-plan the later phase; that is the developer's call.
6. **Promote what the code cannot say.** Some findings cost an hour to discover and are invisible in the
   diff — a bundler that copies a module per import path, a library that fails at class-definition time,
   an ordering that only matters under one flag. The `-phaseN.md` is about to be deleted and the plan
   follows when the work ships, so these need somewhere durable:
   - **A comment at the site**, when there is a site — that is the version that cannot go stale
     separately from the code. Add it; the developer reviews it with the rest of the diff. Follow the
     project's comment conventions; state the constraint, not the history.
   - **The developer's own edits stay.** Before adding to or rewording an existing comment, check its
     recent history. If the developer trimmed, reworded, or removed commentary there, that was deliberate:
     do not expand or restore it. Put the finding in the PR list below instead.
   - **A `**For the PR description:**` list** at the end of the phase's plan section, for anything with no
     single home. The plan lives until the work ships, and a PR description is drafted at each PR boundary.
7. **If this phase ends a PR, draft that PR's description.** Gather the `**For the PR description:**`
   lists from the phases in that PR (the plan's Delivery line says which) into one draft, shaped to the
   project's PR template if it has one, and append it to the end of the plan under
   `## PR description draft — <PR title or phase range>`. Include the declined review findings. With one
   PR per plan there is one draft, written at the last phase; with a stack there is one per PR, each
   written as its PR's last phase closes, and the draft for the top PR opens by listing the earlier PRs in
   the stack, in order. Each list was written when its phase closed, and the plan is deleted when the
   work ships, so this is the only point where they are in one place.
8. **Delete the `-phaseN.md`.** Everything it held is now in the plan, the code, or the comments.
9. **Report.** The `plans/` directory is usually untracked, so the developer will not see your plan edits
   in a diff — this report is how they find out. Say which plan sections you rewrote and the substance of
   each departure, any gap you fixed, every comment you added (with `file:line`), the review's outcome (findings applied, declined, or the
   review waived), any downstream phase you flagged, that the `-phaseN.md` was deleted, and which phase is next — or, after a phase that ends a PR, that its
   PR description draft is at the end of the plan. Then stop. The next breakdown is the developer's to
   start.
