# Batch 14 demos

Batch 14 wired two Batch 13 engines into the live scheduler -- no new modules, just the seams, each proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Features

### Due queue orders by mastery

![Due queue orders by mastery](batch-14/dueorder.gif)

Weakest concept leads via the order_due bridge -- blank mastery keeps legacy order. `/due` (38.0s)

### Streaks stretch the schedule

![Streaks stretch the schedule](batch-14/streaksched.gif)

submit_review feeds trailing grades to sched -- strong cards return later. `/due` (37.0s)
