---
name: "prepis-treninku-z-google-sheets-do-trainingpeaks"
description: "Přenese trénink na daný den (výchozí dnes) z Google tabulky „Martin“ (list 2026) do TrainingPeaks pro Garmin, uloží týdenní tréninkové shrnutí do Markdown souboru na disku a schová řádky starých týdnů. Použij při žádosti o zadání tréninku do TP / Garminu."
---

# Trénink z tabulky do TrainingPeaks

Cíl: najít v tabulce trénink na cílový den (výchozí = dnes, časové pásmo Europe/Prague), a pokud je strukturovaný, vytvořit ho v TrainingPeaks jako strukturovaný trénink (Workout Builder), aby se sám poslal do Garmin Connect / hodinek. Poté vytvořit nebo aktualizovat shrnutí celého tréninkového týdne v Markdown souboru na disku a nakonec schovat řádky neaktuálních (minulých) týdnů.

## Zdroj

- Google tabulka „Martin“, ID `1wtU7RfvqeeksrpPo7NcrHmNV84aFNVpf6lg4644V1dQ`
- Pracuj **pouze s listem `2026`** (sheetId `2092011979`). Ostatní listy nečti ani neměň.
- Čti přes Google Sheets konektor (`get_values`, rozsah např. `2026!A1:D1300`).

## 1. Najdi správný týden – vždy podle data v hlavičce

List obsahuje za sebou bloky týdnů. Každý blok vypadá takto (sloupec B a dál):

```
Týden 9. - 15. listopadu            ← hlavička s datem
Den | Popis tréninku | Poznámka svěřence k tréninku
Pondělí | ...
... (dny, pořadí se může lišit – někdy začíná úterkem a končí pondělím)
Zaměření týdne | ...
Zhodnocení týdne (...) | ...
Specifika pro příští týden (...) | ...
```

Pravidla:
- **Nikdy nespoléhej na pořadí bloků ani na to, který je poslední.** Vždy parsuj datum z hlavičky „Týden D. - D. měsíce“ nebo „Týden D. měsíce - D. měsíce“.
- Měsíce v 2. pádě: ledna, února, března, dubna, května, června, července, srpna, září, října, listopadu, prosince. Pokud chybí měsíc u prvního data, platí měsíc druhého data.
- Rok = 2026 (název listu). Přechod roku: pokud je počáteční měsíc prosinec a koncový leden, začátek patří do předchozího roku.
- Vyber blok, jehož rozsah [začátek, konec] obsahuje cílový den. Pokud jich je víc, vezmi ten s nejkratším rozsahem; pokud žádný, oznam to a skonči.
- Názvy dnů mohou mít mezery na konci („Pondělí “) – ořízni je. Den v bloku přiřaď k datu v rozsahu hlavičky, které má stejný den v týdnu. Pokud se stejný den v bloku vyskytne dvakrát (např. Pondělí na začátku i na konci), první výskyt = dřívější datum, druhý = pozdější.
- Řádky „Zaměření týdne“, „Zhodnocení…“, „Specifika…“ nejsou tréninky.

## 2. Je trénink strukturovaný?

Vytvářej **jen strukturované tréninky**: běh nebo kolo/trenažér s jasně danými úseky (délka/počet opakování) a cíli (tempo min/km, watty, případně % / zóny). Příklady, které ANO:
- „rozklus 10min / fartlek 50min (4min 5:15/km + 2min 4:45/km + 4min klus, 5x) / výklus 10min“
- „trenažér = rozjetí 10min / 4-10-10-4min, mezijízda 3min (225-195-200-230W) / vyjetí 10min“

**Přeskoč** (nic nevytvářej, jen uveď v souhrnu): volno, off-season, závod, plavání, posilovna, lezecká stěna, taneční, skialpy/běžky/hory, MTB social ride, „OV bez bližší specifikace“, long-run „bez ohledu na tempo“, volný klus jen s délkou bez úseků, a cokoli nejasného.

Vícefázové dny („1) plavání // 2) trenažér = …“): vytvoř jen tu strukturovanou fázi.

## 3. Vytvoření v TrainingPeaks (vestavěný prohlížeč)

