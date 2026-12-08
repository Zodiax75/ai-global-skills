# agent-team – tým AI agentů

Umístění: `ai-global-skills/agent-team/` (= `~/.claude/skills/agent-team`).
Složka je zároveň **Claude Code skill** (`SKILL.md`) – vstupní bod pro orchestrátora.

Společná knihovna definic „týmu agentů“, kterou používám ve všech projektech.
Jeden **orchestrátor** řídí v **Herdru** specializované agenty, zadává jim práci
a hlídá předávání výsledků. Komunikace mezi agenty jde vždy přes orchestrátora
a přes soubory v projektu (`.team/`).

## Co je v knihovně

| Složka | Obsah | Platí pro |
|---|---|---|
| `team/` | Pravidla týmu (`TEAM.md`) a průběh práce (`workflow.md`) | všechny projekty |
| `SKILL.md` | Vstupní bod skillu – co má orchestrátor načíst a jak začít | orchestrátor |
| `roles/` | Společné role: orchestrátor, analytik a reviewer požadavků, základy code review, security a UX | všechny projekty |
| `protocols/` | Jak se spouští agenti přes herdr-core `hc` (`herdr.md`), jak se předává práce (`handoff.md`) jak se agent doptává před tvorbou (`briefing.md`) a jak vysvětluje v mentor režimu (`mentor.md`) | všechny projekty |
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

### Jednorázově na každém stroji
1. Proměnná prostředí `AI_TEAM_LIB` = cesta k této složce:
   - Windows: `setx AI_TEAM_LIB "%USERPROFILE%\.claude\skills\agent-team"`
   - Mac (`~/.zshrc`): `export AI_TEAM_LIB="$HOME/.claude/skills/agent-team"`
   - Pak restartuj Herdr, aby proměnnou převzaly nové terminály.
2. Skill `herdr-core` (manuál k `hc`) leží vedle v `ai-global-skills/herdr-core/` a sdílí
   se přes git. Po aktualizaci Herdru ho nech přegenerovat (výstup `hc --skill`,
   uložený v **UTF-8** a s hlavičkou `name`/`description`).

### V projektu
3. V aplikaci Herdr otevři terminál v kořeni projektu a v něm spusť `claude`.
4. Napiš: *„Spusť tým agentů.“* – načte se skill `agent-team` a Claude se stane orchestrátorem.
5. Když v projektu chybí `team.yaml`, orchestrátor ho zkopíruje ze `templates/`
   a provede tě vyplněním. Pak založí `.team/` a začne fází požadavků.
6. **Briefing:** analytik, UX designér, architekt (a db-engineer) tě před tvorbou nejdřív
   vyzvou, abys celé zadání popsal vlastními slovy, a pak se postupně doptají na to, co chybí – přes orchestrátora, po jedné otázce – a začnou tvořit až po
   tvém potvrzení shrnutého zadání. Briefing jde u jednoho úkolu přeskočit („bez briefingu“).
7. **Mentor režim** (`mentor_mode: true`): **každý** agent – i vývojář, tester, reviewer –
   ti nejdřív přes orchestrátora vysvětlí plán (co, proč, v jakých krocích, nové pojmy),
   ověří, že rozumíš, a pak pracuje po malých krocích (max. 3 soubory) s vysvětlením
   po každém kroku. „Pokračuj bez zastavování“ zbytek dokončí bez pauz.
8. **Volba modelu:** reviewery a bezpečnostní úkoly běží **vždy na Claude Opus**. U ostatních
   se tě orchestrátor před spuštěním agenta zeptá: **Opus / Sonnet / Lokálně**
   (Pi + Inkling). Nic se nenastavuje předem; „do konce fáze Sonnet“ platí jen pro
   aktuální fázi. Neprojde-li lokální výsledek kontrolou, dostane lokální model jeden
   opravný pokus; při druhém neúspěchu se orchestrátor zeptá na přepnutí na Opus/Sonnet.

## Jazyk

- Definice rolí (prompty) jsou **anglicky** – modely, hlavně lokální, se jimi řídí spolehlivěji.
- Tento README je česky. Orchestrátor mi odpovídá **jazykem, kterým mu zrovna píšu** – česky i anglicky
  (`team.yaml → user_language: auto`; pevně lze nastavit `cs` nebo `en`).

## Zdroje best practice

Každý soubor role má na konci sekci `Sources`, odkud pravidla pochází
(Anthropic – orchestrator-workers, herdr-core `hc --skill`, ISO/IEC/IEEE 29148, INVEST,
Google eng-practices, OWASP ASVS/MASVS/LLM Top 10 a dokumentace jednotlivých technologií).
