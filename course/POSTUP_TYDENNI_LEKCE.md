# Postup pro týdenní lekci (pro automatickou rutinu)

Každý čtvrtek ráno se vytvoří další lekce, ale jen pokud dnešek není dřív než next_generation_date v course/stav_kurzu.json (Karel může kurz posunout – 3. 12. 2026 se negenerovalo, L4 vzniká 10. 12. 2026). Datum lekce = den, kdy vzniká; od toho dne ji aplikace bere jako aktuální v opakování. Po vygenerování nastav next_generation_date na dnešek + 7 dní. Lekce 1 = 12. 11. 2026, lekce 2 = 19. 11., lekce 3 = 26. 11. 2026.

1. Přečti `course/sylabus.json` (plán) a `course/stav_kurzu.json` (co už proběhlo, `notes_for_next`).
   Další lekce = `next_week`. Typ týdne (`lesson` / `review` / `test`) určuje obsah.
2. Napiš `lessons-src/lesson_XX.json` ve stejném formátu jako `lesson_01.json`.
   **Úroveň (rozhodnutí Karla 13. 11. 2026):** opakovací část = B1; rozšiřování B1+ až B2, ne kurz B2.
   **STRUKTURA OD LEKCE 4 (Karel 11. 12. 2026, platí přednostně):** méně nového učiva, víc opakování a procvičování B1.
   Na lekci se NEZAČÍNÁ studiem slovíček. Nová slovní zásoba = nejvýš 10 položek a studuje se DOMA PŘEDEM:
   uvádí se na KONCI lekce jako `vocab_next` („Příprava na lekci N+1“, tabulka en/výslovnost/česky/příklad),
   aplikace je procvičuje už v týdnu před lekcí. `vocab_core` lekce N = slova z `vocab_next` lekce N−1 (doma připravená;
   v lekci jen krátké zopakování v úvodu a pak je používat ve cvičeních); `vocab_ext` prázdné. Lekce 4 má výjimku:
   její slovíčka (≤10) vyšla samostatně v pondělí 14. 12. 2026 (soubor `course/vocab_L04.json`) – použij je jako vocab_core. Jsou už i v aplikaci (vocab_next lekce 3). V lekci 4 nezapomeň na `vocab_next` pro lekci 5.
   - struktura podle dokumentu „Struktura lekce angličtiny“, cca 60 min, aspoň 4 cvičení ve dvojici (`"pair": true`):
     1) úvod (≈8 min): warm-up k tématu + krátká kontrola doma připravených slovíček (match / gap, ŽÁDNÁ velká tabulka);
     2) opakování a procvičování B1 (≈25 min, hlavní část): přehled `review_b1` ze sylabu, 4–5 cvičení (gramatika
        a slovní zásoba minulých lekcí, čtení nebo poslech na úrovni B1, mluvení ve dvojici);
     3) rozšíření (≈22 min, B1+): jen jeden menší nový gramatický jev ze sylabu se stručným přehledem a 2–3 cvičeními,
        kratší text (≈250–350 slov) a poslech (≈2 min), konverzace ve dvojici; nová slova jen ta připravená;
     4) shrnutí (≈5 min) a na konci „Příprava na lekci N+1“: `vocab_next` ≤10 položek B1+/B2 k tématu příští lekce
        (sylabus), žádná běžná B1 slova.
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
