# Batch 6 demos

Every Batch 6 improvement and feature, proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Global header search

![Global header search](batch-6/search.gif)

One box in the header searches concepts, modules, and symbols. `/` (43.0s)

### Page breadcrumbs

![Page breadcrumbs](batch-6/crumbs.gif)

Every nested page opens with its trail -- ledger first, then module. `/status#status-b6-crumbs` (39.0s)

### Explainer level carry-over

![Explainer level carry-over](batch-6/levelcarry.gif)

Pick Plain words once and every link keeps it. `/status#status-b6-levelcarry` (39.0s)

### Sticky TOC highlight

![Sticky TOC highlight](batch-6/tochighlight.gif)

The sticky module TOC marks the section you are reading. `/modules/<id>` (43.0s)

### Card deep-links

![Card deep-links](batch-6/cardlinks.gif)

Every History attempt links straight to the exact card. `/reviews#attempts` (43.0s)

### Lesson pager

![Lesson pager](batch-6/pager.gif)

Walk a module one lesson at a time -- previous, next, position. `/modules/<id>` (43.0s)

### Footer sitemap

![Footer sitemap](batch-6/footnav.gif)

Every page ends in a grouped site map -- no dead ends. `/` (39.0s)

### Scroll position kept

![Scroll position kept](batch-6/scrollpos.gif)

Answering a card lands you back where you left off. `/due` (43.0s)

## Features

### Name-that-smell

![Name-that-smell](batch-6/smell.gif)

Read a real snippet and name its dominant code smell. `/status#status-b6-smell` (44.0s)

### Rename-symbol exercise

![Rename-symbol exercise](batch-6/renameex.gif)

Propose a clearer name; convention-checked, rubric-justified. `/status#status-b6-renameex` (44.0s)

### Complexity golf

![Complexity golf](batch-6/golf.gif)

Rewrite a nested function so it nests less -- tests stay green. `/status#status-b6-golf` (44.0s)

### Dependency-injection swap

![Dependency-injection swap](batch-6/diretro.gif)

Rewrite a hardcoded dependency as a parameter; callers stay green. `/status#status-b6-diretro` (44.0s)

### Error-handling retrofit

![Error-handling retrofit](batch-6/errbranch.gif)

Add the missing error branch: the fault harness fails until you do. `/due` (44.0s)

### Logging retrofit

![Logging retrofit](batch-6/logretro.gif)

Name the right log level for each marked line. `/status#status-b6-logretro` (44.0s)

### Type-annotation retrofit

![Type-annotation retrofit](batch-6/typeanno.gif)

Unannotated function in, full annotations out -- AST-graded. `/status#status-b6-typeanno` (44.0s)

### Doc-example doctest

![Doc-example doctest](batch-6/docdoctest.gif)

Write a >>> example that passes as a real doctest run. `/status#status-b6-docdoctest` (44.0s)
