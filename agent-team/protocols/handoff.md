# PROTOCOL: Handoff through files

Agents exchange work only through files in the project's `.team/` folder.
This keeps state visible to the user, survives restarts, and lets any runtime
(Claude Code, Pi with a local model) take part.

## Folder layout (in each project)

```
.team/
├── context.md            # goal, users, constraints, definition of done (orchestrator)
├── state.md              # plan, task board, gate decisions, open questions (orchestrator)
├── tasks/                # T-001.md, T-002.md ... (orchestrator writes, workers read)
├── results/              # T-001.md ... (each worker writes its own; reviewers' reports too)
├── requirements/
│   └── requirements.md   # requirements-analyst
├── design/               # ux-designer: flows, screens, tokens, a11y spec
├── decisions/            # ADR-001-*.md (architect)
└── architecture.md       # architect
```

Commit `.team/` to git together with the code, except anything listed in
`.team/.gitignore` (e.g. large logs).

## Task file – written by the orchestrator

Path: `.team/tasks/T-xxx.md`, from `templates/task.md`. Required sections:
`Role`, `Runtime`, `Goal`, `Inputs`, `Acceptance criteria`, `Constraints`,
`Out of scope`, `Output`. IDs are sequential and never reused.

A fix round gets a **new** task ID that references the previous task and the
review findings to address (`Supersedes: T-007`, `Findings: CR-02, SR-01`).

## Result file – written by the worker

Path: `.team/results/T-xxx.md` (same ID as the task), from `templates/result.md`.
The first lines are machine-readable front matter:

```yaml
---
task: T-xxx
role: developer
status: done        # done | blocked | failed
---
```

- `done` – all acceptance criteria are met, or each unmet one is explained.
- `blocked` – cannot continue without information/decision; list exact questions.
- `failed` – tried and could not complete; explain what was tried.

Then: summary, acceptance-criteria checklist, files changed, how it was verified
(commands run and their outcome), follow-ups, questions.

## Read-only runtimes

If the worker runs on a runtime with `readonly: true` in `team.yaml` (no write tool),
it cannot create its result file. Instead it prints the complete result file
content to its terminal between two marker lines and stops. It has no shell, so it
cannot report with `hc send` either:

```
TEAM-REPORT-BEGIN T-xxx
---
task: T-xxx
...
TEAM-REPORT-END T-xxx
```

The orchestrator waits with `hc wait <t>` until the worker stops, then reads the terminal
(`hc read --lines 400 <t>`), copies the text between the markers verbatim into
`.team/results/T-xxx.md`, and notes in `state.md` that it was saved on the
worker's behalf.

## Reporting back

Every worker ends its task by reporting to the orchestrator's terminal ID given in
its bootstrap prompt:

```
hc send <ORCH> "T-xxx <done|blocked|failed> - .team/results/T-xxx.md"
```

Keep the message short – details belong in the result file. Report also when
**stuck** (`blocked`), not only when finished.

## Local-model limits

Local models have a small context window (see `team.yaml → runtimes.*.context_window`).
For tasks on such runtimes the orchestrator must:
- keep the task file short and list only the inputs strictly needed;
- name the exact overlay sections to read instead of whole folders;
- prefer one file / one function per task.

## Rules

1. A worker reads **only** its task file and the files the task lists under
   `Inputs` (plus the library files from its bootstrap prompt).
2. A worker writes **only** its result file and the files its role and task allow.
3. Results reference files by path; do not paste large file contents into results.
4. Never put secrets in task or result files.
5. The orchestrator is the only one who edits `state.md`, `context.md` and task files.
