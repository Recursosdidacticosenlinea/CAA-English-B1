# CAA English B1 — notes for Claude Code

Static website (no build step) of 50 self-access English units for level B1, CAA Virtual (BUAP self-access center).
Units are grouped in 10 modules of 5, built on the CEFR B1 descriptors. Sibling sites: CAA English A1 and A2 (same engine). B2 and C1–C2 are planned.
Same engine as CAA English Practice (`~/Documents/CAA VIRTUAL REP/caa-english-48-unidades`).
The owner is Angelica, an English teacher. Talk to her in Spanish; all student-facing content is in English.

## Structure
- `index.html` — home page. `UNITS` lists every unit (`n`, `mod`, title, focus, url); `MODULES` has each module's name and CEFR can-do.
- `assets/unit.js` + `assets/unit.css` — shared engine. Each unit folder has an identical `index.html` that loads
  `../assets/config.js`, its own `data.js` (`window.UNIT = {...}`), then `../assets/unit.js`.
- `assets/config.js` — `writingEndpoint` (Google Apps Script web app URL), `speakingPlatformName/Url`, `homeUrl`, `grammarCheck`.
- `_template/` — copy to start a new unit. `tools/writing-collector.gs` — Apps Script that stores writing submissions.
- Each `data.js` has `number` (1–50), shown in the unit header as "Unit N · B1".
- Grammar progression: A1–A2 grammar is assumed; B1 structures (past perfect, present perfect continuous, 2nd/3rd conditionals, wish, reported speech, passive tenses, modals of deduction, relative clauses) each have their own unit. Writing tasks are 100–200 words; speaking tasks 2–3 minutes.

## Conventions (keep them)
- Five steps per unit, IDs `mainsec-0` … `mainsec-4`; skill tabs `actsec-list`, `actsec-read`, `actsec-writ`, `actsec-spea`.
  Never use generic IDs like `id="presentation"`.
- Vary activity types; avoid repetitive multiple choice. Types: match (right-hand answers must be unique), sort, gap (`[[answer|alt]]`),
  tiles, rewrite, tf, write, speak, repeat.
- Speaking activity 1 in every unit is `repeat` (6 short sentences from the unit, `items: [...]`): TTS plays each sentence and the
  browser's SpeechRecognition scores it (`scoreSpeech` in unit.js: normalizes contractions, numbers and homophones, then matches words
  in order; 70% passes). Browsers without SpeechRecognition (Firefox) get listen + record + "I practiced" instead.
  Speaking activity 2 is a `speak` solo recording (the evidence). Keep repeat sentences short (3–10 words) and avoid proper names.
- Every unit: 4 objectives, 6 can-do statements rated 1–5, each with a `review` hint.
- Each `slug` in `data.js` must equal its folder name (saved progress: `localStorage["b1:" + slug]`).
- Speaker voices: give every speaker a gender in `speakers: { "Name": "f" | "m" }` in data.js.
- Colors are CSS tokens with light and dark themes; keep the home page and units on the same palette.

## Answer checking (unit.js, "answer checking" block)
- gap, tiles and rewrite compare with `same()`: case, punctuation, curly quotes and contractions are ignored
  (can't = cannot, he's = he is/has, I'd = I would/had). rewrite also accepts a noun phrase swapped for a pronoun
  ("Juan is drinking" = "He is drinking", up to two swaps). Set `strictPronouns: true` on a rewrite activity whose
  point is the pronoun itself (units 4 and 41). gap answers: list alternatives with `|`.
- `spoken()` cleans text before TTS: dashes, arrows, `=`, `/`, `…`, brackets and emojis become pauses; sb/sth → someone/something.
- tiles without a `prompt` get a default instruction (`DEFAULT_PROMPT`).

## Auto-graded writing
- The `write` activity shows steps, a phrase bank, "Check my writing" and a score out of 10, saved in `state.wscore` and sent with the text.
- Score = task checklist × 7 + grammar accuracy (0–5, LanguageTool errors per 100 words) × 3. If LanguageTool fails or
  `grammarCheck` is false, the checklist alone gives the score.
- Generic checks: length (2 pts, partial below `minWords`), capitals and final punctuation (1), at least 2 bank phrases (1).
- Unit checks in `rubric: [...]` (one line in each data.js, after `minWords/maxWords`). Each item has `label`, `pts`, `tip`, and
  a type: default `has` (`re`, `min`, optional `distinct`), `few` (`re`, `max`), `paras` (`min`), `title`, `multi` (`res`, `min`).
  Regexes run on the lowercased text. After editing, the `model` text must score 10 (replace `<br>` with new lines when testing).

## Deploying
Angelica uploads through the GitHub website, which accepts at most 100 files per upload, so the site is shipped in two zips:
part 1 = everything except units 26–50; part 2 = units 26–50 (by number in index.html). With `gh`: `git init && git add -A && git commit -m "CAA English B1"`,
`gh repo create caa-english-b1 --public --source=. --push` (ask for the repo name first), then enable Pages on `main` / root.
`.nojekyll` is present so `_template/` is served as is.

## Checking changes
- After changing assets or data.js, raise `?v=N` on the four script/link tags in every unit `index.html` and `_template` (now `?v=2`),
  so students' browsers load the new files.
- No Node on Angelica's Mac: check a data.js with `osascript -l JavaScript` (evaluate it with `new Function("window", src)`).
- Open a unit with a local server (`python3 -m http.server`) and click through all five steps and four skills.
