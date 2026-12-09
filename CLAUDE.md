# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Antworte immer auf Deutsch, in einfachen Worten ohne Fachjargon.

## Overview

"MathTrainer", an exercise platform for grades 7–9 (Swiss Lehrplan 21, aligned to the *Mathbuch* textbook). GitHub: `Purpegurk/mathe-lernplattform`. Everything is in a single `index.html` of about 5,700 lines (all HTML, CSS and JS inline, no build step, no package manager, no tests, no linter).

Run it by opening `index.html` in a browser or serving the folder statically, for example `python -m http.server`. It loads Google Fonts and Firebase from a CDN, so it needs internet to work properly.

All UI text, comments and identifiers are German (Swiss German spelling: `ss` instead of `ß`, «Guillemets»). Keep it that way.

Changes are published with GitHub Desktop (commit and push to `main`), which deploys to GitHub Pages. Older commits named "Add files via upload" / "Delete index.html" come from the earlier web upload. Don't commit or push unless asked.

## Kontext

- **Nutzer:innen:** SuS der 7. bis 9. Klasse, auf eigenen Geräten und auf Schul-Laptops. Die Bedienung muss auch auf Tablet und Handy einfach sein (grosse Tippflächen, kurze Texte, keine Hover-Funktionen, die man zwingend braucht).
- **Einbindung:** Die App läuft über GitHub Pages (`https://purpegurk.github.io/mathe-lernplattform/`) und ist in LearningView verlinkt. URL und Pfad nicht ändern, sonst brechen die Links.
- **Datenschutz:** Keine neuen Personendaten von SuS speichern (auch nicht im `localStorage`), ohne vorher zu fragen. Nie Daten an andere Dienste schicken. Erlaubt sind nur die bestehende Firebase-Datenbank sowie Google Fonts und die Firebase-Skripte vom CDN.
- **Vor jeder Änderung:** Kurz in einfachen Worten erklären, was du vorhast.
- **Wenn `database.rules.json` geändert wird:** Am Schluss ausdrücklich daran erinnern, die Regeln von Hand in die Firebase-Konsole zu kopieren (Realtime Database → Regeln → Veröffentlichen). Dazu sagen, ob zuerst der Code oder zuerst die Regeln live gehen müssen und warum.

## Lehrmittel-Kontext

- Planung und Lehrmittel-Kontext liegen im Obsidian-Ordner der Lehrperson. Er ist als zusätzlicher Ordner eingebunden (Pfad nur in `.claude/settings.local.json`, nie ins Repo schreiben).
  - Übersicht und Regeln zum Fach: Notizen unter `Faecher/Mathematik` im Obsidian-Vault (Einstieg «Mathematik Uebersicht», Stand pro Klasse «Mathematik 7 Stand» / «Mathematik 8 Stand», Plattform «Mathematik Lernplattform», Niveaus und Bloom unter `Allgemein`).
  - Material pro Lernumgebung: Ordner `Mathematik/<Klasse>/LU <Buchstabe> <Titel>` mit Mathplan, Theorieblatt, Arbeitsblättern, Kurztest und Prüfung (Word) sowie Markdown-Notizen (`Quellen_Pruefung_…`, `Aenderungen_…`).
- Vor jeder neuen Aufgabenart die Notizen und den Mathplan der betroffenen Lernumgebung lesen.
- Notizen und Dateien in Obsidian nur lesen, nie verändern, ausser die Lehrperson sagt es ausdrücklich.
- Nie Texte, Aufgaben oder Bilder aus dem Mathbuch wörtlich in `index.html` übernehmen. Eigene Aufgaben zu den gleichen Lernzielen erfinden.

## Structure

The comment at the top of the file is the map: search for these markers with Ctrl+F.

- `KONFIGURATION (hier anpassen)`: block and test sizes, `CLASS_OPTIONS`, `FIREBASE_CONFIG`.
- `LEHRPLAN: MATHBUCH-LERNUMGEBUNGEN`: `CURRICULUM[7|8]` (one entry per Lernumgebung `A`–`R`, with learning goals `lz` per level) and `BASIS` (Basistraining topics). These build `TOPICS` with ids `lu7A`…`lu8R` and `basis_<id>`.
- `function g_…`: the exercise generators, one per exercise type.
- `:root`: design variables (colors, including the level colors `--G/--E/--F`).

There are two `<script>` blocks. The first is the generator and content library: utilities, generators, `EXPLAIN` ("So geht's"), `THEORY`, the curriculum. The second is the app: Firebase, storage, session, pages, the exercise engine, the teacher dashboard.

Navigation is `show(pageId)`, which toggles `.page` elements.

## How exercises are generated

- Levels are `G` (Grundansprüche), `E` (erweitert), `F` (hoch). Generators read the global `currentLevel` (and `ctxGrade`, `currentMode`) and choose number ranges with `lv(gVal, eVal, fVal)` or `isLv('E')`.
- A generator takes no arguments and returns a question object with at least `html` (plus `prompt`, `type`, and the answer data). Returning a falsy value or no `html` makes the caller retry, up to 10–12 attempts.
- Curriculum exercise rows are `[id, name, generatorName, desc, { calc, bloom }]`. `bloom` comes from the mini-DSL `bl('G: gen@G#1 gen2#2 | E: … | F: …')`, where each token is `[wrap:]generator[@Level]#BloomStage`. Wrappers are `fehler:` (find the error), `urteil:` (judge) and `tf3:` (from `WRAP`). If a level is missing from the `bloom` spec, the exercise is hidden at that level (`exAvail`).
- `generateFor(topicId, exId)` resolves either the Bloom formats of the current level (`runSpec`) or the plain generator, which it looks up by name on `window`/`globalThis`. A generator therefore has to be a top-level `function`, and renaming one means updating every string reference to it in `CURRICULUM`/`BASIS`.
- Topics with three or more exercises automatically get a `mix` ("Gemischtes Training") entry.
- Answer checking and typical-error diagnosis live in the exercise engine (`AUFGABEN-ENGINE`, `Fehlerdiagnose`).

## Data

The storage layer (`DATENSPEICHER`) wraps every read and write. It uses the Firebase Realtime Database. Only when `FIREBASE_CONFIG.apiKey` is the placeholder `DEINE_API_KEY` (`LOCAL_ONLY`, test mode) does it use `localStorage` keys prefixed `mt_`. With a real config but no connection, calls throw instead of silently saving locally. Add new persisted data through this layer so both backends keep working.

Access model (rules in `database.rules.json`, pasted by hand into the Firebase console):
- Each student has a personal 8-character code (`newCode()`, alphabet without 0/O/1/I/L). Students sign in anonymously and reach only `students/<code>` (name, class, xp, badges, streak, `theory_*`) and `results/<code>/<id>` (append-only). Results don't store the name; the dashboard joins it from `students`.
- The teacher signs in with a Firebase email/password account whose UID is set by hand at `admins/<uid>: true`. Only admins can list `students` and `results` or write `topicVisibility`/`testUnlocks`. In the app the teacher is `currentUser.class === 'admin'` and gets the dashboard page `pDash`.
- A rules change that a student-side write depends on must ship together with the matching code.
