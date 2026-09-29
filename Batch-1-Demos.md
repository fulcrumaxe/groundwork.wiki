# Batch 1 demos

Every Batch 1 improvement and feature, proven in 30-60 seconds: the live surface plus the code side. 
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`); 
these looping gifs are the README-sized cuts.

## Improvements

### Nav badge counts

![Nav badge counts](batch-1/nav-counts.gif)

Due, Modules and History counts live in the nav — no guessing. `/#sitenav` (40.0s)

### Resume links

![Resume links](batch-1/resume-links.gif)

Each module card jumps straight to its first unowned lesson. `/modules#resume` (40.0s)

### Queue position

![Queue position](batch-1/queue-position.gif)

Card i of n plus an Up-next tag on the first card. `/due#up-next` (38.0s)

### Difficulty dots

![Difficulty dots](batch-1/difficulty-dots.gif)

Five-dot FSRS difficulty meter on every card. Hover for the number. `/due#difficulty` (40.0s)

### Confidence pills

![Confidence pills](batch-1/confidence-pills.gif)

Rate 1–5 confidence with every answer; powers the calibration coach. `/due#confidence` (45.0s)

### Ctrl+Enter to submit

![Ctrl+Enter to submit](batch-1/ctrl-enter.gif)

Submit from any text field with Ctrl/Cmd+Enter. Try it in the box below. `/due#up-next` (44.0s)

### Copy buttons

![Copy buttons](batch-1/copy-buttons.gif)

Every code block grows a Copy button. Try one in the lesson below. `/modules/{mid}#{lesson}` (40.0s)

### Answer drafts

![Answer drafts](batch-1/answer-drafts.gif)

Type an answer, reload the page — your text survives. Cleared on submit. `/due#up-next` (41.0s)

### Give-up path

![Give-up path](batch-1/give-up.gif)

Stuck? Give up shows the answer and records the lapse honestly. `/due#giveup` (43.0s)

### Due-why tooltips

![Due-why tooltips](batch-1/due-why.gif)

Hover why-due: memory strength, days overdue, lapse count. `/due#due-why` (40.0s)

## Features

### Projects landing

![Projects landing](batch-1/projects-landing.gif)

Every repo you are learning, with owned progress — the front door. `/#projects` (41.0s)

### Comprehension debt meter

![Comprehension debt meter](batch-1/debt-meter.gif)

What changed versus what you can prove you own, per repo and file. `/debt#debt-meter` (39.0s)

### Traceback diagnose page

![Traceback diagnose page](batch-1/diagnose-page.gif)

Paste a crash; every function it names links to its lesson. `/diagnose#diagnose-form` (44.0s)

### Bloom ladder

![Bloom ladder](batch-1/bloom-ladder.gif)

Six rungs beside each concept; lit rungs mark demonstrated skill tiers. `/modules/{mid}#ladder` (43.0s)

### Coverage timeline

![Coverage timeline](batch-1/coverage-timeline.gif)

Every session, what it made, and what stuck. `/reviews#coverage` (39.0s)

### Anki export

![Anki export](batch-1/anki-export.gif)

All cards as tab-separated import: front, back, tags. `/modules#exports` (39.0s)

### RSS feed

![RSS feed](batch-1/rss-feed.gif)

Learning modules as RSS 2.0 for external readers. `/modules#exports` (38.0s)

### Module sharing

![Module sharing](batch-1/module-sharing.gif)

Export a module to JSON, import it into any Groundwork DB. Reviews stay private. `/status#status-share` (38.0s)

### CLI review

![CLI review](batch-1/cli-review.gif)

python3 -m groundwork review — the queue without a browser. `/status#status-cli` (38.0s)

### CI workflow

![CI workflow](batch-1/ci-workflow.gif)

Tests run on every push; status surfaced below. `/status#status-ci` (38.0s)

### Pre-commit hook

![Pre-commit hook](batch-1/precommit-hook.gif)

hooks/pre-commit keeps bad commits out; presence shown below. `/status#status-hooks` (38.0s)

### Write-the-docstring exercises

![Write-the-docstring exercises](batch-1/docstring-type.gif)

Docstring exercise cards render an explanation box. Answer one below. `/due#up-next` (39.0s)
