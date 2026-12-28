# Workflow: maintenance

- **Weekly (or per ~20 runs):** skim `lessons.md` and `scores.md`. Promote
  recurring lessons into `job.md` or `core-rules.md`; delete duplicates and
  stale entries. Keep `lessons.md` lean (target ≤ 15 active entries).
- **Check the score trend:** if the average in `scores.md` is dropping or the
  same deduction repeats, update `good.md` or `job.md` before changing prompts.
- **When taste changes:** update `good.md` examples (or edge cases) first;
  the judge and agent follow from there. Never fix taste by prompt-shouting.
- **When the job changes:** re-run the interview for the changed fields
  only, and update `job.md`. Specs drift silently; re-approval keeps them
  honest.
- **Keep files lean.** Every line is read often. Remove what code or
  examples already show; move detail to where it is loaded on demand.
- **Audit boundaries** after any incident: was a prohibition missing,
  unclear, or unenforced? Prefer tool-level enforcement (permissions,
  hooks, CI) over stronger wording.
