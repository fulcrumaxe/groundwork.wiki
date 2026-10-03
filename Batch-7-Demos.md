# Batch 7 demos

Every Batch 7 improvement and feature, proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Whole-card module links

![Whole-card module links](batch-7/clickcards.gif)

Every module card is one big target with a visible keyboard focus ring. `/modules` (43.0s)

### Mark as reviewed

![Mark as reviewed](batch-7/reviewed.gif)

Re-read a lesson? Tick it reviewed -- no answer, no grade, kept in your browser. `/modules/<id>` (43.0s)

### Module status filter

![Module status filter](batch-7/modfilter.gif)

The Modules library filters by status -- all, in-progress, owned, stale. `/modules` (38.0s)

### Modules pagination

![Modules pagination](batch-7/modpages.gif)

Past 50 modules the library splits into pages -- page links keep your filters. `/modules` (38.0s)

### Concept chips link to lessons

![Concept chips link to lessons](batch-7/chiplinks.gif)

Every concept's status chip jumps straight to its lesson section. `/modules/<id>` (43.0s)

### Recently visited strip

![Recently visited strip](batch-7/recent.gif)

Due opens with your last 8 modules -- kept in this browser only. `/due` (39.0s)

### Unsaved-answer guard

![Unsaved-answer guard](batch-7/unsaved.gif)

Start typing an answer and wander off and the browser asks first. `/due` (36.0s)

### Result verdict auto-scroll

![Result verdict auto-scroll](batch-7/autoscroll.gif)

After grading, the verdict block takes focus and scrolls into view. `/due` (44.0s)

## Features

### Property-test authoring

![Property-test authoring](batch-7/proptest.gif)

State assert invariants for a function -- each one runs green or tells you which failed. `/status#status-b7-proptest` (44.0s)

### Fuzz-target triage

![Fuzz-target triage](batch-7/fuzztriage.gif)

Reproduce a fuzzer-found crash: write the minimal failing call and name the crashing line. `/status#status-b7-fuzztriage` (44.0s)

### Perf-fix exercises

![Perf-fix exercises](batch-7/perffix.gif)

Rewrite a loop-heavy function so it scores lower -- AST-measured, tests stay green. `/status#status-b7-perffix` (44.0s)

### Memory-profile reading

![Memory-profile reading](batch-7/memprofile.gif)

Read a tracemalloc-style snapshot and name the top-allocating line. `/status#status-b7-memprofile` (44.0s)

### Race-hunt

![Race-hunt](batch-7/racehunt.gif)

Spot the shared mutable state: name the line plus the fix -- local copy, lock, or parameter. `/status#status-b7-racehunt` (44.0s)

### Dead-code elimination

![Dead-code elimination](batch-7/deadcode.gif)

Cut the flagged dead function, branch, or import -- remaining tests stay green. `/status#status-b7-deadcode` (44.0s)

### Config extraction

![Config extraction](batch-7/configex.gif)

Hoist magic values into named constants; hidden tests stay green. `/status#status-b7-configex` (44.0s)

### API-signature design

![API-signature design](batch-7/apidesign.gif)

Design a function signature -- name, params with defaults, return annotation. `/status#status-b7-apidesign` (44.0s)
