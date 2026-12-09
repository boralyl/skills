# Design notes: phase-breakdown and the mental-model problem

**Date:** 2026-08-24 (v1.1.x), 2026-08-25 (v1.2.0), 2026-08-26 (evidence), 2026-11-16 (v1.3.0), 2026-11-17 (v1.4.0)
**Subject:** v1.0.0 → v1.4.0

Why the skill was changed, the evidence behind it, and the ideas considered and not built. The
worked case throughout is PROJ-1399 in a Django + TypeScript monorepo: phases 3–5 of the original plan drove the
v1.1.x and v1.2.0 changes, and phases 3–7 of the v3 rewrite are the first run under them.

## The problem

The skill exists so the developer implements by hand and keeps their mental model of the code. After
PROJ-1399 phases 3–5 the model did not hold: the specific failure was being unable to give another
engineer an overview of the change.

The diagnosis is a zoom-level mismatch, not a retention failure. Every artifact in the pipeline sits at
one of two zoom levels and the needed one is neither:

- The plan (`plans/active/PROJ-1399.md`) has `## Flow` and `## Design decisions`, but they were written
  before any code existed and drifted.
- The `-phaseN.md` breakdowns are step level throughout: this file, these lines, this trap.
- Nothing ever produces a narrative of the thing **as built** — what flows where, where the seams are,
  what fails and how. That document was never written, so it could not be recalled.

Second contributor: the breakdown pre-decides. Every step carries a **Why:** line handing over the
conclusion of exactly the reasoning that would have made the decision memorable. You retain what you had
to decide, and across phase 4's six steps almost nothing was decided by the developer.

Retention was wanted for three things, all system level rather than step level: knowing the gotchas when
planning future work, reviewing teammates' PRs in the same area, and explaining how it works.

## The evidence

From phase 4's own `## Status — DONE` section, three of six steps diverged:

1. `agent-schemas` had to be bumped `0.14.2` → `0.15.0` (four pins plus `uv.lock`) — step 0's contingency
   fired, but steps 1–6 had already been written against the old pin.
2. Phase 1's `pageContext.ts` had to be split, an unplanned sub-project appearing mid-phase.
3. Step 6's test snippet was simply wrong: `screens[0].root.items[0].text == "Body one"` — that screen has
   an image, so `items[0]` is the media item.

(3) is the load-bearing observation. The *assertion* was right and came from a real consumer requirement;
the *attribute path* was invented, and the doc gave predictions and verified facts an identical
authoritative voice.

**Correction, v1.1.1.** The original reading of (3) was that the path was invented "because
`build_simple_cta_screens` did not exist when step 6 was written," and from that, distance from
already-existing code looked like the risk factor. Re-reading the phase 4 file does not support it. Step 2
writes the function out in full, including the `title → image → body → button` append order, and step 3's
`test_screens.py` unpacks that order correctly. The shape was fully determined, two steps up, in the same
document. Step 6 simply did not consult it.

So the failure was internal inconsistency, not distance. This matters because keying the grounded /
speculative split on whether a file exists on disk over-defers: it would have demoted step 3 — the correct,
fully-written test that was the phase's best artifact — to an assertion list, while catching step 6's bug
only as a side effect of deferral rather than by reasoning. v1.1.1 keys the split on whether the shape is
written down anywhere, an existing file or an earlier step's snippet, and adds the obligation to trace an
earlier step's code before asserting on what it produces.

Also worth noting: the divergence write-up was the densest, most durable text in that plans directory, the
skill never asked for it, and it was on the deletion path. The `pageContextStorage.ts` finding —
`NormalModuleReplacementPlugin` bundles its target once per module identifier, so state in the replaced
module is per-copy, and the re-export must use the `@app/renderer/...` alias because the plugin
rewrites a module's resolved file but not its directory — is invisible from reading the code and will
bite someone again.

## What changed in v1.1.0

One coherent rule set, three parts:

1. **Classify each step grounded or speculative.** Speculative means its body depends on a file an earlier
   step in the same phase creates or reshapes. Only grounded bodies get written up front.
2. **Checkpoint before the first speculative step.** One per phase, two maximum, with an observable resume
   trigger. The resuming session is a stranger, so the file carries a resume brief (read these, confirm
   these, then write those). Deviations get recorded at the checkpoint before any step is written — which
   makes phase 4's hand-written retro an automatic byproduct rather than a discipline.
