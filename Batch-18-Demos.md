# Batch 18 demos

Batch 18 hardened the reading surfaces and shipped the oral-exam tier -- layout reserves, a token table, snapshot goldens, example-first lessons, and eight Due exercise types from mastery interviews to naming fluency. Each proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Improvements

### Stable Parsons drag lists

![Stable Parsons drag lists](batch-18/parsons.gif)

Parsons code-order lists reserve space for every line before first paint -- the submit row stays put. `/due` (44.0s)

### Design tokens

![Design tokens](batch-18/tokens.gif)

One token table documents every palette and radius token in the README and the styleguide. `/styleguide#design-tokens` (39.0s)

### Page snapshot goldens

![Page snapshot goldens](batch-18/pagesnap.gif)

Core pages diff against committed goldens -- drift fails CI. `/status#status-b18-pagesnap` (35.0s)

### Emoji-free icons

![Emoji-free icons](batch-18/emoji.gif)

No raw emoji icons -- text words, SVG chevrons and CSS shapes, all readable with styles off. `/status#status-b18-emoji` (34.0s)

### Motion budget

![Motion budget](batch-18/motion.gif)

Every animation finishes in 300ms or less, and reduced-motion users always see the still end state. `/status#status-b18-motion` (32.0s)

### High-contrast mode

![High-contrast mode](batch-18/contrast.gif)

Chips, badges, and progress bars stay legible under OS high-contrast and forced-colors -- system colors, not washed-out tints. `/status#status-b18-contrast` (32.0s)

### Explain it differently

![Explain it differently](batch-18/explainflip.gif)

Flip any lesson example-first or definition-first -- same content, the order that clicks. `/modules?level=2&order=examples` (40.0s)

### Inline glossary tooltips

![Inline glossary tooltips](batch-18/glossary.gif)

Jargon in leveled explainers defines itself on hover -- no lookup, no lost place. `/modules?level=2` (40.0s)

## Features

### Mastery interview

![Mastery interview](batch-18/interview.gif)

Defend a concept aloud like an oral exam -- speak it, write it, and clear half the rubric points. `/due` (44.0s)

### Transfer test

![Transfer test](batch-18/transfer.gif)

Same idea in code you have never seen -- no lesson links on the front; the sandbox checks the behavior. `/due` (44.0s)

### Far-transfer challenge

![Far-transfer challenge](batch-18/fartransfer.gif)

Port a pattern to the other language -- Python to JS/TS or back -- with every behavior intact. `/due` (44.0s)

### Pressure drill

![Pressure drill](batch-18/pressure.gif)

Diagnose a production-style log against a 90s clock -- follow the victim request, not the noise. `/due` (44.0s)

### Incident replay

![Incident replay](batch-18/incident.gif)

Replay a past outage -- signal, detection, mitigation, prevention, and timeline order, rubric-graded. `/due` (46.0s)

### Pre-mortem

![Pre-mortem](batch-18/premortem.gif)

List how this code could fail before it does -- errors, retries, races, leaks. `/due` (44.0s)

### Reading fluency

![Reading fluency](batch-18/fluency.gif)

Skim a snippet on a 90s budget, gist it in one line, then verify with three probes -- keyword, locate, owner. `/due` (44.0s)

### Naming fluency

![Naming fluency](batch-18/nameguess.gif)

Guess what a name does before reading its docstring -- prediction then verify. `/due` (44.0s)
