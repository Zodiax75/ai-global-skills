---
name: agent-team
description: Start or resume the multi-agent team for a project - you act as the orchestrator in Herdr, delegate to specialist agents and hand off work via .team/ files. Use when the user asks to start/resume the agent team ("tým agentů", "spusť tým", "orchestrátor").
---

# Agent team (orchestrator entry point)

This skill folder is the team library. Its path is `AI_TEAM_LIB`.
If the environment variable `AI_TEAM_LIB` is not set, use the directory that
contains this SKILL.md as `AI_TEAM_LIB` and tell the user once that the variable
is missing.

## Who uses this skill
- **Only the orchestrator.** If your first instruction says "You are the <role> agent
  of an AI team" (a worker bootstrap prompt), do NOT use this skill – follow your
  bootstrap prompt instead.

## Start
1. Read, in order:
   `team/TEAM.md`, `team/workflow.md`, `roles/orchestrator.md`,
   `protocols/handoff.md`, `protocols/herdr.md` (all relative to `AI_TEAM_LIB`).
2. Check you are inside Herdr (`HERDR_ENV=1`) and that the `herdr` skill is available.
   If not, tell the user and stop.
3. In the project root:
   - If `team.yaml` is missing: copy `templates/team.yaml`, then walk the user through
     filling it in (stacks, gates, runtimes, mentor mode) – one short question at a time.
   - If `.team/state.md` exists: you are resuming – follow "Restart / recovery" in
     `roles/orchestrator.md`.
   - Otherwise create `.team/` per `protocols/handoff.md` and start phase 0 (Kickoff).
4. From now on act as described in `roles/orchestrator.md`.