1. Načti skill `built-in-browser`. Otevři `https://app.trainingpeaks.com/#calendar` (`preview_start`). Pokud je potřeba povolení webu, použij `request_access` se scope `site`.
2. **Přihlášení:** pokud se zobrazí přihlašovací stránka, **nikdy nezadávej jméno ani heslo**. Skonči a napiš uživateli, ať se ve vestavěném prohlížeči přihlásí (Cmd/Ctrl+Shift+B) a zaškrtne „Remember me“.
3. Nastav viewport `resize_window` 1400×900, ať je vidět celý týden (na konci vrať `preset: desktop`).
4. **Kontrola duplicit:** pokud v buňce cílového dne už existuje trénink se stejným názvem, nic nevytvářej.
5. Najeď myší (hover) na buňku cílového dne → klikni na „+“ → zvol **Run** (běh) nebo **Bike** (kolo/trenažér).
6. **Název:** krátký a popisný, např. `Fartlek 5x (4' 5:15 + 2' 4:45 + 4' klus)`, `Trenažér 4-10-10-4 min`.
7. **Popis:** text trenéra z tabulky beze změny. Pole je contenteditable `#descriptionInput` – vyber to **viditelné** (nenulový rozměr), klikni do něj a ověř `document.activeElement.id === 'descriptionInput'` **před** psaním. (Známá past: psaní se jinak připojí k názvu.) Po psaní ověř `innerText`.
8. Klikni na **Build Workout**. V dialogu nastav (přes `find` + `form_input`): `Duration`; jednotka intenzity běh = `percentOfThresholdPace`, kolo = `percentOfFtp`; `range` → **Continue**.
9. Přidej bloky kliknutím na `div.block` podle `title`: `Warm up`, `Active`, `Recovery`, `Cool down`, `Two Step Repeats`, `Three Step Repeats` (klik přes JS `element.click()` funguje). Poskládej strukturu: rozcvičení → opakování → vyklusání/vyjetí.
10. **Hodnoty kroků** nastav v sekci „Workout Details Editor“: vezmi `input,select` uvnitř rodiče nadpisu, pro každý nastav hodnotu přes nativní setter `HTMLInputElement.prototype.value` a vyvolej `input`, `change`, `keyup`, `blur`/`focusout` (s pauzou ~300 ms). Pole kroku: `workoutStepName`, `intensityClass` (warmUp/active/rest/coolDown), `stepLengthValueInput` (h:mm:ss), dvě `targetValueInput` (min a max %), opakování `repetitionNumberInput`.
11. **Přepočet na %:**
    - Běh: TP počítá % prahového tempa přes rychlost: `% = práh_tempo_s / cílové_tempo_s × 100`. Práh zjisti z převodu, který TP ukáže u kroku (např. 70–80 % = 05:46–05:02 min/km → práh ≈ 4:02 /km). Cílové tempo z tabulky převeď na rozsah ±~5 s/km (např. 5:15 → 76–78 %, 4:45 → 83–86 %). Klus/rozklus/výklus bez tempa: 65–75 %.
    - Kolo: `% = watty / FTP × 100`; FTP zjisti stejně z převodu zobrazeného u kroku. Jedno číslo ve W → rozsah ±5 W; rozsah ve W → přímo převeď. Rozjetí/vyjetí/mezijízda bez wattů: 55–65 %.
12. **Ověř:** celkový čas v hlavičce odpovídá tabulce a text „Workout Details“ ukazuje správná tempa/watty pro každý krok. Ověř i hodnotu `input.workoutTitle` (oprav, pokud do něj něco přibylo).
13. **Save & Close**, screenshot kalendáře pro kontrolu, vrať viewport `preset: desktop`.

Odeslání do Garminu provádí TrainingPeaks sám, pokud je v Apps & Devices propojen Garmin Connect.

## 4. Shrnutí tréninkového týdne (soubor na disku)

Proveď při každém běhu, kdy byl nalezen týden – i když byl den přeskočen (volno nebo nestrukturovaný trénink do týdne také zapadá a má smysl ho zaznamenat). Účel: dlouhodobý deník, ze kterého půjde zpětně pochopit, co se v daném týdnu trénovalo a proč, a porovnávat týdny mezi sebou i v rámci celého roku. Piš proto konkrétně (délky, tempa, watty, počty opakování), ne obecně – budoucí čtenář nebude mít tabulku po ruce.

### Umístění a název

- Složka: `/Users/zodiax/Library/CloudStorage/OneDrive-Personal/Dokumenty/Projects/Claude/TreninkovyAsistent/Data` (na počítači uživatele, přes nástroje `mcp__remote-devices__…`).
- Jeden soubor na týden, název podle rozsahu z hlavičky ve tvaru `RRRR-MM-DD_RRRR-MM-DD.md` (začátek_konec), např. `2026-11-09_2026-11-15.md`. ISO datum zajistí správné řazení podle času i u týdnů, které nezačínají pondělím.

### Přístup ke složce a zápis

1. Pokud složka (nebo nadřazená složka) není mezi připojenými složkami, požádej o ni jednou přes `device_request_folder_access` s krátkým důvodem. Pokud složka `Data` neexistuje, vytvoř ji.
2. Pokud soubor týdne už existuje, nejdřív si ho přečti – je to předchozí stav, se kterým budeš porovnávat (viz níže). Pokud existuje soubor předchozího týdne, přečti z něj „Smysl týdne“ pro kontext návaznosti.
3. Zapiš celý soubor znovu (přes `device_bash`, pokud je k dispozici; jinak připrav soubor v pracovním adresáři a nahraj ho přes `device_commit_files`). Do jiných souborů ve složce nezasahuj.
4. Pokud se k počítači nelze dostat (odmítnutý přístup, počítač offline, neobsluhovaný běh bez připojené složky), nic neobcházej: celé shrnutí dej do souhrnu pro uživatele a uveď, že se nepodařilo uložit.

