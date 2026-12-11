---
name: relay-build
description: Use when executing a written implementation plan whose tasks are mostly independent, and your harness can dispatch subagents. Each task goes to a fresh implementer subagent, then a fresh reviewer gates it on spec and quality, and one strong reviewer checks the whole branch at the end.
---

# Relay Build

You are the controller. You never write the code yourself: you hand each task
to a fresh implementer, have a fresh reviewer gate it, keep a ledger, and make
the calls nobody else can. Subagents get only what their task needs, never
your session history, so they stay focused and your context stays free for
coordination.

**Use it when** you have a plan with mostly independent tasks and a subagent
tool. Tightly coupled tasks, no plan, or no subagents: run the plan inline or
plan first.

## Ground rules

- **Run to the end.** No "should I continue?" and no progress check-ins.
  One short line between tool calls is plenty.
- **Rule, don't stall.** Conflicts, ambiguity, plan defects: decide. The spec
  is the authority, the plan argues from it, your judgment fills the gaps.
  Write each decision to the ledger as
  `Ruling: <decision> — <why> — <cost if wrong>` and keep going.
- **Only four things stop you:** a destructive or irreversible operation, a
  security-sensitive action, a side effect outside the working tree (merge,
  push to a shared branch, publish), or a plan so broken every path is a guess.
- **Files, not pastes.** Briefs, reports, and diffs travel as file paths.
  Whatever enters your context stays there for the rest of the session.
- **One implementer at a time.** Parallel implementers collide.
- **Subagents don't spawn subagents.** Implementers and reviewers do their own
  work; review seats come only from you.

## Setup

1. Work on a branch or worktree, never directly on main without consent.
2. `bash <skill-dir>/relay ws PLAN` prints this plan's scratch dir
   (`.relay/<plan-name>/`, git-excluded). Everything for this plan lives there.
3. **Ledger** at `<ws>/ledger.md`. If it exists and its first line names
   this plan, tasks marked `complete` are done: skip them and resume at the
   first one that isn't (mid fix loop: resume at the next round). Otherwise
   create it with first line `# Relay ledger — plan: <path>`. After compaction,
   trust the ledger and `git log` over memory; re-running finished tasks is
   the most expensive failure there is.
4. Read the plan once (and its spec, if it names one; note in the ledger if it
   doesn't). Make a todo per task.
5. **Pre-flight scan**, written to the ledger as a table: one row per pair of
   tasks sharing a file or interface (what one produces vs. what the other
   consumes), one row per task checking it agrees with itself (its tests vs.
   its code, files created vs. files touched later). Rule on every conflict
   before Task 1.

## Pick models deliberately

Always name the model when dispatching; an omitted model inherits your
(expensive) one.

| Role | Tier |
|---|---|
| Implementer, plan contains the complete code | cheapest |
| Implementer, prose spec or multi-file integration | mid |
| Implementer, needs design judgment | most capable |
| Task reviewer | mid floor, higher for subtle or risky diffs |
| Re-review of a small fix | cheap to mid |
| Fix rounds 4–5 | one tier above the stuck implementer |
| Final whole-branch review | most capable |

Cheap models take 2–3× the turns on multi-step work, so "cheapest" only pays
off on transcription-style tasks.

## Per task

1. **Brief.** Record `BASE=$(git rev-parse HEAD)`. Run
   `bash <skill-dir>/relay brief PLAN N` (needs `### Task N` headings).
   For several tiny same-shape edits across files, write one brief covering
   all of them and treat the batch as one task.
2. **Dispatch the implementer** with [implementer.md](implementer.md): one line
   of context, the brief path ("your requirements; use its values verbatim"),
   interfaces from earlier tasks, your resolution of any ambiguity, pointers
   to related ledger entries, and the report path `<ws>/task-N-report.md`.
   Exact values live only in the brief. Never paste prior-task history. Note
   the agent's id; fix rounds resume it.
3. **Handle the reply.** Answer questions fully before work starts.
   - DONE → step 4.
   - DONE_WITH_CONCERNS → correctness or scope doubts get resolved first;
     observations get noted, then review.
   - NEEDS_CONTEXT → supply it and re-dispatch.
   - BLOCKED → change something: more context, a stronger model, a smaller
     task, or a ledgered ruling that corrects the plan. Never retry unchanged.
4. **Review.** `bash <skill-dir>/relay diff PLAN $BASE HEAD` writes the review
   package (never use `HEAD~1`; it drops multi-commit work). Dispatch
   [reviewer.md](reviewer.md) in *task review* mode with the brief, report,
   package, and the plan's binding constraints copied verbatim. Don't ask it
   to re-run tests the implementer ran, and never pre-judge findings ("don't
   flag X", "at most Minor"). Both verdicts, spec and quality, are required.
   Resolve any "⚠️ cannot verify" item yourself; a real gap counts as a spec
   failure.
5. **Fix loop** when spec fails, or there is any Critical/Important finding.
   Minors go to the ledger as `Task N: minor (deferred): …` and never enter
   the loop. A finding that contradicts the plan text is yours to rule on
   first, with the spec as authority.
   - Rounds 1–3: resume the same implementer with the findings verbatim.
     Rounds 4–5: a fresh implementer on a stronger model, told "a prior
     implementer tried this N times; read the report file."
   - Each round: implementer fixes, re-runs the covering tests, appends a fix
     report (tests, command, output). Then a scoped re-review: `relay diff`
     from the head the last review saw, [reviewer.md](reviewer.md) in
     *re-review* mode. New breakage joins the list; out-of-scope notes become
     deferred minors.
   - Ledger: `Task N: fix round R/5 (X addressed, Y open — …; commits a..b)`
   - Never fix it yourself. After round 5, adjudicate each open finding:
     wrong or contestable → park with a ruling; real but nothing builds on
     it → park as deferred; real and load-bearing → rule the smallest
     unblocking change and carry it into the next dispatch. No silent drops.
6. **Complete.** Ledger `Task N: complete (commits a..b, review clean)` or
   `(…, K parked)`, mark the todo done, move on.

While subagents run, keep doing local bookkeeping. When idle, wait in bounded
5–10 minute stretches and check for children that finished without reporting.

## Final review and finish

1. `relay diff PLAN $(git merge-base main HEAD) HEAD` and dispatch one
   most-capable reviewer on the whole branch, pointing it at the ledger's
   deferred minors and parked findings to triage.
2. If it finds issues, send the **whole list to one fixer**, then one scoped
   re-review. Adjudicate leftovers as in the fix loop. There is no second wave.
3. Report to the user, under **Rulings I made**, every `Ruling:` line from the
   ledger in order, each with its cost if wrong. A ruling that dies with the
   workspace was a decision made in secret.
4. Delete `<ws>` (git history is the record now; leave other plans' dirs
   alone) and hand off the branch for merge or PR.

## Traps

- "Close enough on spec." A spec gap means not done.
- "I'll just fix it myself." That pollutes your context and skips review.
- "One more round will converge." Past the cap the problem is structural.
- "The fix was tiny, skip re-review." That is how regressions land.
- "The implementer had its own reviewer check it." That's a duplicate seat
  and a defect, not extra rigor.
