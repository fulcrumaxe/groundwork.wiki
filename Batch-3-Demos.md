# Batch 3 demos

Every Batch 3 improvement and feature, proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Next-gap forecast

![Next-gap forecast](batch-3/due-forecast.gif)

Each Due card estimates its next gap at steady passes. `/due#forecast` (39.0s)

### Queue status chips

![Queue status chips](batch-3/queue-chips.gif)

Due, overdue and new cards carry distinct chips in the queue. `/due#queue-status` (39.0s)

### Grading disclosures

![Grading disclosures](batch-3/grading-how.gif)

Every card says how it is judged before you answer. `/due#grading` (46.0s)

### Lesson read times

![Lesson read times](batch-3/read-times.gif)

The module table of contents estimates minutes per lesson. `/modules/<id>#readtime` (35.0s)

### Keyboard shortcuts

![Keyboard shortcuts](batch-3/shortcuts-cheatsheet.gif)

g then d jumps to Due, ? opens the cheat sheet — typing never hijacked. `/#shortcuts` (41.0s)

## Features

### Module health

![Module health](batch-3/module-health.gif)

Every capability area with its size and ceiling — web.py never grows. `/status#status-modular` (35.0s)

### Grade disputes

![Grade disputes](batch-3/grade-disputes.gif)

Flag a wrong reference with one click; maintainers triage the queue. `/status#status-disputes` (44.0s)

### Workload forecast

![Workload forecast](batch-3/workload-graph.gif)

Reviews due per day for the next 30 days — see busy days coming. `/reviews#workload` (36.0s)

### Module reset

![Module reset](batch-3/module-reset.gif)

Start a module over from a confirm page — lessons stay, progress goes. `/modules/<id>#reset` (49.0s)

### Component gallery

![Component gallery](batch-3/style-guide.gif)

Every UI building block on one dev page, with class names. `/styleguide#styleguide` (40.0s)

### Storage meter

![Storage meter](batch-3/storage-meter.gif)

Database size and per-module rows — growth never surprises. `/status#status-storage` (40.0s)
