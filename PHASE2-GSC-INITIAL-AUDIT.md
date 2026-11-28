# Phademy Search Console export - initial review

Export file: `phademy.com-Performance-on-Search-2026-11-28.zip`
Selected Search Console filter: Web search; Last 3 months.
Daily chart rows present: 9–26 November 2026 (18 rows).

## Chart-level observations
- 30,658 impressions and 34 clicks across the supplied daily chart rows.
- Aggregate CTR calculated from those totals: approximately 0.11%.
- Impression-weighted average position calculated from the daily rows: approximately 11.61.
- These chart totals differ from the earlier seven-day baseline (4.39K impressions, 13 clicks, 0.3% CTR, position 14.2); the periods are not directly comparable.

## Page opportunities
Highest-impression URLs in the supplied Pages export include:
- `basic-calculator.html`: 12,723 impressions, 1 click, reported CTR 0.01%, position 9.07.
- `speed-distance-time-calculator.html`: 3,556 impressions, 1 click, CTR 0.03%, position 15.18.
- `inequality-calculator.html`: 1,362 impressions, 0 clicks, position 11.08.
- `ohms-law-calculator.html`: 1,148 impressions, 0 clicks, position 12.66.
- `sequence-calculator.html`: 878 impressions, 1 click, position 9.83.
- `discount-calculator.html`: 848 impressions, 0 clicks, position 10.14.

These are priority candidates for search-intent review, title/description testing, and checking whether the visible tool satisfies the query. Impressions and positions do not guarantee clicks or revenue.

## Query export limitation
`Queries.csv` contains 1,000 unique query rows, but those rows sum to 2,799 impressions and zero clicks. This does not reconcile with the daily chart (30,658 impressions and 34 clicks) or the Pages/Countries/Devices exports. Query rows should therefore be treated as a partial visible query sample, not as the full Search Console totals. Search Console may omit anonymised/low-volume queries and exports may be limited by dimension or row availability. Do not infer that Phademy received zero query-attributed clicks from this file.

No query containing `Phademy` or `Progress Hub` appears in the exported 1,000 rows. That is a useful signal to investigate, not proof that Google has no brand recognition.

## Indexing note
The user reports that a `site:phademy.com` search currently shows only the homepage. A `site:` query is not a complete or authoritative index-coverage report. The next audit should use Search Console Page indexing, URL Inspection for representative URLs, sitemap status, canonical selection, robots/noindex checks, internal-link discovery and server response checks. This work is intentionally deferred as requested; this batch does not claim to fix indexing.

## Priorities for later SEO batch
1. Review title and meta description for high-impression pages, starting with Basic Calculator and Speed Distance Time Calculator.
2. Inspect query-to-page mapping and on-page intent match for those URLs.
3. Export Search Console Page indexing and URL Inspection data to diagnose the reported indexing gap.
4. Check sitemap processing and ensure only canonical, useful, indexable pages are submitted.
5. Build internal links from subject lessons to relevant calculators and from calculator articles to relevant lessons.
6. Track changes over comparable date windows; do not judge a change from a few days of data.
