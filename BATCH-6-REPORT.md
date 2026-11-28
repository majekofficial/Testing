# Phademy article expansion, Batch 6 checkpoint

## Scope

Expanded six physics articles as a connected learning cluster: SUVAT equations of motion, projectile motion, force, momentum and impulse, work-energy-power, and Ohm's law. Existing source text was retained and supplemented with unique explanatory sections. The material was checked against the actual calculator formulas, fields and limitations in the project source.

## Article word counts

Visible text words, with HTML tags excluded. Source count is from `source/articles/`; generated count is from the complete page.

| Article | Source words | Generated page words |
|---|---:|---:|
| motion-calculator | 2,063 | 2,218 |
| projectile-motion-calculator | 2,235 | 2,382 |
| force-calculator | 2,182 | 2,329 |
| momentum-calculator | 2,115 | 2,259 |
| work-energy-power-calculator | 2,023 | 2,155 |
| ohms-law-calculator | 2,046 | 2,182 |

## Search-focused improvements

- Reworked six page titles and meta descriptions to align with the calculator's actual primary task and common search phrasing.
- Added context-specific explanations, worked examples, common misconceptions, unit checks, limitations, practice questions and links to closely related Phademy tools.
- Connected motion and projectile motion with speed and force; connected force, momentum and work-energy; connected electrical energy with heat and unit conversion.
- Avoided claiming functionality the calculators do not implement. For example, the projectile model ignores air resistance; the SUVAT tool assumes constant acceleration; the Ohm's law page does not solve full circuit networks.

## Validation

- Six source articles within 2,000–3,000 words: PASS.
- One H1 on every calculator page: PASS.
- Duplicate IDs across calculator pages: PASS (none found).
- Duplicate H2 headings on expanded pages: PASS (none found).
- Local HTML links on calculator pages: PASS (all targets exist).
- Sitemap XML parsed and all local targets exist: PASS.
- Two consecutive repeated builds produced identical generated HTML and sitemap hashes after the initial build: PASS.
- `phademy.js`, `phademy.css` and `sw.js` compared byte-for-byte with the original uploaded ZIP: all unchanged.
- Browser interaction and mobile visual testing: NOT RUN; browser executable unavailable in this environment.

## Overall progress

- Five original long articles preserved.
- Batches 1–6 expanded 36 of 48 short articles (75%).
- 12 short articles remain.
- This is an intermediate full-source checkpoint, not the final deployment package.
