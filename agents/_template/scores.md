# Scores: <agent name>

Track every judge pass here so quality trends are visible over time. A falling
average usually means `job.md` or `good.md` needs updating — not louder
prompting.

| Date | Task | Score (1–5) | Pass type | Deduction / Fix | Outcome |
| --- | --- | --- | --- | --- | --- |
| <YYYY-MM-DD> | <short task label> | <1–5> | <independent / same-context> | <specific deduction or none> | <sent / returned / escalated> |

Rules:

- Log every judged output, including retries and automatic `1`s.
- Mark `Pass type` honestly: use `same-context` if the judge did not run in a
  fresh context.
- During weekly maintenance, glance at the last ~20 rows for repeated
  deductions or a dropping average.
