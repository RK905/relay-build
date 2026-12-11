# relay-build

An agent skill that runs a written plan as a relay: a fresh implementer subagent per task, a fresh reviewer gating each one on spec and quality, and one strong reviewer on the whole branch at the end.

Works with Claude Code and any agent harness that loads SKILL.md files and can dispatch subagents.

## Why

Letting one agent grind through a long plan works until it doesn't. The context fills with every earlier task, it forgets what it already committed, it grades its own work, and it stops every few tasks to ask whether to keep going.

Splitting the work fixes most of that, but only if the hand-offs are disciplined. Otherwise you get new failure modes: dispatch prompts stuffed with pasted history, reviewers told what not to flag, fix loops that never end, subagents spawning their own duplicate reviewers, and quiet decisions nobody hears about.

relay-build is the discipline: tight briefs on disk, a ledger that survives compaction, a capped fix loop, explicit model tiers, and every judgment call written down and reported.

## How it works

```
  plan (+ spec)
     │
     ▼
  Setup ─────── branch · .relay/<plan>/ scratch dir · ledger (resume if present)
     │          read plan + spec · pre-flight conflict table · rulings
     ▼
  ┌─ Task N ─────────────────────────────────────────────────┐
  │  relay brief → implementer subagent (cheapest model that  │
  │  fits) → tests, commit, short status + report file        │
  │  relay diff → reviewer subagent: spec ✅/❌ + quality      │
  │  issues? fix loop ≤5 rounds (1-3 resume, 4-5 stronger     │
  │  model) with scoped re-reviews → then adjudicate & park   │
  │  "Task N: complete" in ledger                             │
  └────────────────────────────────── repeat, no check-ins ──┘
     │
     ▼
  Final review ─ most capable model on the whole branch · one fixer for all
     │           findings · one scoped re-review
     ▼
  Finish ─────── report every Ruling · delete scratch dir · hand off branch
```

Only four things stop it: destructive operations, security-sensitive actions, side effects outside the working tree (merge, shared push, publish), and a plan too broken to guess through.

## What's in the box

| File | Purpose |
|---|---|
| `skills/relay-build/SKILL.md` | The controller's playbook |
| `skills/relay-build/implementer.md` | Fill-in brief for implementer subagents |
| `skills/relay-build/reviewer.md` | Fill-in brief for reviewers, task-review and re-review modes |
| `skills/relay-build/relay` | One bash helper: `ws`, `brief`, `diff` |

## Install

**Claude Code (personal, all projects):**

```bash
git clone https://github.com/RK905/relay-build /tmp/relay-build
cp -r /tmp/relay-build/skills/relay-build ~/.claude/skills/
```

**One project only:** copy `skills/relay-build` into `<project>/.claude/skills/`.

**Other harnesses:** point your agent at `skills/relay-build/SKILL.md`. Codex, Cursor, Gemini CLI, and others can load it as an instruction file or rule; it needs a way to start subagents and a bash shell for the helper (without bash, the same steps are plain `git log` / `git diff` into a file).

## Usage

The skill triggers when you ask the agent to execute an implementation plan with subagents. You can also call it directly:

```
/relay-build docs/plans/2026-12-11-rate-limiter.md
```

| Input | What it is | Example |
|---|---|---|
| `plan` | A task-by-task plan with `### Task N` headings | `docs/plans/2026-12-11-rate-limiter.md` |
| `spec` (optional) | The requirements the plan argues from; usually linked in the plan | `docs/specs/rate-limiter.md` |
| `base branch` (optional) | What the final review diffs against (default `main`) | `develop` |

The helper on its own:

```bash
relay ws    docs/plans/rate-limiter.md            # → .relay/rate-limiter
relay brief docs/plans/rate-limiter.md 3          # → .relay/rate-limiter/task-3-brief.md
relay diff  docs/plans/rate-limiter.md a1b2c3 HEAD # → .relay/rate-limiter/review-a1b2c3..d4e5f6.diff
```

**Example session:**

```
You:   Execute docs/plans/2026-12-11-rate-limiter.md with subagents.

Agent: Ledger: .relay/2026-12-11-rate-limiter/ledger.md (new). Spec found.
       Pre-flight: Task 2 consumes TokenBucket.take() from Task 1, signatures
       match. Task 4 test expects 429, spec says 429 + Retry-After.
       Ruling: add Retry-After per spec — plan omitted it — one header.
       Task 1 → implementer (cheap, code in plan): DONE, 6/6 passing.
              reviewer: ✅ spec, Approved.            Task 1: complete.
       Task 2 → implementer (mid): DONE. reviewer: ❌ missing refill clamp.
              fix round 1/5 → ADDRESSED.              Task 2: complete.
       ...
       Final review (most capable): 1 Important (clock not injectable in
       middleware) → one fixer → re-review clean. 2 minors deferred.

       Rulings I made:
       1. Task 4: added Retry-After header per spec. Cost if wrong: one line.
```

## Tips

- Pair it with a plan that has exact signatures, test names, and expected output per task. [handoff-plan](https://github.com/RK905/handoff-plan) writes plans in that shape.
- No subagents, or tightly coupled tasks? Use [run-the-plan](https://github.com/RK905/run-the-plan) to execute inline instead.
- Spend money where it matters: cheapest model when the plan already contains the code, most capable for the final review.
- Interrupted? Just ask again. The ledger tells the agent exactly where to resume.

## Credits

Based on the `subagent-driven-development` skill from [obra/superpowers](https://github.com/obra/superpowers/tree/main/skills/subagent-driven-development) by Jesse Vincent, used under the MIT License. This version is renamed, rewritten, and simplified; see [NOTICE](NOTICE).

## License

MIT. See [LICENSE](LICENSE) (original copyright retained) and [NOTICE](NOTICE).
