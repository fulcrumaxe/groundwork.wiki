# Batch 8 demos

Every Batch 8 improvement and feature, proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Spot external links at a glance

![Spot external links at a glance](batch-8/extlinks.gif)

External links now show a marker plus screen-reader note while internal routes and repo paths stay plain. `/modules/<id>` (37.0s)

### Canonical URL contract

![Canonical URL contract](batch-8/canonurl.gif)

One language-prefix-free URL per page -- the full route table lives on Status. `/reviews` (40.0s)

### Origin allowlist guard

![Origin allowlist guard](batch-8/originguard.gif)

?origin back-links only return to known app pages -- open-redirect shapes fall back to the queue. `/due` (45.0s)

### Primary button first

![Primary button first](batch-8/buttons.gif)

Every form leads with its primary action -- tab order matches visual order. `/modules/<id>/reset` (40.0s)

### Per-page hooks

![Per-page hooks](batch-8/pageids.gif)

Every page carries a data-page hook from a closed registry -- future pages cannot ship unstyled. `/due` (45.0s)

### Archived-module notice

![Archived-module notice](batch-8/archived.gif)

Deleted modules explain themselves with search and siblings, not a bare 404. `/modules/<id>` (43.0s)

### Merged site nav

![Merged site nav](batch-8/sitenav.gif)

Header and footer render from one nav table -- one active state, no drift. `/due` (39.0s)

### Answer-field autofocus

![Answer-field autofocus](batch-8/autofocus.gif)

Cards focus their answer box as they scroll into view -- just start typing. `/due` (51.0s)

## Features

### Spec writing

![Spec writing](batch-8/specwrite.gif)

Write acceptance criteria for a function: every checkbox -- inputs, returns, edge cases -- must appear. `/due` (44.0s)

### Commit-message authorship

![Commit-message authorship](batch-8/commitmsg.gif)

Summarize a diff as a commit message: imperative subject naming the what and the why. `/due` (44.0s)

### Changelog entry

![Changelog entry](batch-8/changelog.gif)

Write a keep-a-changelog entry: pick the Added/Changed/Fixed section and state the user-visible impact. `/due` (44.0s)

### Issue reproduction

![Issue reproduction](batch-8/repro.gif)

Write a minimal repro script from a bug report; the sandbox confirms it fails. `/due` (45.0s)

### Bisect drill

![Bisect drill](batch-8/bisect.gif)

Name the breaking commit in a synthetic history -- hash or index, off-by-one fails. `/due` (44.0s)

### Rebase-conflict resolution

![Rebase-conflict resolution](batch-8/rebase.gif)

Resolve a planted git-conflict block keeping both sides -- markers gone, code parses. `/due` (44.0s)

### Migration authoring

![Migration authoring](batch-8/migration.gif)

Rename a record field with a default across fixture rows -- a move, never a copy. `/due` (44.0s)

### Rollback planning

![Rollback planning](batch-8/rollback.gif)

Order the rollback steps for a bad deploy -- freeze, flag, revert, verify. `/due` (44.0s)
