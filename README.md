# ai-global-skills – tým AI agentů

Společná knihovna definic „týmu agentů“, kterou používám ve všech projektech.
Jeden **orchestrátor** řídí v **Herdru** specializované agenty, zadává jim práci
a hlídá předávání výsledků. Komunikace mezi agenty jde vždy přes orchestrátora
a přes soubory v projektu (`.team/`).

## Co je v knihovně

| Složka | Obsah | Platí pro |
|---|---|---|
| `team/` | Pravidla týmu (`TEAM.md`) a průběh práce (`workflow.md`) | všechny projekty |
| `roles/` | Společné role: orchestrátor, analytik požadavků, reviewer požadavků (+ později základ code review, security, UX) | všechny projekty |
| `protocols/` | Jak se pracuje s Herdrem (`herdr.md`) a jak se předává práce (`handoff.md`) | všechny projekty |
| `templates/` | Šablony: `team.yaml`, zadání úkolu, výsledek, user story | kopíruje se do projektu |
| `stacks/` | Role podle technologie (architekt, vývojář, tester, nasazení, checklisty) | podle `team.yaml` projektu |
| `runtimes/` | Jak role spouštět v Claude Code a v Pi (lokální llama.cpp) | podle `team.yaml` projektu |

> Stav (verze 1.0): hotová je společná část, runtimes a stacky
> **.NET MAUI**, **React**, **Python (FastAPI + PydanticAI + Celery)** a databáze
> **PostgreSQL / SQLite** (+ volitelná role `db-engineer`).

## Přidání nové technologie

1. Vytvoř `stacks/<nazev>/` se soubory `architect.md`, `developer.md`, `tester.md`,
   `deployer.md`, `review-checklist.md`, `security-checklist.md`
   (a `ux-mobile.md` nebo `ux-web.md`, pokud má technologie UI).
2. Každý soubor má hlavičku `stack:` / `extends:` a sekci `Sources`.
3. V projektu přidej stack do `team.yaml → stacks`.

## Jak to použít v novém projektu

1. Nastav proměnnou prostředí `AI_TEAM_LIB` na cestu ke knihovně
   (Windows: `C:\Projects\ai-global-skills`, Mac: cesta ke klonu repa).
2. Zkopíruj `templates/team.yaml` do kořene projektu a vyplň ho
   (stacky, modely pro role, schvalovací brány, mentor režim).
3. Nainstaluj oficiální Herdr skill (jednou na každém stroji):
   `npx skills add ogulcancelik/herdr --skill herdr -g`
4. Spusť `herdr`, v projektu otevři panel a v něm Claude Code.
   Napiš: *„Jsi orchestrátor. Načti `$AI_TEAM_LIB/roles/orchestrator.md` a `team.yaml`.“*
5. Orchestrátor si založí složku `.team/` a začne fází požadavků.

## Jazyk

- Definice rolí (prompty) jsou **anglicky** – modely, hlavně lokální, se jimi řídí spolehlivěji.
- Tento README a komunikace orchestrátora se mnou jsou **česky** (`team.yaml → user_language: cs`).

## Zdroje best practice

Každý soubor role má na konci sekci `Sources`, odkud pravidla pochází
(Anthropic – orchestrator-workers, Herdr docs, ISO/IEC/IEEE 29148, INVEST,
Google eng-practices, OWASP ASVS/MASVS/LLM Top 10 a dokumentace jednotlivých technologií).
