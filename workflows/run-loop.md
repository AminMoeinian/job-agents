# Workflow: the run loop

```
brain/ ──► agent (job.md + good.md + lessons.md) ──► judge (1–5)
                                                        │
                              ≤3: return with fix ◄─────┼──► scores.md
                              4–5: human go/no-go ──────┘
                                        │
                              human correction ──► lessons.md
```

1. Agent reads `brain/` inputs, `job.md`, `good.md`, and `lessons.md`.
2. Agent produces output. It does not send, publish, or commit anything
   external.
3. Judge scores 1–5 against `good.md` (see `judge/judge.md`) and logs the
   entry in `agents/<name>/scores.md`.
4. Score ≤3: output returns to the agent with the specific fix. Repeat
   at most twice; then escalate to the human with what is stuck.
5. Score 4–5: human decides go/no-go. Approval is for that output only.
6. Every human correction is proposed as a `lessons.md` entry
   (wrong / why / rule) and committed after approval.

Escalate immediately, whatever the score, when: a prohibition may have
been violated, inputs contradict each other, or the task's cost/risk grew
beyond the spec.

## Running the judge in practice

Pick the lightest option your tool supports:

- **Subagent (preferred):** spawn a separate read-only subagent with only
  `judge/judge.md`, the agent's files, the task input, and the draft output.
  Log as `independent`.
- **Fresh chat / CLI pass:** run a second prompt in a new session passing only
  those files and the output. Log as `independent`.
- **Same-session fallback:** if your tool cannot spawn a separate context, run
  the rubric in the current chat and log explicitly as `same-context`.
