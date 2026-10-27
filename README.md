# Thyroid Guide

A bedside tool for reading thyroid function tests and adjusting thyroid drugs in adults, by Warodom Phaenthong, M.D.
It is one self-contained HTML page (`thyroid-guide.html`, opened by `index.html`) that runs in the browser, with no
installation and no data sent anywhere.

It is decision support for healthcare professionals, not a substitute for the source guidelines, your hospital's
protocols, product labels or clinical judgement.

**Open it:** https://sirmarkthemighty-ctrl.github.io/Thyroid_Guide/

## What it contains

Three tabs share one lab panel (TSH, free T4, free T3, total T4/T3, TRAb, anti-TPO) and one patient card:

1. **TFT interpretation**: TSH × FT4 pattern grid, range bars, a ranked differential from clinical clues
   (TRAb, uptake scan, goitre, postpartum, drugs), next tests, and pitfalls such as biotin, heparin, amiodarone,
   non-thyroidal illness and pregnancy.
2. **Hyperthyroid (antithyroid drugs)**: methimazole / carbimazole / PTU starting dose by FT4 × upper limit
   (ATA 2016), titration steps, first-trimester switch to PTU, agranulocytosis and liver-injury rules, beta-blocker
   advice, Burch–Wartofsky storm score, GREAT relapse score, remission and definitive-therapy guidance.
3. **Hypothyroid (levothyroxine)**: whether to treat subclinical hypothyroidism, starting doses, TSH-guided dose
   steps with targets for age, pregnancy (ATA 2026), central hypothyroidism and thyroid cancer (ATA 2015),
   absorption checks, myxoedema coma doses, and a weekly tablet schedule built from the strengths you have.

Also: history auto-fill (reads units and Thai prescription notation such as "MMI (5) 2x3"), 18 worked examples,
unit switching with reference-range conversion, pregnancy-adjusted ranges, copy and print, colour-coded folding
blocks, light and dark themes, phone layout. Default reference ranges are Roche Elecsys adult ranges; replace them
with your laboratory's.

Tap the version badge next to the title for the changelog. The disclaimer and the references for the open tab are
at the bottom of the page.

## Editing

`thyroid-guide.html` is a single hand-written file (HTML, CSS and plain JavaScript; no build step).
To check the interface after a change, serve the folder (`node .claude/serve-static.js 8765`), open
`http://localhost:8765/thyroid-guide.html`, load `/.claude/ui-audit.js` in the page and run
`window.__uiAudit(document.body)` at desktop and phone (375 px) width.

## Licence

Copyright (c) 2026 Warodom Phaenthong, M.D. The app's code and text are licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): share and adapt for non-commercial use,
with credit, under the same licence. The source guidelines and scores belong to their publishers; see `NOTICE`.
