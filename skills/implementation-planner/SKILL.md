---
name: implementation-planner
description: |
  Plan a feature, refactor, or bugfix as a sequence of phases, with the `phase-breakdown` skill
  expanding each phase into a technical implementation that a developer or an agent can carry out.
  Use when asked to "plan", "architect", or "design" an implementation — "create a plan for...",
  "how should we implement...", "break this into phases", "think through the architecture for...",
  "what's the best way to tackle..." Use it even when the user does not say "plan" but is asking for
  a structured breakdown of work before implementation.
  The deliverable is one markdown file in `plans/`; this skill writes no implementation code.
metadata:
  author: Aaron Godfrey
  version: 1.2.0
---

# Implementation Planning

Produce the document `phase-breakdown` consumes: the reasoning behind the shape, a data flow concrete
enough to reason from, and phases sized so each can be implemented and reviewed in one sitting.

## The division of labour

Three artifacts, and you own only the first:

1. **This skill** decides the shape and the sequence, and holds the whole-change view. One file in `plans/`.
2. **`phase-breakdown`** takes one phase, verifies it against the real code, and writes `-phaseN.md`.
3. **The implementer** writes the code: the developer, an agent, or a mix of the two, step by step.

Four consequences for how you write:

- **Plans are deleted when the work ships and are never committed.** Do not write for a reader six months
  out; write for the two people who will read it this month, one of whom is `phase-breakdown`. Anything
  worth keeping belongs in the code or the PR description, not here.
- **You are not going to implement this.** Do not plan around what is convenient to generate. Plan around
  what a person can review and hold in their head, whoever ends up typing it.
- **Later phases are predictions.** Phase 5 describes code written on top of code that does not exist yet.
  Say what it must achieve and what it consumes; do not invent signatures you cannot ground. The plan
  earns its accuracy back at close-out, not at authoring time.
- **The plan is corrected as it goes.** Each phase's section is rewritten when that phase lands, so the
  next breakdown reads facts rather than predictions. See "Close-out" below.

`references/example-plan.md` is an excerpt of a shipped plan, and it is there for two things the prose
below cannot convey: how concrete a Data Flow payload has to be before it is worth writing down, and
what a phase section looks like after close-out — annotated bullets, a real Produces, an honest "not
done". Read it before writing your first plan.

## Workflow

### Step 1: Discovery

**Scan the codebase.** Read the areas the request touches. You are looking for the pattern this work
should follow, the helper it should reuse, the nearest existing analogue, the test conventions, and any
in-flight change in the same files. A plan that fights the existing architecture gets rewritten during
phase 1.

**Ask about a Jira ticket** if the user has not mentioned one. Optional; not having one is fine.

**Ask how it will ship.** A phase is often one pull request in a stack, but not always: sometimes two
phases share a PR, sometimes the whole change is one PR. Find out which, because it changes how phases are
sized (below), what each phase's diff base is, and when the review step runs. Ask whether the work lands as
a single PR, a stack with one PR per phase, or a mix, and if a mix, which phases share one. If the
developer is unsure, assume one PR per phase and say that you did.

**Ask your clarifying questions — then stop and wait.** Surface every ambiguity and assumption in one
message: the constraint actually driving the work, the scope boundaries, related work in flight, how it
will ship (above), and any preference about approach ("I'd rather not add a dependency"). Discovery and plan writing happen in
separate turns. This is a hard rule — a plan built on a wrong assumption costs more than the questions
would have.

### Step 2: Agree the phases before writing the plan

Present the phase list — title, one line each, rough size, and which PR it lands in — and get agreement
before writing the document. The decomposition is the decision the developer most wants a say in, it is the hardest thing
to change once 700 lines are built on top of it, and confirming it costs one turn.

Say where you are unsure of the sequencing, and where a phase is large enough that you are considering
splitting it.

### Step 3: Write the plan

**Filename:** `plans/[JIRA-ID]-[short-kebab-case-name].md`, or `plans/PLAN-[short-name].md` with no
ticket. Flat directory; no subdirectories.

The structure below is a starting point, not a form to fill in. Add a section the change needs (a
permission mapping, an API contract, a migration sequence) and drop one it does not.

**A plan written mid-flight needs two sections the template does not have.** When part of the work is
already on the branch — a PoC, a phase from a superseded version of the plan — the phases you are
planning code against what is there, so an "as built" section describing it comes *before* the phase
list and carries the real signatures. Pair it with an explicit "what is *not* on this branch", because
the expensive mistake is a phase written as though a reference implementation were a base to edit. Say
in the opening paragraph which earlier plan this one supersedes and which parts of it are still worth
reading; do not delete the old file, and do not silently duplicate its alternatives analysis.

```markdown
# Plan: [Brief Title]

**Jira:** [ID or N/A]
**Date:** [YYYY-MM-DD]
**Repos touched:** [...]
**Delivery:** [single PR | stack, one PR per phase | mixed. For a stack or a mix, the phase-to-PR mapping
and the branch each PR is based on, e.g. "PR 1 = phases 1, 2a · PR 2 = phase 2b (base: PR 1) · PR 3 =
phase 3 (base: PR 2)"]

## 1. Context & Rationale (the "why")

### Problem
[The pain point or requirement, and what is forcing it now.]

### Reasoning
[Why this shape and not the obvious alternative. The trade-offs, not just the conclusion.]

### Constraints
[From the user, the business, or the code. Include anything the plan must route around.]

### Future proofing
[What this design makes easy later, and what it forecloses.]

## 2. Architectural Decisions

[Named subsections, one per real decision. Skip entirely for a small fix.]

### Risks & edge cases
| Risk | Mitigation |
|---|---|

## 3. Data Flow: [one concrete instance, end to end]

[Table of boundaries and what each carries, then the payload at each boundary.]

## 4. Implementation Phases

### Phase N — [what it delivers]
**Consumes:** [what must exist first]
**Produces:** [the contract the next phase codes against]
**Tests:** [what this phase's tests must hold, or "covered by existing tests"]

- [ ] [Specific, actionable task]

## 5. Testing & Verification
[Only what spans phases: the commands, and the end-to-end or manual check that proves the whole thing.]

## 6. Out of Scope
[What this deliberately does not cover.]

## 7. Success Criteria
[Observable end state.]
```

