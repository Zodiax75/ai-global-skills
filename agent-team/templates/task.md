# T-xxx: <short title>

- **Role:** <role>
- **Runtime:** claude-opus | claude-sonnet | pi-local  (reviews and security tasks always claude-opus; otherwise chosen by the user)
- **Overlays:** <stack files, e.g. stacks/dotnet-maui/developer.md>
- **Briefing:** required | skipped by user | not needed
- **Mentor:** on | off  (from team.yaml → mentor_mode)
- **Supersedes:** <T-yyy or –>
- **Findings to address:** <IDs from review reports or –>

## Goal
<One or two sentences: the outcome, not the steps. Only what the user actually said – for briefing roles leave design decisions open.>

## Inputs
- `.team/requirements/requirements.md` – US-001, US-002
- `.team/architecture.md`
- <other paths>

## Acceptance criteria
- [ ] <verifiable criterion, ideally linked to AC-xxx>
- [ ] <build / tests / lint pass>

## Constraints
- <e.g. do not change public API; requires macOS; max 1 new dependency>

## Out of scope
- <what not to touch>

## Output
- Files: <expected files or folders>
- Result: `.team/results/T-xxx.md`
- Report: `hc send <ORCH> "T-xxx <done|blocked|failed> - .team/results/T-xxx.md"`
