# Handoff

**2026-12-25 (evening):** one Desktop shortcut, "Study Hubs", opens the front page with all hubs at http://localhost:8640 and Claude corrects exams in each of them (server: `../lensu-alex.github.io/local/`, shortcut: `sh ../lensu-alex.github.io/local/make-shortcut.sh`, once per laptop). `exams/start.sh` now opens that server; the per-hub shortcut and script are gone. This hub's `exams/server.py` still does its own grading logic. Every page links back to "All subjects".

**2026-12-25:** the public exam page is self-check only (model answers and rubrics, no mention of Claude). Claude grading works when the page is opened through the local server / Desktop shortcut.

**Last change (2026-12-05):** exams.html also works without the local server (GitHub Pages): it reads `exams/bank/index.json` + the papers, you take a paper and mark yourself against the model answer and rubric (scores in localStorage). Run `python3 exams/make-index.py` after adding or removing a paper in exams/bank/.

**State:** TTCS study hub, live on GitHub Pages (https://lensu-alex.github.io/ttcs-study-hub/). Lectures 1–11 covered.
New (2026-12-03): **practice exams** in `exams.html` + `exams/`.

**Last change (2026-12-03):** 15 practice papers (`exams/bank/exam01–15.json`, 70 pts / 80 min, Olaru style, English)
plus the 3 real past papers translated (`past-2025-01`, `past-2025-02` = first page only, `past-2026-01`). Each part
has a model answer, rubric and slide refs. `python3 exams/server.py --open` serves the hub on :8642; submitting an
exam saves the answers in `exams/results/<exam>/<attempt>.json` and a background queue grades them with headless
Claude Code (`claude -p --json-schema`, default model opus, no API key). Regrade button on errors. Tested end to end.


**Next:** none required. Ideas: more papers when the 2027 exam date nears; when new lectures arrive, add questions.
If a past-paper photo of the missing Feb 2025 page 2 turns up, complete `past-2025-02.json` (drop `"partial"`).

**Machine-specific:** `exams/results/` (your answers + grades) is gitignored because the repo is public; it is in
`.sync-data`, so copy it with `proj data pull` / `proj data push`. Grading needs `claude` installed and logged in on
the machine running the server. `pdfs/` (original course PDFs) existed only in the old Mac folder (moved to the iCloud Trash); it would go in `~/Projects/ttcs-study-hub/pdfs`,
gitignored; never commit it. Rebuilding slide images needs those PDFs and a `.venv` with PyMuPDF.
Rendering podcast audio needs the Mac (Apple Silicon, mlx-audio): venv `.venv-tts` per README.txt, plus ffmpeg.

**2026-12-04:** fixed the quiz "Next question" button showing before an answer (CSS `[hidden]` rule in assets/app.css); full browser sweep of every page found no errors.
