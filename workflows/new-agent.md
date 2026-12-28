# Workflow: create a new agent

1. **Interview first.** The model interviews the human about the job:
   at most 10 questions, one at a time. Each answer fills one field of
   `job.md` (mission, repeat work, reads, never, needs my OK, schedule,
   good work). Do not build anything before the interview.
2. **Write the spec.** Copy `agents/_template/` to `agents/<name>/` (this
   creates `job.md`, `good.md`, `lessons.md`, and `scores.md`) and fill
   `job.md` from the answers. Read it back to the human for approval.
3. **Teach taste.** Fill `good.md` together: one great example, one good
   example done a different way, one bad example with the reason, and any
   obvious edge cases. If no real examples exist yet, draft them and mark
   them as drafts.
4. **Wire the judge.** Point `judge/judge.md` at this agent's files.
   Confirm the loop: agent → judge → `scores.md` → human.
5. **First run is supervised.** Run one real task end to end. The human
   reviews the judge's score and the output, corrects what is wrong, and
   the first entries land in `lessons.md` and `scores.md`.
6. **Then schedule it** if the job is recurring, at the cadence in
   `job.md`. Keep approval gates exactly as specified.
