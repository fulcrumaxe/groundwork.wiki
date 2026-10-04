# Batch 10 demos

Every Batch 10 improvement and feature, proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Wordmark

![Wordmark](batch-10/wordmark.gif)

One inline SVG lockup signs every page header -- no files, no fonts. `/due` (36.0s)

### Bloom chip colors

![Bloom chip colors](batch-10/bloomchips.gif)

Each Bloom tier has its own chip color in cards, History, and coach. `/due` (31.0s)

### Progress bar motion

![Progress bar motion](batch-10/progbar.gif)

Progress fills ease over 200ms -- instant for reduced motion. `/modules` (31.0s)

### Owned badge reveal

![Owned badge reveal](batch-10/ownedbadge.gif)

Newly Owned concepts celebrate with a calm quarter-second reveal. `/modules` (35.0s)

### Due card stagger

![Due card stagger](batch-10/stagger.gif)

Due cards fade up in 35ms steps -- pure CSS, no framework. `/due` (31.0s)

### Disclosure carets

![Disclosure carets](batch-10/carets.gif)

Every hint disclosure shares one CSS chevron -- semantics stay native. `/due` (31.0s)

### Code line numbers

![Code line numbers](batch-10/codelines.gif)

Every code block numbers its lines -- CSS counters, clean copies. `/modules` (35.0s)

### Tiny syntax highlight

![Tiny syntax highlight](batch-10/highlight.gif)

Python/TS snippets color with no dependencies -- unknown langs stay plain. `/status` (36.0s)

## Features

### CLI UX review

![CLI UX review](batch-10/cliux.gif)

Spot the one usability flaw in a --help screen -- name its category. `/due` (44.0s)

### Log reading

![Log reading](batch-10/logread.gif)

Diagnose an outage from logs alone -- name the exact root cause, not a red herring. `/due` (44.0s)

### Metrics reading

![Metrics reading](batch-10/metrics.gif)

Spot which graph regressed at the deploy mark -- reply with its letter. `/due` (44.0s)

### Flame-graph reading

![Flame-graph reading](batch-10/flame.gif)

Spot the frame that dominates a flame graph -- name it and say why (widest bar wins). `/due` (44.0s)

### Crash triage

![Crash triage](batch-10/crashdump.gif)

Read a mini traceback -- name the crashing function and the fix category. `/due` (44.0s)

### Dependency upgrade

![Dependency upgrade](batch-10/depupgrade.gif)

Migrate a caller across a breaking pin bump -- new-API shape in, old shape out. `/due` (44.0s)

### License-check

![License-check](batch-10/licensecheck.gif)

Judge whether a dependency fits this AGPL-3.0 project -- verdict plus reason. `/due` (44.0s)

### Containerize it

![Containerize it](batch-10/containerize.gif)

Write a Dockerfile for a small service -- static build gate, no partial credit. `/due` (44.0s)