### Step 4: Review

Present the plan and iterate until the developer is satisfied. Then stop. Do not write implementation
code, and do not offer to — the next step is `phase-breakdown` on phase 1.

## Section guidance

**Context & Rationale** is the section that survives contact with reality. Everything below it will be
rewritten as the work lands; this is what stops the developer re-litigating a settled decision in week
three. Document the constraints that shaped the choice, not just the choice.

**Architectural Decisions** — one subsection per decision that a reviewer could reasonably disagree with.
Do not force design-pattern vocabulary onto a simple change, and do not audit yourself against SOLID for
its own sake. The risks table is usually the highest-value part; write it as "the thing that will
silently go wrong" and "what catches it".

**Data Flow** is the section that makes the later breakdowns groundable, and it is the one most often
skipped. Trace **one** concrete instance — a single record, request, or screen — through every boundary
it crosses:

- Lead with a table: boundary → what it carries. That table alone is most of the mental model.
- Then show the real payload at each boundary, with real field names and plausible real values.
  `{...}` teaches nothing; abbreviate genuine noise with `…` and keep the fields that carry meaning.
- Say what each layer *adds*, and what it deliberately does not own.
- Because these shapes are written down before any code exists, a phase that consumes them can be
  broken down into grounded steps instead of guesses.
- The reference's §3 is the calibration: real payloads at every boundary, and after each one, the two
  or three facts a reader would otherwise get wrong.

Skip it when the change does not move data across a boundary — a rename, a config tweak, a local
validation fix. Size it to the change; one small table is a legitimate version of this section.

**Implementation Phases** — see sizing below. The three header lines matter as much as the tasks:

- **Consumes** is the fail-fast list. `phase-breakdown` turns it into that phase's step 0, so name things
  that can actually be checked: an exported symbol, a dependency pin, a migration, an endpoint.
- **Produces** is the contract the next phase codes against, and it is copied into the next breakdown's
  "what the previous phase built" section. Write names and signatures, not a summary. Signatures here are
  **proposals** — say so where you are proposing rather than describing something you read.
- **Tests** names what must be held, so the breakdown can decide test ordering. The case worth naming is
  the one that fails if someone later simplifies away the load-bearing line.

Tasks are specific and actionable ("add the model and its migration"), never "implement the feature".
Group changes that must land together into one task. Include a snippet only where the exact form carries
information the prose cannot — a signature, a type, one tricky expression.

**Testing & Verification** holds only what spans phases: the project's actual test commands, taken from
its rules rather than invented, and the end-to-end or manual check that proves the whole change. Per-phase
tests live in the phase.

**Out of Scope** — include when there is real risk of scope creep, or when the ticket mentioned something
this will not address. Skip when the boundary is obvious.

**Success Criteria** — observable end state, including what should remain untouched. Skip for small
self-evident fixes.

## Sizing phases

A phase is **one concern, implementable and reviewable in one sitting, with its own verification.** Not "one
context window" — nobody is spending a context window on it.

Concrete triggers to split:

- It would break down into more than roughly ten steps.
- Its name needs the word "and": *the design defaults **and** the routes that use them*. Two concerns,
  two phases.
- Half of it is in one language or subsystem and half in another.
- Part of it can be verified today and part only once a later phase exists.

**Split at plan time, not later.** A phase that gets split during its breakdown has already wasted a
research pass, and the plan then disagrees with the file next to it. Name the halves `2a` / `2b` and give
each its own Consumes/Produces so they stand alone.

**When phases map to PRs, size for the reviewer too.** A phase that ends a PR must be something a human can
review as one pull request, and it must leave the tree green and mergeable without the PRs above it —
behind a flag, or as dormant code, if it has to. If making a phase mergeable on its own needs a flag or a
shim, say so in that phase's **Produces**. Phases that share a PR can be smaller than a PR; they cannot be
bigger than one.

Err small. A phase that lands in an afternoon and leaves the tree green is worth more than a phase that is
architecturally tidy.

## Close-out

When a phase lands, its section in the plan is rewritten to describe what was actually built — departures
called out on the bullet that predicted them, and **Produces** updated to the real contract. That is what
the next phase's breakdown reads.

`phase-breakdown` owns this step — it is the last step of every breakdown, run by whoever implements the
phase once its verification is green, and it deletes the `-phaseN.md` afterwards. For a phase that ends a
PR, a review by a fresh agent runs first (also `phase-breakdown`'s); the **Delivery** line is how it knows
which phases those are. Do not do it
speculatively here. What this skill owes it is a plan whose
phases are separable enough to be corrected one at a time.

## Execution rules

1. **Discovery, phase list, plan — three separate turns.** Do not collapse them.
2. **Never write implementation code.** The output is one markdown file. If the developer asks you to
   implement something, that is a normal request and you should just do it — but it is not this skill.
3. **Do not mark phases done** or annotate progress. That happens at close-out, after the code exists.
4. **Ground what you can, and mark what you cannot.** A proposed signature and a signature you read in a
   file must not sound identical. The developer cannot tell them apart from tone alone.
5. **Ask, don't assume.** A thirty-second question beats a thirty-minute rewrite.
