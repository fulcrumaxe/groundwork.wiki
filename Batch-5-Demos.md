# Batch 5 demos

Every Batch 5 improvement, proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Unique page titles

![Unique page titles](batch-5/titles.gif)

Every page names its context; browser tabs stay distinct. `/due` (39.0s)

### Empty states with next action

![Empty states with next action](batch-5/empty.gif)

No dead ends: every dry page offers a next step. `/due#done-hero` (41.0s)

### Print stylesheet

![Print stylesheet](batch-5/printcss.gif)

Lessons print cleanly as serif study sheets. `/modules/<id>/handout/<node>` (42.0s)

### Copy-link anchors

![Copy-link anchors](batch-5/copylink.gif)

Every lesson section carries its own deep link. `/modules/<id>` (41.0s)

### Session-end summary

![Session-end summary](batch-5/session.gif)

Answered, accuracy and what returns when -- the 5-minute debrief. `/due#done-hero` (41.0s)

### Palette CSS variables

![Palette CSS variables](batch-5/palette.gif)

One :root token source for ink, paper, accents, pass/fail/stale. `/due` (41.0s)

### Cover colors

![Cover colors](batch-5/cover.gif)

Each module gets a stable cover hue from its repo hash. `/modules` (41.0s)

### Gardener stages

![Gardener stages](batch-5/garden.gif)

Concepts grow seed to sprout to tree; no streaks. `/modules` (40.0s)

### Misconception callouts

![Misconception callouts](batch-5/misconceptions.gif)

Lessons flag the wrong idea learners most often hold. `/modules/<id>` (41.0s)

### Exit tickets

![Exit tickets](batch-5/exitticket.gif)

Each lesson ends with one ungraded retrieval question. `/modules/<id>#exitticket-demo` (41.0s)

### Private lesson notes

![Private lesson notes](batch-5/lessonnotes.gif)

A per-lesson scratchpad kept in your browser only. `/modules/<id>` (41.0s)

### Reading-progress bar

![Reading-progress bar](batch-5/readprogress.gif)

A slim bar shows how far through a module page you are. `/status#status-b5-readprogress` (37.0s)

### File-map mini-view

![File-map mini-view](batch-5/filemap.gif)

Breadcrumbs show where a concept sits in the repo tree. `/modules` (41.0s)

### Prerequisite chain

![Prerequisite chain](batch-5/prereq.gif)

Understand-X-first path with jump links atop each module. `/modules/<id>` (41.0s)

### Empty-answer guard

![Empty-answer guard](batch-5/answerguard.gif)

Blank submits get an inline warning instead of silence. `/status#status-b5-answerguard` (37.0s)

### Char and line counts

![Char and line counts](batch-5/charcount.gif)

Code textareas report chars, lines and words as you type. `/status#status-b5-charcount` (37.0s)
