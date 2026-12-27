# Job Agents

A small, file-based framework for building AI agents that do repeat work
reliably — no framework code, no platform lock-in. Just Markdown files,
a judge, and a learning loop.

Most agent setups fail the same way: a pile of prompts and skills, invoked
ad hoc, with no spec, no quality bar, and no memory of past corrections.
Job Agents fixes that with four ideas:

1. **Every agent has a job spec** (`job.md`), written by interviewing the
   human first — mission, repeat work, inputs, hard prohibitions, approval
   gates, schedule, quality bar.
2. **Taste is taught with examples** (`good.md`): one great output, one good
   output done a different way, one bad output with the reason it is bad.
3. **No agent approves its own work.** A separate judge scores every output
   1–5 against `good.md`. Scores of 3 or below go back automatically with a
   specific fix; only 4–5 reach the human.
4. **Every correction becomes a permanent lesson** (`lessons.md`): what was
   wrong, why, and the rule for next time — so the same fix is never needed
   twice.

Shared knowledge lives once in `brain/` and is read by every agent.

## Layout

```
brain/                  shared knowledge every agent reads
agents/
  _template/            copy this to start a new agent
    job.md              the job spec (interview output)
    good.md             examples that teach taste
    lessons.md          accumulated corrections
  support-inbox/        a complete worked example
judge/
  judge.md              how the judge scores and returns work
workflows/
  new-agent.md          interview → spec → first run
  run-loop.md           agent → judge → human → lessons
  maintenance.md        keeping specs and lessons healthy
core-rules.md           boundaries, task sizing, security (always loaded)
```

## Quick start

1. Read `core-rules.md` once; it applies to every agent.
2. Follow `workflows/new-agent.md`: let the model interview you (at most
   10 questions, one at a time) and write `agents/<name>/job.md`.
3. Add examples to `good.md`. This is the highest-leverage file you own.
4. Run the loop in `workflows/run-loop.md`. Let the judge bounce weak work
   before it reaches you.
5. Correct what slips through; record each correction in `lessons.md`.

## Design principles

- **Files over frameworks.** Markdown in git: diffable, reviewable,
  portable across models and tools.
- **Smallest adequate process.** Trivial work skips ceremony; substantial
  work gets spec and review. See `core-rules.md`.
- **Boundaries are explicit.** What an agent must never do, and what needs
  human approval, is written in its spec — not implied.
- **Improvement is cumulative.** Lessons are proposed, approved, and kept;
  recurring lessons are promoted into the spec or core rules.

## License

MIT