### Jak odvodit smysl týdne a dne

Vycházej z celého bloku týdne: všechny dny, řádek „Zaměření týdne“ (pokud je vyplněn, je to hlavní zdroj pro smysl týdne), „Specifika pro příští týden“ z bloku předchozího týdne a poznámky svěřence. Posuď jako trenér vytrvalostních sportů: typ týdne (objemový, rozvojový/intenzitní, regenerační, ladění před závodem, závodní, přechodný), klíčové tréninky a jejich cíl (aerobní základ, práh, VO2max, tempová vytrvalost, síla, technika…), rozložení zátěže a intenzit a jak na sebe dny navazují (těžký den → lehký den apod.). Odlišuj, co trenér výslovně píše, od toho, co odvozuješ.

### Detekce změn plánu

Porovnej aktuální text všech dnů v tabulce se sekcí „Plán týdne“ v existujícím souboru. Pokud se některý den změnil (jiný trénink, přesun, zrušení, doplnění), zapiš to do „Historie změn“ s datem běhu a posuď, zda se tím změnil smysl týdne (např. vypuštěný klíčový intervalový trénink posouvá týden od rozvojového k udržovacímu). Pokud ano, aktualizuj „Smysl týdne“ a původní verzi ponech v historii. Pokud se nic nezměnilo, napiš to stručně do záznamu dne.

### Struktura souboru

```markdown
# Týden 9. – 15. listopadu 2026

- Rozsah: 2026-11-09 – 2026-11-15
- Poslední aktualizace: 2026-11-14 (zpracovaný den: sobota 14. 11.)

## Smysl týdne
Typ týdne, hlavní cíl a klíčové tréninky (2–5 vět). Zaměření týdne od trenéra, pokud je uvedeno. Návaznost na předchozí týden.

## Plán týdne
| Den | Datum | Trénink (text trenéra) | Typ / intenzita | Poznámka svěřence |
|---|---|---|---|---|
| … | … | … | … | … |

Celkový objem a rozložení intenzit (odhad: počet tréninků, hodiny, podíl lehké / střední / vysoké intenzity).

## Denní záznamy
### Sobota 14. 11.
- Trénink: text z tabulky
- Smysl tréninku: co rozvíjí a proč je zařazen právě tento den
- Zapadá do smyslu týdne: ano / částečně / ne + zdůvodnění
- Změny v plánu oproti minulému běhu: žádné / popis
- TrainingPeaks: vytvořeno (název, kroky s délkou a tempem/watty) / přeskočeno (důvod) / duplicita

## Historie změn
- 2026-11-12: středeční intervaly 6× 1 km přesunuty na čtvrtek; smysl týdne beze změny.
```

Denní záznamy přidávej chronologicky; když se stejný den zpracuje znovu, záznam přepiš, nepřidávej druhý. Ostatní sekce vždy aktualizuj podle aktuálního stavu tabulky.

## 5. Schování neaktuálních týdnů (Skrýt řádky)

Po vytvoření tréninku (nebo i když byl den přeskočen):
- Neaktuální týden = blok, jehož **koncové datum z hlavičky je dřív než cílový den**. Aktuální a budoucí týdny nikdy neschovávej.
- Rozsah bloku = od řádku hlavičky „Týden…“ po řádek těsně před další hlavičkou „Týden…“ (včetně prázdných oddělovacích řádků).
- Schovej přes Google Sheets konektor `update_spreadsheet` (batchUpdate) požadavkem `updateDimensionProperties`: `range {sheetId: 2092011979, dimension: "ROWS", startIndex, endIndex}` (0-based, endIndex exkluzivně), `properties {hiddenByUser: true}`, `fields: "hiddenByUser"`. Sousední bloky můžeš sloučit do jednoho rozsahu.
- Pokud jsou řádky už schované, nic neměň. **Nikdy nemaž řádky ani neměň hodnoty buněk.**

## 6. Souhrn pro uživatele (česky, stručně)

- Datum a týden (z hlavičky), co bylo v tabulce.
- Co jsem vytvořil (tabulka kroků: délka + tempo/watty) nebo proč jsem den přeskočil.
- Smysl týdne a smysl dnešního tréninku (1–2 věty), zda se smysl týdne změnil, a název uloženého souboru se shrnutím.
- Kolik řádků/týdnů jsem schoval.
- Případné problémy (odhlášení z TP, nenalezený týden, duplicita).

Při neobsluhovaném běhu (naplánovaná úloha) postupuj stejně; pokud chybí přihlášení k TP, nic nezkoušej obcházet a jen to oznam.