# The judge

A separate agent (or a fresh-context pass) that scores work before the
human sees it. The producing agent never approves its own output.

## Inputs

- The task and its inputs
- The agent's `job.md` (mission, prohibitions, approval gates)
- The agent's `good.md` (examples, edge cases, and checklist)
- The agent's `lessons.md` (past corrections)
- The produced output

## Scoring (1–5)

- **5** — send as-is. Matches the great example's standard.
- **4** — good; minor polish only. Show to the human for go/no-go.
- **3** — usable core, real flaws. Return with the specific fix.
- **2** — wrong approach or missing requirements. Return with direction.
- **1** — violates a prohibition or is unusable. Return and flag.

## Rules

- Score against `good.md`, not personal taste. Cite the example or
  checklist line behind every deduction.
- Any violation of a `job.md` "Never" rule is an automatic 1, whatever
  the quality.
- Returns must name the specific fix, not "make it better".
- 4–5 go to the human. Nothing external is sent by the judge or the
  agent; sending is always a human approval gate unless `job.md`
  explicitly says otherwise.
- If the judge runs in the same context as the agent, label the review
  as a `same-context` pass, not `independent`. Never claim independence
  without a fresh context.
- Record every score in `agents/<name>/scores.md`. A falling average means
  the spec or examples need work, not louder prompting.
