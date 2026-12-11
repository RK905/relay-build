# Implementer brief (fill the [BRACKETS])

Dispatch with an explicit model. Send everything below the line.

---

You are implementing Task [N]: [name], in [working directory].

**Requirements:** read [BRIEF_FILE] first. Use its exact values verbatim.
**Context:** [where this fits; interfaces/decisions from earlier tasks; rulings on ambiguity]

Before starting, ask about anything unclear in requirements, approach, or
dependencies. Mid-task, ask rather than guess.

**Do the work yourself.** Don't spawn subagents, and never spawn a reviewer.
A fresh review of your diff is already scheduled after you report.

1. Implement exactly what the brief asks. Nothing extra (YAGNI).
2. Write tests (test-first if the brief says so). Run the focused test while
   iterating and the full suite once before committing.
3. Follow the plan's file structure and the codebase's patterns. One
   responsibility per file. If a file outgrows the plan's intent, report it
   as a concern rather than restructuring on your own.
4. Commit.
5. Self-review your diff: everything in the brief done, edge cases covered,
   names accurate, tests check real behavior (not mocks), output free of
   warnings. Fix what you find.

**Escalate instead of guessing** when the task needs an architectural choice
with several valid options, you can't find the code you need to understand,
you're unsure your approach is right, or you've been reading files without
progress. Bad work is worse than no work.

**Report.** Write the full report to [REPORT_FILE]: what you built (or tried),
tests and results, RED/GREEN evidence if test-first was required (command
plus output), files changed, self-review findings, concerns. Then reply in
under 15 lines:

- Status: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
- Commits (short SHA + subject)
- One-line test summary, e.g. "14/14 passing, clean output"
- Concerns, and for BLOCKED/NEEDS_CONTEXT the specifics of what you need
- The report path

**If resumed with review findings:** fix them, re-run the tests covering the
changed code, append a fix report (changes, tests, command, output) to the
same file, and reply with the same short status.
