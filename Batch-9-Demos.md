# Batch 9 demos

Every Batch 9 improvement and feature, proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Collapse answered cards

![Collapse answered cards](batch-9/collapse.gif)

Answered Due cards collapse in place with inline undo -- no reload. `/due` (43.0s)

### Five-minute session

![Five-minute session](batch-9/minisession.gif)

One click queues about five minutes of the most-overdue cards. `/due` (41.0s)

### Continue interrupted sessions

![Continue interrupted sessions](batch-9/resume.gif)

History rows offer a continue link that rebuilds the queue as it was. `/reviews` (43.0s)

### Shareable session snapshot

![Shareable session snapshot](batch-9/snapshot.gif)

A signed link shows one module's counts -- read-only, no private data. `/share/...` (40.0s)

### Link audit

![Link audit](batch-9/linkcheck.gif)

Every internal link verified against the route table -- in CI. `/modules` (40.0s)

### Dark mode

![Dark mode](batch-9/darkmode.gif)

Dark palette follows the OS -- one media block, all pairs AA. `/status` (36.0s)

### Type scale

![Type scale](batch-9/typescale.gif)

One ratio-based scale for every font size -- no scattered literals. `/status` (40.0s)

### Font pairing

![Font pairing](batch-9/fontstack.gif)

Serif headings, sans body, mono code -- every face ships with the OS. `/status` (40.0s)

## Features

### Threat modelling

![Threat modelling](batch-9/threatmodel.gif)

List a function's abuse cases -- injections, auth gaps, secrets. `/due` (44.0s)

### Secret-scan

![Secret-scan](batch-9/secretscan.gif)

Spot the leaked credential -- quote the exact value or its line. `/due` (44.0s)

### Input-validation audit

![Input-validation audit](batch-9/inputaudit.gif)

Spot the inputs that reach dangerous sinks without validation. `/due` (44.0s)

### Accessibility audit

![Accessibility audit](batch-9/a11yaudit.gif)

Name the access barriers in rendered HTML -- alt, labels, roles, lang. `/due` (44.0s)

### i18n extraction

![i18n extraction](batch-9/i18n.gif)

List the hardcoded UI strings to extract for translation -- exact set match. `/due` (44.0s)

### Regex authoring

![Regex authoring](batch-9/regexex.gif)

Write a regex that matches every required case and rejects the rest. `/due` (44.0s)

### SQL authoring

![SQL authoring](batch-9/sqlex.gif)

Write a SELECT from a spec -- graded on the rows it returns. `/due` (44.0s)

### CSS layout fix

![CSS layout fix](batch-9/cssfix.gif)

Fix a broken CSS block to match the wireframe -- static tolerant grading. `/due` (44.0s)
