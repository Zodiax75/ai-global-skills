# RUNTIME: Pi + local llama.cpp model

How team roles run on Pi connected to the local llama.cpp server.
Use for small, well-specified tasks: boilerplate, simple tests, docs, narrow reviews.

## 1. Model configuration (per machine, NOT in this repo)
Pi reads custom OpenAI-compatible providers from `~/.pi/agent/models.json`.
Current setup (values without secrets):

| Field | Value |
|---|---|
| provider | `mac-llama` |
| baseUrl | `http://ZodiaxMac.local:8080` |
| api | `openai-completions` |
| model id | `inkling` (Inkling 2 Mini) |
| contextWindow | 32 768 tokens |
| maxTokens | 4 096 tokens |

Never commit `models.json` or its `apiKey` to git.

## 2. Commands (from `team.yaml → runtimes`)

| Runtime | `command` | Use for |
|---|---|---|
| `pi-local` | `pi --model mac-llama/inkling` | small dev/test/docs tasks |
| `pi-local-readonly` | `pi --model mac-llama/inkling --tools read,grep,find,ls` | narrow reviews; prints report to its terminal (see `protocols/handoff.md`) |

The orchestrator launches it as an hc child, with the task in the same command:
```
hc run --bg --name reviewer-T-002 --cwd <project> pi --model mac-llama/inkling --tools read,grep,find,ls "<bootstrap>"
```
Always interactive – never `pi -p` (one-shot print mode is not watchable or
steerable). Always the full `provider/id` model form.

Read-only note: `--tools read,grep,find,ls` leaves Pi without a shell tool, so it
**cannot run `hc send`** to report. The orchestrator therefore waits for it with
`hc wait <t>` (it stops working) instead of waiting for a report, then reads the
markers with `hc read`.

## 3. Rules for the orchestrator when using this runtime
- **Small context (32k):** keep task files short; list only strictly necessary
  inputs; point to specific sections of overlays, not whole folders.
- **Short output (4k):** one file or one function per task; no large reports.
- **Verify harder:** always run build/tests yourself after a local-model task.
- **Fallback:** if a task fails verification twice, re-run it on `claude` and note
  it in `state.md`.
- **No security-critical work:** do not assign security review, auth, crypto or
  data-migration tasks to the local model.

## 4. Optional: system prompt files
Pi can append to its default system prompt via `.pi/APPEND_SYSTEM.md` (project)
or `~/.pi/agent/APPEND_SYSTEM.md` (global). The team does **not** rely on this –
the bootstrap prompt already points to the library – but a project may put a short
reminder there (e.g. "Follow .team/ protocol, write results to .team/results/").

## Sources
- Pi docs: CLI (initial prompt argument, `--model provider/id`, `--tools`),
  *Choose a Model* (`models.json` for OpenAI-compatible endpoints),
  *Using Pi* (SYSTEM.md / APPEND_SYSTEM.md).
