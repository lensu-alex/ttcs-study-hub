TTCS Study Hub
==============

Open index.html (double-click). Everything runs locally, no internet needed.
Progress (slides viewed, quiz scores, known flashcards) is kept in this browser only.

Folders
  pdfs/     the original course PDFs from SharePoint (Class folder); kept on this laptop only,
            not in the GitHub copy. The Original PDF button only shows when opened from disk.
  slides/   every page rendered as an image, thumbs/ the small previews
  data/     slides.js (titles + searchable text, generated)
            notes-1.js … notes-4.js (the explanation shown next to each slide, written by hand)
            glossary.js (acronyms and Unix names; found in each slide's text automatically)
            quiz-1.js, quiz-2.js (questions; the first option is the correct one)
            commands.js (cheat sheet + the commands flashcard deck)
            theory.js (theory flashcards: question, short answer, lecture, slide)
  assets/   app.js, app.css
  tools/    build.py, regenerates slides/, thumbs/ and data/slides.js
            podcast.py, turns podcast/scripts/epNN.txt into podcast/audio/epNN.mp3 and data/podcast.js
  podcast/  scripts/ (the episode text, one "A: …" / "B: …" line per turn; A = Alex, B = Sam)
            audio/ (the mp3 files the Podcast page plays)

Adding a new lecture
  1. Put the PDF in pdfs/ (e.g. course12.pdf).
  2. Add an entry for it to the DOCS list at the top of tools/build.py.
  3. Run:  python3 -m venv .venv && .venv/bin/pip install pymupdf
           .venv/bin/python tools/build.py .
  4. Optional: add a "c12" block of questions to data/quiz-2.js and rows to data/commands.js
     and theory cards to data/theory.js.
  5. Explanations: add a "c12" block to a data/notes-*.js file, one entry per slide number
     (format at the top of notes-1.js). New acronyms go in data/glossary.js; they then show up
     next to every slide that uses them, in the Glossary page and in search.

Podcast episodes
  Voices are Kokoro (free, runs locally on the Mac, Apple Silicon only). One-time setup:
           python3 -m venv .venv-tts && .venv-tts/bin/pip install mlx-audio soundfile "misaki[en]"
           brew install ffmpeg
  For a new lecture: write podcast/scripts/ep12.txt in the same format (spell acronyms as "C P U",
  commands as people say them, no symbols), then run  .venv-tts/bin/python tools/podcast.py
  It renders every script that has no mp3 yet (about 2 minutes per episode) and rewrites data/podcast.js.

In the slide viewer: E shows or hides the explanation, T the thumbnails, F is full screen.

Practice exams (exams.html)
  15 practice papers in the style of Olaru's written exam (70 points, 80 minutes) plus the
  3 real past papers translated to English. Claude grades your answers on this laptop.
  Shortcut: double-click "TTCS Exams" on the Desktop (make it once per laptop: sh ../lensu-alex.github.io/local/make-shortcut.sh   once per laptop: one "Study Hubs" shortcut for all hubs
            It starts the server in the background and opens the page.
  Start:   python3 exams/server.py --open      (then http://localhost:8642/exams.html)
  No server: exams.html reads exams/bank/index.json and lets you mark yourself (python3 exams/make-index.py after changing the bank)
  Needs:   python3 and Claude Code (`claude`, logged in). No API key: grading runs
           `claude -p` with your own subscription. Works the same on macOS and Linux.
  Phone:   python3 exams/server.py --host 0.0.0.0, then open http://<laptop>:8642/exams.html
           (e.g. the Tailscale name). Only do this on networks you trust.
  Files:   exams/bank/*.json        questions, model answers and rubrics (in git)
           exams/server.py          the page's API + the grading queue
           exams/results/<exam>/    your attempts and grades (NOT in git, the repo is public;
                                    copy them between laptops with `proj data pull` / `push`)
  The GitHub Pages copy of exams.html only shows how to start the local server.
  Grading fails? The answers stay saved; fix the problem and press Regrade on the result.
