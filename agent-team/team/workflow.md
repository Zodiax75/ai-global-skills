# WORKFLOW

The standard flow for a feature or a new project. The orchestrator may skip phases
that do not apply (e.g. no UX for a backend-only change) but must say so to the user.

```mermaid
flowchart TD
  U[User request] --> O[Orchestrator: clarify scope]
  O --> RA[requirements-analyst]
  RA --> RR[requirements-reviewer]
  RR -- revise --> RA
  RR -- approved --> G1{{G1: user approves requirements}}
  G1 --> UX[ux-designer]
  G1 --> AR[architect]
  UX --> AR
  AR --> G2{{G2: user approves UX + architecture}}
  G2 --> PL[Orchestrator: split into dev tasks]
  PL --> DEV[developer]
  DEV --> TST[tester]
  TST --> CR[code-reviewer]
  CR --> SR[security-reviewer]
  SR -- findings --> DEV
  SR -- clean --> UXR[ux-designer: UX review]
  UXR --> G3{{G3: user approves release}}
  G3 --> DEP[deployer]
  DEP --> DONE[Orchestrator: final report]
```

## Phases

| # | Phase | Role(s) | Input | Output (in `.team/`) | Exit criterion |
|---|---|---|---|---|---|
| 0 | Kickoff | orchestrator | user request, `team.yaml` | `state.md`, `context.md` | scope agreed with user |
| 1 | Requirements | requirements-analyst | `context.md` | `requirements/requirements.md` | analyst `status: done` |
| 2 | Requirements review | requirements-reviewer | requirements | `results/T-xxx.md` (review) | verdict `approved` or max rounds |
| G1 | Gate | user | requirements + review | decision in `state.md` | user approves |
| 3 | UX design | ux-designer | requirements | `design/` (flows, screens, tokens, a11y) | `status: done` |
| 4 | Architecture | architect | requirements, design | `decisions/ADR-*.md`, `architecture.md` | `status: done` |
| G2 | Gate | user | UX + architecture | decision in `state.md` | user approves |
| 5 | Planning | orchestrator | architecture | dev tasks `tasks/T-*.md` | tasks are small and independent |
| 6 | Build | developer | dev task | code + `results/T-*.md` | build passes, criteria met |
| 7 | Test | tester | requirements, code | tests + report | tests pass |
| 8 | Code review | code-reviewer | diff | review report | no `blocker`/`major` findings |
| 9 | Security review | security-reviewer | diff | review report | no `blocker`/`major` findings |
| 10 | UX review | ux-designer | running app / screens | review report | no `major` findings |
| G3 | Gate | user | all reports | decision in `state.md` | user approves |
| 11 | Release | deployer | approved build | release notes, artifacts | deployed / packaged |

## Briefing

Phases 1 (requirements), 3 (UX design) and 4 (architecture) – and schema design by
the db-engineer – always start with a **briefing**: the worker interviews the user
through the orchestrator, one question at a time, and creates nothing until the
user confirms the brief (`protocols/briefing.md`).

## Parallelism

- Independent tasks (e.g. two features with no shared files) may run in parallel
  worker terminals. Tasks that touch the same files must run one after another.
- Reviews of the same diff (code + security) may run in parallel.
- At most `limits.max_parallel_agents` (default **3**) workers at once.

## Mentor mode

When `team.yaml → mentor_mode: true`, after every phase the orchestrator explains to
the user, in the user's language (`user_language`, default `auto`): **what** was done, **why**, **what came out**
(with file paths), and **what comes next** – then waits for questions or "continue".

Inside each phase, **every worker** also follows `protocols/mentor.md`: it explains
its plan before acting (the user confirms they understand), then works in small
steps (max. `mentor.max_files_per_step` files), each explained and confirmed.
