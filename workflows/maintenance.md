# Workflow: maintenance

- **Weekly (or per ~20 runs):** skim `lessons.md`. Promote recurring
  lessons into `job.md` or `core-rules.md`; delete duplicates and stale
  entries. Check the judge's score trend.
- **When taste changes:** update `good.md` examples first; the judge and
  agent follow from there. Never fix taste by prompt-shouting.
- **When the job changes:** re-run the interview for the changed fields
  only, and update `job.md`. Specs drift silently; re-approval keeps them
  honest.
- **Keep files lean.** Every line is read often. Remove what code or
  examples already show; move detail to where it is loaded on demand.
- **Audit boundaries** after any incident: was a prohibition missing,
  unclear, or unenforced? Prefer tool-level enforcement (permissions,
  hooks, CI) over stronger wording.
