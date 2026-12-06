# RUNTIME: Claude Code

How team roles run on Claude Code. Primary runtime for the orchestrator,
designers, architects and reviewers.

## 1. Orchestrator
Runs as the **main interactive session** in a Herdr pane, in the project root:

```
cd <project>
claude
> Spusť tým agentů.        # loads the agent-team skill (SKILL.md in AI_TEAM_LIB)
```

Fallback if the skill is not picked up:
`> You are the orchestrator. Read $AI_TEAM_LIB/SKILL.md and follow it.`

## 2. Workers in Herdr panes (default)
Each worker is a **separate Claude Code process** in its own Herdr pane, started by
the orchestrator with the launch command from `team.yaml`:

```
claude "{bootstrap}"
```

Why separate processes and not built-in subagents: every worker gets its own full
context window, the user can watch and interrupt each pane, and the same flow works
for Pi/local models.

Permission handling:
- Default: the worker asks for permission on edits/commands; Herdr shows the pane as
  *blocked*; the orchestrator decides or asks the user (see `protocols/herdr.md`).
- For trusted, well-scoped dev tasks you may add an auto-accept-edits permission
  mode to the launch command in `team.yaml` (check `claude --help` for the current
  flag name). Never use a mode that bypasses all permissions.

## 3. Optional: roles as Claude Code subagents
For small projects or quick reviews the orchestrator may use built-in subagents
instead of panes. Subagents are Markdown files with YAML front matter;
project-level files in `.claude/agents/` override user-level `~/.claude/agents/`.

To expose a role as a subagent, create `.claude/agents/<role>.md` with:
- `name`, short `description` (descriptions consume context – keep them to one line),
- `tools` – **reviewers get read-only tools** (Read, Grep, Glob) plus Write limited by
  instructions to `.team/results/`,
- body: "Read and follow `$AI_TEAM_LIB/team/TEAM.md`, `$AI_TEAM_LIB/roles/<role>.md`
  and the overlays listed in `team.yaml`."

Keep the library as the single source of truth – the subagent file only points to it.

## 4. Skills
`~/.claude/skills` points to the shared `ai-global-skills` repo, so skills placed
there (`agent-team`, `herdr`, ...) are available on every machine after `git pull`.
External skills from `team.yaml → external_skills` that are installed per machine
(e.g. with `npx skills add ... -g`) may land in `~/.agents/skills` – check that
Claude Code actually sees them.

## Sources
- Claude Code docs: *Create custom subagents* (file format, locations, priority,
  description length warning).
- Claude blog: *How and when to use subagents in Claude Code* (read-only reviewers).
