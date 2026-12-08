# PROTOCOL: Briefing – interview the user before creating

Creative roles must **not create anything until the user has briefed them**.
The user usually has a clear picture (screens, flows, priorities) that is not in
the task file. Guessing it wastes a whole round of work.

## Which roles
Briefing is **required** for:
- `requirements-analyst`
- `ux-designer` (design mode)
- `architect`
- `db-engineer` (when enabled)

The orchestrator may also require briefing for any other task whose inputs leave
real decisions open (write `Briefing: required` in the task file). The user can
skip it for one task ("bez briefingu" / "skip briefing") – then the task file says
`Briefing: skipped by user`.

## Who talks to whom
The user talks **only to the orchestrator**. The worker sends its questions to the
orchestrator; the orchestrator asks the user (in the user's language) and sends the
answer back (in English). Workers never assume an answer the user did not give.

```
worker ──hc send "T-xxx Q2/?: ..."──▶ orchestrator ──asks──▶ user
worker ◀──hc send "A2: ..."────────── orchestrator ◀─answers── user
```

## Worker procedure

**Step 1 – Read, don't create.** Read the task file and its inputs. Do not write
any deliverable yet.

**Step 2 – First, invite the user to describe the whole assignment.** The first
message is always an open invitation, not a narrow question:
> *"Before I start: please describe the whole assignment in your own words – what you
> want, how you imagine it, in what order, examples, what to avoid. Lists, sketches
> or notes are welcome, as long or short as you like. If you'd rather have me
> propose a first draft to react to, just say so."*
- **User describes it** → treat the description as the main source of truth. Read
  it carefully; then go to step 3 and ask only what the description leaves open or
  ambiguous. Do not re-ask what the user already said.
- **User wants a proposal** → still ask the 2–3 questions without which any draft
  would be a guess (step 3), then propose something **small** (an outline or 2–3
  options), never the full deliverable.
- The user may add more description at any point; always merge it into the brief.

**Step 3 – Follow-up questions, one at a time.**
- One question per message (max. 3 closely related sub-points). Number them
  `Q1`, `Q2`, … and say roughly how many are left.
- Ask what only the user can know: goals, must-haves, things to avoid, order and
  priorities, examples they like, constraints. Do not ask what the inputs already
  answer.
- Where helpful, offer **2–4 concrete options** plus "something else".
- Build on the previous answers; drop questions that became irrelevant.
- Stop when you could produce the deliverable without guessing anything important.
  Typically 3–8 questions.

How to ask (worker has a shell):
```
hc send <ORCH> "T-xxx Q3 (~2 left): <question> | Options: A) ... B) ... C) something else"
```
Then **end your turn and wait** – the answer arrives as your next input
(`A3: ...`). Do not continue on assumptions while waiting.

**Step 4 – Brief summary for confirmation.** Write `.team/briefs/T-xxx.md`
(based on the user's description in `T-xxx-input.md` plus the answers):
goal, what the user decided (bullets, with the user's own wording where it matters),
explicit non-goals, open points you will mark as assumptions. Then:
```
hc send <ORCH> "T-xxx BRIEF READY - .team/briefs/T-xxx.md - please confirm"
```
Wait again.

**Step 5 – Create only after confirmation.** On `CONFIRMED` produce the
deliverable strictly from the brief. On changes, update the brief and ask for
confirmation again. Anything you had to assume is listed under *Assumptions* in your
result file.

**During creation:** if you hit a decision the brief does not cover and that the
user would care about, ask (same `hc send` format) instead of guessing.

## Orchestrator procedure
1. In the task file of a briefing role write `Briefing: required` and put **only what
   the user actually said** into Goal/Inputs. Do not invent screens, flows, features
   or structure on the user's behalf.
2. **The user's own description is passed on in full, never summarised.** When the
   user describes the assignment, save it to `.team/briefs/T-xxx-input.md` – the
   original text first, then a faithful English translation below it – and tell the
   worker: `hc send <t> "Description saved: .team/briefs/T-xxx-input.md"`.
   Use the same file (append, with a timestamp) for any later additions.
3. When a question arrives (`<hc from=...>T-xxx Q...`), ask the user:
   > **<Role> se ptá (Q3, zbývají ~2):** <question translated to the user's language>
   > (options as choices, if the worker gave them)
   Use your question tool if you have one. Do not answer for the user, and do not
   bundle questions from different workers into one message.
4. Send the answer back verbatim in meaning, translated to English:
   `hc send <t> "A3: <answer>"`. Long answers go into the input file as in point 2.
5. On `BRIEF READY`: show the user a short summary of `.team/briefs/T-xxx.md` in
   their language and ask **"Potvrzuješ zadání?"** Relay `CONFIRMED` or the changes.
6. Record in `state.md`: task status `briefing` → `running` after confirmation.
7. In mentor mode, the briefing is part of the phase – no extra explanation stop
   between questions.

## Fix rounds
A fix round after review does not need a new briefing unless the review found that
the brief itself was wrong or incomplete.
