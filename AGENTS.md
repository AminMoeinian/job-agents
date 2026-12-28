# AGENTS.md

This repository uses the **Job Agents** framework. Read these files in order
before doing any agent work:

1. `core-rules.md` — task sizing, authority levels, boundaries, and security
   (always loaded).
2. `brain/` — shared facts, policies, and sources needed for the task.
3. For a specific agent `agents/<name>/`:
   - `job.md` — mission, repeat work, inputs, hard prohibitions, approval gates.
   - `good.md` — examples that teach taste, edge cases, and checklist.
   - `lessons.md` — accumulated human corrections.
   - `scores.md` — judge score log and quality trend.
4. `judge/judge.md` — scoring rubric and return rules (no agent approves its
   own output).

## Workflows

- Creating a new agent: follow `workflows/new-agent.md` (interview first).
- Running a task: follow `workflows/run-loop.md` (agent → judge → human →
  lessons, and log scores in `scores.md`).
- Periodic cleanup: follow `workflows/maintenance.md`.

If a tool requires `CLAUDE.md` or another filename, copy or symlink this file.