3. **Invert test ordering where the code under test already exists.** Existing code plus new behaviour
   means a full failing test *before* the implementation step; new code with a consumer-fixed contract
   gets an assertion list only; new code with no fixed contract is deferred.

Rejected as a design: full per-step interaction with no up-front document. It costs the whole-phase view
(the developer's actual complaint), makes ordering mistakes harder to catch, requires the agent in the
loop continuously, and drifts toward pairing. The checkpoint hybrid keeps the skeleton — scope, contract
facts, step titles, sequencing, diff estimate — and defers only speculative bodies.

## What changed in v1.2.0

Pairing with a planner. `technical-planner` was written for the agent-implements-it path and its
assumptions fought this skill: phases sized by context window rather than by what a person can type in a
sitting, no statement of what a phase consumes or produces, global Testing and Affected Files sections
this skill had to slice per phase, and ADR machinery that was never used. `implementation-planner` is the
replacement for the hand-implemented path; `technical-planner` keeps the other one, minus the ADR
sections.

Three things land on this side of the seam:

1. **Read the phase's Consumes / Produces / Tests headers** (§2), with the grounding asymmetry spelled
   out: a previous phase's Produces was rewritten at close-out and describes real code, while the current
   phase's is a proposal written before that code existed.
2. **A split agreed here goes back into the plan** (§3). Phase 2 of PROJ-1399 became 2a/2b in the
   breakdown files while the plan still said "Phase 2", and the two disagreed for the rest of the work.
3. **Close-out (§7)**, triggered by the developer reporting the phase landed: rewrite that phase's plan
   section to say what was actually built and update Produces to the real contract, then promote findings
   that are invisible in the diff into a comment at the site or the PR description before the files are
   deleted.

Close-out is the mechanism that keeps a plan honest phase over phase, which matters more here than in a
planner-only workflow: the plan is the input to the next breakdown, so a stale Produces line is not just
documentation drift, it is a research pass spent on a wrong premise.

## Evidence from PROJ-1399 v3, phases 3–7 (2026-08-26)

The whole rewrite shipped under v1.2.0 — a fresh plan (`plans/PROJ-1399-tour-generation-v3.md`) from
`implementation-planner`, five phases, each broken down and then closed out. First run of the paired
skills end to end, and it settles two of the open questions below.

**The checkpoint rule fired zero times.** All five breakdowns open with "Single pass, no checkpoint."
Phase 5 was named below as the natural trial; it came out fully grounded, as did the other four,
including phase 6 (eight steps, ~680 lines, a restructure of a live file). Two readings, and it is worth
knowing which:

- v1.1.1's keying is doing its job. Once "grounded" means *written down anywhere* rather than *exists on
  disk*, a breakdown that shows each step's code in full leaves nothing for a later step to invent, and
  the phases that would have needed a checkpoint under v1.1.0's keying no longer do.
- Or the machinery is close to dead weight, and its real value is the *obligation to classify* — the
  sentence "every shape this phase depends on is on disk" at the top of each file is a claim the author
  had to justify, which is most of the benefit whether or not a checkpoint follows.

Either way, do not delete it on one clean run; a phase where the plan is wrong about a contract is what
it is for. But stop expecting it to fire routinely.

**Test-first held, and the cycle is fast enough.** Phases 6 and 7 both put the test step first
(`Step 1 — tests/test_populate.py: pin the fallbacks before writing them`, and `the three cases, red
until step 3`) and neither reported the ordering as friction. Numbers, since the question below was
whether a container round trip kills the loop: 5 `SimpleTestCase` tests in `test_tour_spec.py` run in
0.25s, and the full `test_populate.py` is 38. `SimpleTestCase` with no DB is what makes it work — the
red-green gate is realistic for pure functions and stubbed clients, and the coarse-step fallback should
be reserved for anything that needs the database.

**Close-out is the mechanism that paid.** Phase 7's section reads: "**No deviations** — every step
landed as the phase doc specified it, which is what phases 3–6's close-outs bought: each contract this
phase called was read off disk rather than predicted." That is the v1.2.0 §7 thesis confirmed on the one
phase that consumed all four of the others.

Three findings from the run that generalise, none of which any step predicted:

1. **`pydantic.ValidationError` is a `ValueError`.** Phase 3's breakdown wrote
   `pytest.raises(ValueError)` for a `zip(..., strict=True)` mismatch; the implementation changed it to
   `match="zip"`, because without that the test passes on *any* validation failure and stops exercising
   `strict=True` at all. A `raises` with no `match` is worth flagging whenever the code under test also
   validates.
2. **A "defer the plumbing" split can be blocked by lint config.** Phase 6's doc offered moving the flag
   wiring to phase 7 on the grounds that nothing catches an inert parameter. True for the unused
   *argument* (ruff's `ARG` was not selected) and false for the unused *local*: `F841` is on. Check the
   selected rule set before offering a split that leaves something dangling.
3. **The thing worth promoting was found by the second implementation.** Running both paths side by side
   showed the *old* templates were wrong — body copy rendered at header weight, and a DSL missing its
   headline and image entirely. Invisible until there was something to diff against, and destined for
   the PR description under §7.4 since the templates die with the flag.

## What changed in v1.3.0

**Close-out moved into the breakdown.** Under v1.2.x the loop was: break down, implement, ask a second time
for close-out, ask for the next breakdown. The middle request was pure repetition — the developer said the
same thing after every phase, and nothing about the close-out needed their judgement up front. Now every
`-phaseN.md` ends with a `## Close out` section, and whoever implements the phase runs it as the last step.

The section is written for an implementer who never loaded this skill, so it carries the procedure, not a
pointer to §7. Its real value is what the breakdown author already knows from the research: the exact plan
heading, the diff base, the Produces bullets most likely to need an "as built" note, the later phases that
consume this one, and promotion candidates. §7 is still invocable on its own for hand-implemented phases.

Decisions that came with it:

- **The phase is marked done by its own close-out**, gated on Verify. If Verify is red the close-out stops,
  changes nothing, and reports what failed.
- **Departures and gaps are handled oppositely.** A departure (the code does something different) is
  recorded and never reverted — often the developer changed it by hand for a reason. A gap (something
  specified is missing) is fixed when the fix is obvious; otherwise close-out stops and asks before marking
  the phase done.
- **Comments are added, not proposed**, since they land in the diff the developer reviews anyway — but
  commentary the developer recently trimmed or reworded is left alone.
- **The `-phaseN.md` is deleted at close-out**, once its findings are in the plan or the code. The plan is
  what the next breakdown reads.
- **No commit hashes in the plan.** It is deleted when the work ships; hashes added nothing a reader used.
- **The diff base is named explicitly.** PROJ-1548's phases each live on a branch stacked on the previous
  one, so `main...HEAD` shows every phase so far.
- **The last phase drafts the PR description** from each phase's `**For the PR description:**` list.
- **Not added: a dev-log entry at close-out.** That is one developer's workflow, not the skill's.

**Evidence (PROJ-1548, 2026-11-16).** Three evals in isolated worktrees, one run each:

1. Breaking down phase 6: v1.3.0 wrote a specific, pre-filled close-out section; v1.2.1 wrote none.
2. "Close out phase 5" against a plan rewound to its pre-close-out state: both versions recorded the
   flat-vs-nested departure correctly. v1.2.1 cited four commit hashes and kept the `-phase5.md` pending
   the developer's say-so; v1.3.0 did neither.
3. An agent with **no skill loaded**, given only the phase 6 breakdown from (1) and the shipped commit,
   ran the close-out correctly, and found a real gap: a "no footer" assertion the breakdown specified was
   never added. That run is what prompted the gap rule above; under v1.3.0 it only recorded the gap.

The close-out run also re-expanded a comment the developer had just trimmed by hand, which is where the
"leave the developer's edits alone" rule comes from.

**Checkpoints, again.** The developer reports roughly three months of daily use without a single
breakdown that needed one, on top of PROJ-1399 v3's five phases with zero. The machinery is a candidate for
removal; it is kept for now only because nothing has argued for cutting it yet beyond disuse.

## What changed in v1.4.0 (with `implementation-planner` 1.2.0)

**Delivery and review.** A phase is often one pull request in a stack, but not always, and nothing in the
pair knew. Two changes, one depending on the other.

1. **The planner asks how the work ships** in discovery and records a `**Delivery:**` line: single PR,
   stack, or mixed, with the phase-to-PR mapping and each PR's base. It is a mapping, not a flag, because
   phases 2a and 2b can share a PR while 3 stands alone. It sharpens phase sizing (a PR-ending phase must be
   reviewable as one PR and mergeable without the PRs above it) and turns the close-out's diff base from
   something the breakdown author infers from branch names into a lookup.
2. **A review step before close-out**, for the phase that ends a PR. It is keyed on the PR boundary rather
   than on "each phase is a PR", so one rule covers stacks, single PRs, and mixes. Section 7 is new and
   the close-out is now section 8; the references to §7 in the earlier sections of this file mean the
   close-out as it was then.

Decisions that came with it:

- **Findings only, and the developer triages.** The reviewer is a fresh, read-only agent. The implementer
  recommends apply or decline per finding and then waits. This follows the premise at the top of this file:
  the developer stays in control of the code. An agent that applies its own reviewer's findings would
  remove the one decision point where the developer keeps their model of the change.
- **On by default, waivable.** Small phases do not need it; the developer says "skip review".
- **One round.** No loop of review, fix, review.
- **The reviewer gets scope and a look-hard list, not the author's reasoning.** The breakdown's **Why:**
  lines and callouts are the conclusions a reviewer should be reaching independently; handing them over
  anchors it. It does get the phase's non-scope, so it does not flag work a later phase owns.
- **Review-driven changes are departures.** Close-out already records departures and never reverts them,
  and its Verify gate is the "final verification after the review".
- **Declined findings go in the PR description**, with the developer's reason, to answer a human
  reviewer before they ask.
- **Stacking costs nothing here.** Phases close out before the next starts, so review fixes land before any
  upstream branch needs restacking. Feedback from human reviewers later in the stack's life is out of scope.
- **PR descriptions are per PR.** Close-out step 7 drafts one at each PR boundary, and the top PR's draft
  lists the earlier PRs in order.

**Not yet evidenced.** Like v1.3.0 at its start, this has not run against a real stack. What to watch: whether
the look-hard list makes the reviewer better or just narrower, and whether "fresh agent" in practice shares
enough tooling to follow the `code-review` skill.

## Deferred

- **Explain-back grader.** At the end of a phase, before the PR, the developer writes the overview from
  memory with no files open — ten sentences on what flows where, the seams, the failure modes — and the
  agent grades it against the real diff: what's wrong, what's missing, what stopped being true. This is
  the direct fix for the original symptom and the highest-value idea on the list. Probably its own skill;
  `branch-walkthrough` can generate the answer key, but it must run *second* or the developer reads a
  summary instead of building one.
- ~~**Durable subsystem notes.**~~ **Built in v1.2.0** as close-out step 4, with the destination ordered
  comment-at-the-site first, PR description as the fallback. A standalone note under `docs/` (the
  precedent in that repo is `docs/event-tracking.md`) is deliberately not offered as a default —
  it goes stale separately from the code it describes, which is the failure mode that got committed
  plans banned in the first place. Still open: whether reviewing teammates' PRs in an area needs
  something broader than per-finding promotion.
- **Spaced check.** A week after merge, five questions from the diff.
- **Trim snippets** in favour of signature-plus-anchor, to remove the paste temptation. Lower priority:
  this developer already opens the files.

## Open questions

- ~~Is the red-green gate realistic in that repo?~~ **Answered by PROJ-1399 v3:** yes for `SimpleTestCase`
  and stubbed collaborators (0.25s for five tests through `docker compose exec`), and phases 6 and 7 both
  led with the test step without complaint. Still untimed for anything hitting the database, and for the
  UI suite capped at two workers (`npm run test-lite`) — keep test steps coarse there.
- ~~`references/example-phase-breakdown.md` is the phase 3 breakdown — a single-pass, fully grounded case.
  It cannot illustrate a checkpoint or a pending step.~~ **Resolved in v1.1.1: keep it, unedited apart from generic renames.** It is
  the only artifact carrying density, callout ordering, and how-much-code judgement, none of which
  checkpoints changed — they changed *when* a body gets written, not what one looks like. A synthetic
  checkpointed replacement would mean inventing code for a codebase nobody can check, which the skill
  forbids for good reason. It did read as contradicting v1.1.0, since its step 4 tests in full a module
  step 3 creates; the example was right and the rule was too coarse (see the correction above). Still add
  a second reference from a real checkpointed phase if one goes sideways. **Still open after v3** — five
  more phases shipped and not one of them checkpointed, so there is still no real artifact to copy.
- ~~Phase 5 of PROJ-1399 is the natural trial for the checkpoint rule.~~ **Ran, under the v3 rewrite.**
  See the evidence section above: five phases, zero checkpoints.
- Does `implementation-planner`'s reference belong here too? The two skills now each carry one worked
  example from the same ticket — `example-plan.md` there, `example-phase-breakdown.md` here — and they
  are adjacent zoom levels on the same change. Neither cross-references the other yet. Probably fine;
  revisit if a breakdown starts reading like a plan.
