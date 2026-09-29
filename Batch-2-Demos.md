# Batch 2 demos

Every Batch 2 improvement and feature, proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Relative timestamps

![Relative timestamps](batch-2/relative-times.gif)

History reads as “just now” and “3h ago” — hover any time for the exact timestamp. `/reviews#timestamps` (36.0s)

### Memory-strength bars

![Memory-strength bars](batch-2/memory-strength.gif)

Each Due card shows its FSRS memory strength in days, as a bar. `/due#memory` (41.0s)

### Module sorting

![Module sorting](batch-2/module-sort.gif)

The Modules library toggles newest-first and oldest-first. `/modules#sort` (42.0s)

### Snooze a card

![Snooze a card](batch-2/snooze-card.gif)

Not today? Snooze pushes one card to tomorrow — no grade recorded. `/due#snooze` (37.0s)

### Back-to-top link

![Back-to-top link](batch-2/back-to-top.gif)

Long module pages grow a floating Back to top link. `/modules#top` (35.0s)

## Features

### Groundwork seed

![Groundwork seed](batch-2/seed-modules.gif)

Groundwork itself ships as learnable modules: export one repo's modules to a seed file, import it anywhere. `/status#status-seed` (40.0s)

### Sitemap and robots

![Sitemap and robots](batch-2/sitemap-robots.gif)

Every page and module listed for crawlers; see the live map below. `/status#status-sitemap` (36.0s)

### Week in review

![Week in review](batch-2/week-review.gif)

Attempts, active days and pass rate for the last 7 days — a weekly ritual. `/reviews#week` (37.0s)

### Review-log CSV export

![Review-log CSV export](batch-2/reviews-csv.gif)

Every attempt as CSV for personal analysis — grades, confidence, answers. `/status#status-csv` (38.0s)

### Read-only modules API

![Read-only modules API](batch-2/readonly-api.gif)

Modules with concept and card counts as JSON, for dashboards. `/status#status-api` (36.0s)

### Read-only due-queue API

![Read-only due-queue API](batch-2/due-api.gif)

The live due queue as JSON — same order as the Due page. `/status#status-api-due` (37.0s)
