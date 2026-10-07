# Batch 15 demos

Batch 15 banked calibration into the database (reviews.points, cards.last_probe) and wired four engines into live paths -- every submit pays, every bet settles, History deals, probes live once. Each proven in 30-60 seconds: the live surface plus the code side.
Full-quality mp4s are built locally (`nix run .#demo-video -- --scenario <name> --out demos/`);
these looping gifs are the README-sized cuts.

## Features

### Every submit banks

![Every submit banks](batch-15/bankpoints.gif)

submit_review banks signed points beside the grade -- verdict shows it, History totals it. `/due` + `/reviews` (42.0s)

### Verdicts settle the bet

![Verdicts settle the bet](batch-15/drillsettle.gif)

Every confidence states odds -- the verdict settles win or lose beside the banked score. `/due` (35.0s)

### History deals the card

![History deals the card](batch-15/coachcard.gif)

Live attempts deal the intervention -- weakest skill named, small samples silent. `/reviews` (35.0s)

### Probes live once

![Probes live once](batch-15/probelife.gif)

Owned cards resurface flagged -- answered once, stamped, never flagged twice. `/due` (46.0s)
