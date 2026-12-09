# Example: a close-out step

The closing section of a real breakdown: PROJ-1548 phase 6, which moved a sidebar onto shared header and
footer components. It is the last phase of its plan, and each phase sits on its own branch stacked on the
previous one, so it shows the diff-range and PR-draft items as well as the usual ones.

What makes it worth copying is how little of it is generic. The heading, the diff base, the bullets most
likely to need an "as built" note, and the promotion candidates were all known from the research and are
written in, so the implementer does not have to rediscover them at the end of a long session.

```markdown
## Close out

Run this once Verify is green. It is the last step of the phase.

1. **Gate.** Re-run every Verify command. If any fails, stop: change nothing below, and report the
   command, what failed, and the likely cause if it is apparent.
2. **Compare.** Diff against `PROJ-1548-phase5` (this branch is stacked on it; `main...HEAD` would show
   every phase), plus uncommitted changes, for the two files. Check each step above against the real
   code. Sort every difference: a *departure* (the code does something different — record it, never
   revert it) or a *gap* (something a step specified is missing).
3. **Gaps.** Fix a gap when the step spelled it out exactly and nothing suggests it was left out on
   purpose, then re-run Verify. Otherwise stop and ask the developer before going further.
4. **Rewrite the plan section** `### Phase 6 — Match the sidebar to the other journey node sidebars`
   in `plans/PROJ-1548-sequence-config-sidebar.md`:
   - Append ` — DONE` to the heading. Open with one or two sentences: built as specified, or the
     main departures.
   - Replace **Produces:** with **Produces (as built):**. The items most likely to need an
     "as built" note: the `NodeType` label casing (`'sequence'`), whether `SEQUENCE_NODE_TYPE` stayed
     module-level and private, and the footer condition (`sequence` alone, `!reason` on `action`).
     Where a bullet was wrong, say so on that bullet; do not delete it.
   - Replace **Tests:** with **Tests (as built):**: the distinct ISO dates on `DRAFT`, the new footer
     test, and the extra assertions in the archived and unresolved-key tests. Tick the four
     remaining checkboxes. Do not cite commit hashes.
5. **Downstream.** Phase 6 is the last phase, and no later section consumes it. Check §5 "Testing &
   Verification" and §7 "Success Criteria" for anything this phase made untrue, and fix it in place.
6. **Promote.** Candidates (add any you found):
   - A comment on the `DRAFT` fixture: `formatDateTime` passes a non-date through unchanged, and
     the shared fixture's dates are equal, so the dates must be distinct ISO strings.
   - For the PR description: merging `main` gave the sidebar a second divider until this phase; the
     footer now shows dates on read-only sequences, which it did not before.
   Put site findings in a comment at the site, unless the developer has recently trimmed or reworded
   the comment there; put the rest in a `**For the PR description:**` list at the end of the Phase 6
   section.
7. **PR description.** This is the last phase. Gather the `**For the PR description:**` lists from
   every phase into one draft shaped to `.github/PULL_REQUEST_TEMPLATE.md`, and append it to the plan
   under `## PR description draft`.
8. **Delete** `plans/PROJ-1548-sequence-config-sidebar-phase6.md`.
9. **Report** which plan sections you rewrote and the substance of each departure, any gap you fixed,
   every comment you added (`file:line`), that this file was deleted, and that the PR description
   draft is at the end of the plan.
```

When this ran against the shipped code, step 2 found one gap: the unresolved-key test never got its
"no footer" assertion. That is the case step 3 exists for. The step spelled the assertion out, so it is an
obvious fix rather than a question for the developer.
