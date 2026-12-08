# PROTOCOL: Mentor mode for all roles

Applies when `team.yaml → mentor_mode: true`. The user wants to **understand** the
work, not just receive it. Every worker – developer, tester, deployer, reviewers,
designers, analysts – explains before acting, checks understanding, and then works
in small, explained steps. Twenty unexplained files is a failure, even if they work.

Creative roles first do the briefing (`protocols/briefing.md`); mentor mode starts
after the brief is confirmed. All other roles start with mentor mode directly.

## Worker procedure

### Step 1 – Plan and explain (before touching anything)
Write `.team/plans/T-xxx.md`:
- **Goal** in one sentence (what the task achieves for the user).
- **Approach** – how you will do it and **why this way** (name the pattern or best
  practice and say in one line what it is good for).
- **Steps** – numbered, each small and understandable on its own
  (max. `mentor.max_files_per_step` files per step, default 3). For each step:
  what you will create/change, and what the user will be able to see or run after it.
- **New terms** – short plain-language explanations of concepts the user may not
  know (e.g. "dependency injection = …").
- **Questions** you still have (if any).

Then report and wait:
```
hc send <ORCH> "T-xxx PLAN READY - .team/plans/T-xxx.md"
```
Do not start step 1 before you receive `GO`.

### Step 2 – Work in steps, explain each one
For each step:
1. Do only that step.
2. Verify it (build/test/run what applies).
3. Append to `.team/plans/T-xxx.md` under `## Step N – done`:
   - **What I did** – files and their purpose (one line each).
   - **Why** – the reasoning in plain words.
   - **Key part** – the 5–20 most important lines (code, config, test) with a short
     explanation of what they do. Not whole files.
   - **How to see it** – a command to run or a place to look.
4. Report and wait:
   ```
   hc send <ORCH> "T-xxx STEP N/M DONE - .team/plans/T-xxx.md"
   ```
   Continue only on `GO`. On a question, answer it in the plan file
   (`### Q&A`) and report `T-xxx ANSWERED`.

If the user says to continue without stopping (`GO ALL`), finish the remaining
steps but still write the step notes.

### Reviewers in mentor mode
Plan = what you will check and why (which checklist areas matter for this change).
Result = findings explained in plain words: what the problem is, why it matters,
what a fix looks like. No step-by-step pauses needed during the review itself.

## Orchestrator procedure
1. Put `Mentor: on` in every task file when `mentor_mode: true`.
2. On `PLAN READY`: read the plan and explain it to the user **in their language,
   in plain words** – goal, approach and why, the steps, new terms. Then check
   understanding with one question, e.g.
   > *„Dává ti ten postup smysl? Chceš některý krok nebo pojem vysvětlit podrobněji,
   > nebo něco změnit?“*
   - Answer the user's questions yourself where you can; relay technical ones to the
     worker (`hc send <t> "Q: ..."`).
   - Send `GO` only after the user says they understand and agree. Relay requested
     changes to the plan instead.
3. On `STEP N/M DONE`: explain the step from the plan notes – what was done, why, the
   key part (show the short excerpt), how to see it – and ask whether it is clear.
   Send `GO` (or `GO ALL` if the user asks) only after the user's OK.
4. Do not judge the user's understanding by yourself ("je to jasné") – ask.
5. Keep explanations short: a few sentences per step, the excerpt, one question.
   The user can always ask for more detail.

## Settings (`team.yaml`)
```yaml
mentor_mode: true
mentor:
  max_files_per_step: 3     # menší kroky = snazší pochopení
```
With `mentor_mode: false` workers skip the plan/step pauses (briefing for creative
roles still applies).
