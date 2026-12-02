# Postup pro týdenní lekci (pro automatickou rutinu)

Každý čtvrtek ráno se vytvoří další lekce, ale jen pokud dnešek není dřív než next_generation_date v course/stav_kurzu.json (Karel může kurz posunout – 3. 12. 2026 se negenerovalo, L4 vzniká 10. 12. 2026). Datum lekce = den, kdy vzniká; od toho dne ji aplikace bere jako aktuální v opakování. Po vygenerování nastav next_generation_date na dnešek + 7 dní. Lekce 1 = 12. 11. 2026, lekce 2 = 19. 11., lekce 3 = 26. 11. 2026.

1. Přečti `course/sylabus.json` (plán) a `course/stav_kurzu.json` (co už proběhlo, `notes_for_next`).
   Další lekce = `next_week`. Typ týdne (`lesson` / `review` / `test`) určuje obsah.
2. Napiš `lessons-src/lesson_XX.json` ve stejném formátu jako `lesson_01.json`.
   **Úroveň (rozhodnutí Karla 13. 11. 2026):** opakovací část = B1, krátká; hlavní důraz na rozšiřování na úrovni B1+ až B2.
   Nesmí to být příliš jednoduché pro absolventa B1, ale ani kurz B2.
   - struktura podle dokumentu „Struktura lekce angličtiny“, cca 60 min, aspoň 4 cvičení ve dvojici (`"pair": true`):
     1) téma + slovní zásoba: základní ≈20 položek B1+/B2 (kolokace, frázová slovesa, ustálená spojení),
        rozšiřující ≈10 položek B2; **žádná běžná B1 slova jako „nová“** (typu shy, lazy, ticket);
     2) opakovací cvičení (≈12 min, úroveň B1): krátký přehled `review_b1` ze sylabu + 2–3 rychlá cvičení
        (gramatika, slovní zásoba minulých lekcí);
     3) rozšíření a rozvoj (≈35 min, B1+–B2): nová gramatika `grammar` se stručným přehledem, delší text
        ke čtení (≈350–450 slov) a poslech (≈2–3 min, přirozené tempo), cvičení na novou gramatiku a slovní zásobu,
        konverzace / diskuse ve dvojici;
     4) slovíčka k zapamatování (výběr ≈20 nejdůležitějších B1+/B2 položek).
   - Slovíčka se nesmí opakovat s dřívějšími lekcemi (seznam ve `stav_kurzu.json`).
   - `extra_practice`: aspoň 20 dalších položek (choose / gap / order) pro aplikaci; asi 1/4 opakování B1, zbytek B1+–B2.
   - Opakovací týden: bez nové gramatiky, krátké B1 opakování + upevnění rozšiřujících struktur bloku.
   - Testový týden: test (B1 základ krátce, hlavně rozšiřující struktury a slovní zásoba, čtení, poslech, psaní)
     + projekt ve dvojici; klíč s bodováním.
3. `python3 tools/build_lesson.py lessons-src/lesson_XX.json out/LXX --voices <dir s hlasy piper>`
   (hlasy: github.com/rhasspy/piper/releases/download/v0.0.2/voice-en-us-ryan-medium.tar.gz a voice-en-us-amy-low.tar.gz)
4. Zkopíruj `Lekce_XX_*.pdf` → `data/lessons/LXX.pdf`, `Lekce_XX_poslech.mp3` → `data/lessons/LXX.mp3`.
5. Přidej nové téma do zásoby slov: `tools/bank-src/NN_tema.txt` (50 položek, `en|cz|příklad|úroveň`; úroveň B1+ / B2 / C1,
   přibližně 20 % B1+, 50 % B2, 30 % C1; žádná základní B1 slova), bez duplicit s existujícími balíčky; pak `python3 tools/build_bank.py`.
5b. Procvičování lekce v aplikaci (rozhodnutí Karla 16. 11. 2026): opakování obsahuje JEN látku této lekce
   (její gramatické jevy a slovíčka), nic z celé B1 navíc, ale v mnoha různých podobách – při cca 20 min denně
   se během týdne nesmí opakovat tytéž věty. Soubory `tools/practice-src/LXX_*.txt` (formát viz `tools/build_practice.py`),
   celkem aspoň 450 položek, každá věta jiná (žádné kopie z PDF ani mezi soubory):
   - `LXX_a_*.txt` hlavní gramatický jev lekce: ≥110 choose + ≥55 gap, různé situace, osoby, otázky i zápory;
   - `LXX_b_*.txt` související jevy lekce: ≥40 choose, 30 error (oprava chyby), 30 order (slovosled);
   - `LXX_c_vocab.txt` slovíčka lekce v kontextu: ≥70 choose (věta + 3 slova z lekce), ≥25 gap (tvoření slov, kolokace);
   - `LXX_d_translate.txt` ≥60 překladů z češtiny (gramatika + slovíčka lekce, více uznávaných variant „ | “);
   - `LXX_e_reading.txt` 6 článků k tématu lekce (250–400 slov, úroveň B1, nadpis + odstavce) a ke každému 5 otázek.
   - `LXX_f_listening.txt` 14 krátkých poslechů (3–5 vět, téma a gramatika lekce, různí mluvčí a situace),
     ke každému 2–3 otázky (blok `@listen … @q … @end`); aplikace text přečte a dovolí opakované přehrání.
   Pak `python3 tools/build_practice.py` (kontroluje formát a duplicity).
6. `python3 tools/export_app.py lessons-src/lesson_XX.json` (aktualizuje `data/index.json`).
7. Aktualizuj `course/stav_kurzu.json` (záznam lekce, `next_week`, `notes_for_next`).
8. Commit + push do `main`. Aplikace si nový obsah stáhne sama.
9. Nahraj PDF (lekce + klíč) a MP3 na Google Disk do složky Angličtina/Lekce (id 1W7BSnwSlH6eUexx1i1VhggBe4D1aKoQi).
10. Pokud vznikla nová verze aplikace (Release na GitHubu), pošli Haně e-mailem odkaz na APK (https://github.com/KarelZdrahal/anglictina/releases/latest/download/anglictina.apk) se stručným popisem změn – vždy, bez ptaní (Karel 20. 11. 2026). Adresa je v paměti projektu.
11. Kvalita úloh (Karel 24. 11. 2026): každá úloha musí dávat smysl sama o sobě, mít jednu mezeru a jednoznačně jednu správnou odpověď (distraktory jasně špatně). Alternativy odpovědí odděluj „ | “, nikdy lomítkem ani závorkou. Víc voleb v jedné větě export rozdělí na samostatné úlohy. DataConsistencyTest to hlídá.
