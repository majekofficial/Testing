# Phademy article expansion, batch 3 checkpoint

Expanded in batch 3: Area, Basic, Speed-Distance-Time, Tip, Tax and Savings Goal calculators.
Batch 1 and batch 2 article sources remain unchanged. The five original long articles remain untouched.
Word counts below are visible source article text with HTML tags excluded. The expansion target is 2,000 to 3,000 words per article.

## Batch 3 word counts

| Article | Source words | Generated page words | Status |
|---|---:|---:|---|
| area-calculator | 2,433 | 2,618 | expanded batch 3 |
| basic-calculator | 2,146 | 2,340 | expanded batch 3 |
| speed-distance-time-calculator | 2,153 | 2,355 | expanded batch 3 |
| tip-calculator | 2,057 | 2,245 | expanded batch 3 |
| tax-calculator | 2,039 | 2,227 | expanded batch 3 |
| savings-goal-calculator | 2,465 | 2,668 | expanded batch 3 |

## Content and accuracy notes

- Area article explains the 11 available shape options, dimensions, shape-specific constraints, compound areas, scale drawings and squared-unit conversions. It corrects the old introductory wording that referred to twelve shapes.
- Basic calculator article explains order of operations, left-to-right handling for equal-priority operations, brackets, percentages, decimal precision and keypad use.
- Speed-distance-time article covers the three rearranged formulas, the calculator's three unit modes, time conversion, round-trip average speed, and the difference between speed and velocity.
- Tip article documents the calculator's bill, percentage and equal-person split, including rounding differences and service-charge limitations.
- Tax article distinguishes a flat percentage calculation from jurisdiction-specific tax and progressive income-tax calculations. The banded example is explicitly hypothetical.
- Savings article explains the remaining-goal divided by months formula, affordability, separate goals, irregular income and the calculator's exclusion of interest, inflation and fees.

## All article source word counts

| Article | Words | Status |
|---|---:|---|
| age-calculator | 2075 | expanded batch 1 |
| algebra-solver | 566 | not yet expanded |
| area-calculator | 2433 | expanded batch 3 |
| average-calculator | 1986 | expanded batch 1 |
| basic-calculator | 2146 | expanded batch 3 |
| bmi-calculator | 2084 | expanded batch 1 |
| calorie-calculator | 2179 | expanded batch 2 |
| cgpa-calculator | 2640 | protected long article |
| change-of-subject-calculator | 555 | not yet expanded |
| countdown-calculator | 2010 | expanded batch 2 |
| currency-converter | 2048 | expanded batch 1 |
| date-calculator | 2009 | expanded batch 2 |
| density-pressure-calculator | 554 | not yet expanded |
| discount-calculator | 2086 | expanded batch 2 |
| exponent-calculator | 570 | not yet expanded |
| final-grade-calculator | 625 | not yet expanded |
| force-calculator | 569 | not yet expanded |
| fraction-calculator | 2113 | expanded batch 1 |
| gpa-calculator | 3015 | protected long article |
| grade-calculator | 2844 | protected long article |
| gravitation-calculator | 511 | not yet expanded |
| heat-calculator | 536 | not yet expanded |
| inequality-calculator | 494 | not yet expanded |
| lens-mirror-calculator | 668 | not yet expanded |
| linear-equation-calculator | 476 | not yet expanded |
| logarithm-calculator | 540 | not yet expanded |
| matrix-calculator | 534 | not yet expanded |
| momentum-calculator | 547 | not yet expanded |
| motion-calculator | 629 | not yet expanded |
| ohms-law-calculator | 576 | not yet expanded |
| percentage-calculator | 3021 | protected long article |
| permutation-combination-calculator | 570 | not yet expanded |
| projectile-motion-calculator | 652 | not yet expanded |
| quadratic-equation-calculator | 612 | not yet expanded |
| salary-calculator | 2046 | expanded batch 2 |
| savings-goal-calculator | 2465 | expanded batch 3 |
| scientific-calculator | 553 | not yet expanded |
| sequence-calculator | 522 | not yet expanded |
| simple-machines-calculator | 600 | not yet expanded |
| simultaneous-equations-calculator | 493 | not yet expanded |
| slope-calculator | 565 | not yet expanded |
| speed-distance-time-calculator | 2153 | expanded batch 3 |
| statistics-calculator | 626 | not yet expanded |
| study-time-calculator | 3330 | protected long article |
| surd-calculator | 527 | not yet expanded |
| tax-calculator | 2039 | expanded batch 3 |
| time-duration-calculator | 2018 | expanded batch 2 |
| tip-calculator | 2057 | expanded batch 3 |
| unit-converter | 2084 | expanded batch 1 |
| volume-calculator | 583 | not yet expanded |
| wave-calculator | 468 | not yet expanded |
| word-problem-solver | 680 | not yet expanded |
| work-energy-power-calculator | 560 | not yet expanded |

## Validation

- All six source articles and all six generated article sections exceed 2,000 visible words.
- Formula examples were checked against the current calculator logic in `source/app.js`.
- Exactly one H1 per generated HTML page: PASS.
- Duplicate IDs across generated HTML pages: PASS.
- Duplicate H2 headings in the six batch 3 articles: PASS.
- Local internal links across generated HTML pages: PASS.
- Sitemap XML parses successfully: PASS.
- Two consecutive builds produce identical HTML and sitemap hashes: PASS.
- Batch 1 and batch 2 source article files compared with the batch 2 checkpoint: unchanged.
- `phademy.js`, `phademy.css` and `sw.js` compared with the original uploaded source ZIP: byte-for-byte unchanged.
- Live in-browser calculator interaction test: NOT RUN because no browser executable is installed in this environment.
- 390 px visual/sideways-scroll test: NOT RUN for the same reason.

## Overall progress

- Original long articles protected: 5
- Expanded in batch 1: 6
- Expanded in batch 2: 6
- Expanded in batch 3: 6
- Remaining short articles: 30
- Total calculator articles tracked: 53

This is an intermediate full-source checkpoint, not the final deployment package.
