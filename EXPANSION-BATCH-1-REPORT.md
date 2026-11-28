# Phademy expansion: Batch 1 (53 -> 60 calculators)

New calculators (all live pages, linked from the homepage, subject hub, search menu and sitemap):

| Calculator | Page | Modes |
|---|---|---|
| Trigonometry | trigonometry-calculator.html | right triangle (3 inputs), any triangle (SSS, SAS, ASA/AAS, SSA with ambiguous case), ratios of any angle + unit circle, inverse trig |
| Probability | probability-calculator.html | single event, two events (independent / exclusive / P(A and B) / P(A or B)), binomial, Bayes' rule |
| Coordinate Geometry | coordinate-geometry-calculator.html | circles (5 ways in, line-circle), triangle centres, section formula, point-line, polygon area |
| Frequency Tables | frequency-tables-calculator.html | raw numbers, categories, raw with class width, grouped data (continuous or whole-number), histogram + ogive |
| Sound and Echo | sound-echo-calculator.html | echo, speed vs temperature, thunder, Doppler, decibels (5 sub-modes), pipes, beats |
| Electric Circuits | electric-circuits-calculator.html | series, parallel, mixed (4 layouts), voltage divider, current divider, battery internal resistance, wire resistance |
| Radioactivity | radioactivity-calculator.html | half-life decay (4 unknowns), activity, carbon-14 dating, decay equations, binding energy |

Overlap decisions: Coordinate Geometry leaves slope/distance/midpoint to the Slope Calculator; Electric Circuits
goes beyond the two-resistor series/parallel in Ohm's Law (many resistors, mixed networks, dividers, internal resistance).

## Files changed
- phademy.js (new calculators + 7 registry entries), phademy.css (result cards/tables styles)
- index.html (7 new cards, "60 free calculators"), mathematics.html, physics.html ("Coming Soon" cards replaced)
- sitemap.xml (+7 URLs), cache-version query strings on every page
- 7 new pages. No other existing page changed.

## How it is built (for future batches)
`python3 source/build_ext.py` rebuilds everything from `source/base/` + `source/ext/` (safe to repeat).
Add a calculator = one JS file in source/ext/, one article in source/ext/articles/, one entry in source/ext/tools.json.
Tests: `source/test/t_*.py` (Playwright). Pages were also checked at phone and desktop widths, light and dark mode.
