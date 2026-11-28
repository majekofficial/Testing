# Phademy final article expansion report

Final batch: Batch 8. All 48 short calculator articles have been expanded to the 2,000–3,000 word target. The five original long articles were preserved unchanged.

## Final status

- Short articles expanded: 48 of 48 (100%).
- Original long articles preserved: 5 of 5.
- Total article pages covered: 53.
- Batch 8 pages: Change of Subject, Density and Pressure, Gravitation, Heat, Lens and Mirror, and Simple Machines.
- Scientific Calculator and Wave Calculator received a small final content top-up so all short articles meet the same word-count target.

## Complete source article word counts

| Article | Source words | Status |
|---|---:|---|
| `age-calculator` | 2,080 | expanded, within target |
| `algebra-solver` | 2,102 | expanded, within target |
| `area-calculator` | 2,449 | expanded, within target |
| `average-calculator` | 2,011 | expanded, within target |
| `basic-calculator` | 2,189 | expanded, within target |
| `bmi-calculator` | 2,053 | expanded, within target |
| `calorie-calculator` | 2,151 | expanded, within target |
| `cgpa-calculator` | 2,611 | preserved original long article |
| `change-of-subject-calculator` | 2,223 | expanded, within target |
| `countdown-calculator` | 2,001 | expanded, within target |
| `currency-converter` | 2,024 | expanded, within target |
| `date-calculator` | 2,016 | expanded, within target |
| `density-pressure-calculator` | 2,023 | expanded, within target |
| `discount-calculator` | 2,034 | expanded, within target |
| `exponent-calculator` | 2,343 | expanded, within target |
| `final-grade-calculator` | 2,055 | expanded, within target |
| `force-calculator` | 2,182 | expanded, within target |
| `fraction-calculator` | 2,027 | expanded, within target |
| `gpa-calculator` | 3,031 | preserved original long article |
| `grade-calculator` | 2,869 | preserved original long article |
| `gravitation-calculator` | 2,114 | expanded, within target |
| `heat-calculator` | 2,127 | expanded, within target |
| `inequality-calculator` | 2,338 | expanded, within target |
| `lens-mirror-calculator` | 2,157 | expanded, within target |
| `linear-equation-calculator` | 2,210 | expanded, within target |
| `logarithm-calculator` | 2,297 | expanded, within target |
| `matrix-calculator` | 2,434 | expanded, within target |
| `momentum-calculator` | 2,115 | expanded, within target |
| `motion-calculator` | 2,063 | expanded, within target |
| `ohms-law-calculator` | 2,046 | expanded, within target |
| `percentage-calculator` | 3,053 | preserved original long article |
| `permutation-combination-calculator` | 2,063 | expanded, within target |
| `projectile-motion-calculator` | 2,235 | expanded, within target |
| `quadratic-equation-calculator` | 2,216 | expanded, within target |
| `salary-calculator` | 2,053 | expanded, within target |
| `savings-goal-calculator` | 2,445 | expanded, within target |
| `scientific-calculator` | 2,148 | expanded, within target |
| `sequence-calculator` | 2,199 | expanded, within target |
| `simple-machines-calculator` | 2,146 | expanded, within target |
| `simultaneous-equations-calculator` | 2,327 | expanded, within target |
| `slope-calculator` | 2,143 | expanded, within target |
| `speed-distance-time-calculator` | 2,140 | expanded, within target |
| `statistics-calculator` | 2,198 | expanded, within target |
| `study-time-calculator` | 3,346 | preserved original long article |
| `surd-calculator` | 2,089 | expanded, within target |
| `tax-calculator` | 2,024 | expanded, within target |
| `time-duration-calculator` | 2,022 | expanded, within target |
| `tip-calculator` | 2,063 | expanded, within target |
| `unit-converter` | 2,042 | expanded, within target |
| `volume-calculator` | 2,179 | expanded, within target |
| `wave-calculator` | 2,139 | expanded, within target |
| `word-problem-solver` | 2,711 | expanded, within target |
| `work-energy-power-calculator` | 2,023 | expanded, within target |

## Build and quality checks

- `python3 source/build2.py` ran twice; all generated HTML and sitemap hashes matched between builds.
- All 49 calculator pages have exactly one H1 and no duplicate HTML IDs.
- Local links in calculator pages resolve to files in the project.
- Expanded short articles have no duplicate H2 headings.
- `sitemap.xml` parses successfully and `source/seo_meta.json` is valid JSON.
- `phademy.js`, `phademy.css` and `sw.js` are byte-for-byte unchanged from the Batch 7 checkpoint.
- The five original long source articles are byte-for-byte unchanged.
- All other article source files outside the eight final touch-up pages are unchanged from Batch 7.
- Calculator formulas and limitations were checked against the existing `source/app.js` implementation.

## Testing limitation

- A live browser interaction test and 390 px mobile visual/sideways-scroll test were not run because a browser executable is unavailable in this environment. Please perform a final browser smoke test before publishing.
- No ranking or search-position outcome is guaranteed. The expanded pages provide more complete, useful coverage, but indexing, competition, site authority, technical performance and user behaviour also affect rankings.
