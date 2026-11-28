# Phademy Phase 2 - Foundation Batch 1

## Added
- Shared responsive Phase 2 design system (`phase2.css`).
- Shared front-end module and CBT logic (`phase2.js`).
- Learning Hub, Academic Library, CBT centre and practice pages.
- Five SSS subjects and starter general-practice question sets (5 questions per subject).
- Answer review with selected answer, correct answer, explanations and step-by-step workings where calculations are involved.
- Local guest practice history storage.
- 101 chapter reading pages generated from the supplied English (36), Biology (31) and Chemistry (34) textbooks, with subject indexes.
- Preliminary Mathematics and Physics topic maps added; full reading lessons are marked Coming Soon pending those textbooks.
- Added links to the new modules from the existing homepage without removing the calculator directory.
- Added new lesson URLs to sitemap while preserving existing canonical URLs.

## Past questions
WAEC, NECO and JAMB past-question modes and mixed practice are visibly marked Coming Soon until source papers are supplied and verified. No generated question is labelled as an official past question.

## Not included yet
- Full Math and Physics textbook lesson content (not supplied).
- Complete curriculum validation against current official syllabuses.
- Full past-question bank and exam-year metadata.
- Persistent accounts/cloud sync; guest results are stored locally in the browser.
- Full calculator UX and SEO audit; existing calculator files were preserved.

## Important validation
This is a first implementation batch. Run the existing site's browser smoke tests and test all new page flows on desktop and mobile before deployment. The generated textbook pages should receive editorial and curriculum review before being treated as a definitive syllabus.


## Search Console notes
See `PHASE2-GSC-INITIAL-AUDIT.md`. The latest export has 1,000 visible query rows, but those rows are not a complete performance total. The daily chart reports 30,658 impressions and 34 clicks for 9–26 November 2026. Indexing diagnosis remains a separate follow-up task.

## Indexing safeguards
Maths and Physics topic maps are noindex placeholders until full reading content is available. They are not submitted in the sitemap. The 101 supplied-textbook chapter pages and their subject indexes are included in the sitemap.


## Browser testing limitation
Static HTML/link validation and JavaScript syntax checks passed. Automated Chromium browser navigation was blocked by the execution environment, so an interactive visual smoke test could not be completed here. Test the module flows on the staging deployment before publishing.
