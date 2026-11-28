PHADEMY V1.1 (compact design)

Folder layout:
- index.html + one .html file per calculator
- source/ (design + logic master copies, used by Claude to rebuild pages; not needed on the live site)
- sitemap.xml, robots.txt -> for Google

Before going live:
1. Choose your domain, then replace www.phademy.com in every file (ask Claude to do it for you).
2. Upload this folder to a GitHub repository.
3. Connect the repository to Netlify (or Cloudflare Pages). Publish directory: root. No build command.
4. Add the custom domain and enable HTTPS.
5. Submit sitemap.xml in Google Search Console.

GPA/CGPA use a 5.0 scale: A=5, B=4, C=3, D=2, E=1, F=0.
Policy: no interest-based calculators (loans, mortgages, compound interest, etc.).

V1.3 FEATURES
- Instant results (no button), copy result, share link with numbers prefilled
- "How it's calculated" + worked example on every calculator
- Currency picker (saved on the visitor's device), dark mode, working Tools menu with search
- Empty ad slots (data-slot="below-tool" and "content") ready for AdSense
- Analytics: open source/app.js and put your Google Analytics ID in GA_ID (ask Claude to do this for you)

V1.4 (Part 1: Mathematics)
- New: Algebra Solver, Linear Equation, Quadratic Equation, Simultaneous Equations, Change the Subject, plus the Mathematics page (mathematics.html)
- Copy and Share are icons inside the result box. Share offers image, PDF, link and text
- source/math.js = algebra engine, source/solvers.js = screens, graphs and sharing

V1.5
- Fixed: the "solve for / subject" dropdown no longer types letters into the equation box
- Answers are typeset like a textbook (stacked fractions, square roots, boxed answer)
- "Show workings" button hides/shows the step-by-step; 2-equation systems use the multiply-and-subtract method

V1.6 (Part 2)
- New tools: Area, Volume, Slope, Calorie, Statistics, Permutation & Combination, Sequence, Logarithm, Exponent, Surd, Matrix, Inequality, Word Problem Solver
- source/tools2.js holds these tools; to add a tool, ask Claude

V1.7 (Part 3: Physics)
- New: 13 physics tools + Physics page (physics.html); dark mode now applies instantly on every page; contact email added
- source/physics.js holds the physics tools

V1.8 (Part 4)
- Pages now load shared files from the assets folder (much faster). To test on your computer, keep the whole folder together.
- New: install as an app (works after the site is on https), works offline for visited pages, favourites and recently used tools, report-a-mistake button
- See GO-LIVE-GUIDE.md for the launch steps

V1.9
- Google Analytics switched on (ID is set in source build). Privacy and Terms pages are now complete. Homepage badge shows the real tool count.

V2.0
- New: Basic Calculator and Scientific Calculator, Popular row on the homepage, cookie banner (Analytics consent), installed-app tracking, 404 page, Privacy page updated

V3.0 - Renamed to Phademy. Domain www.phademy.com in sitemap/canonicals. Offline caching removed (app install kept). Social preview tags and breadcrumbs added.

V3.1 - Homepage now lists every tool in its HTML (easier for Google to find them). Footer links to the Mathematics and Physics pages.

V3.2 - New logo (blue P with graduation cap) in every page header, app icons, share image header and social preview image.


## v3.3 article layer (long articles + SEO titles/descriptions)
Every calculator page now gets its long educational article, SEO title, meta description,
social tags and "Related tools" cards from TWO places in `source/`:
- `source/articles/<calculator>.html`  – the article text for each calculator
- `source/seo_meta.json`                – title, description and related tools for each calculator
`source/apply_articles.py` applies them as the LAST step of `python3 source/build2.py`.

To change an article or title: edit those files, then run `python3 source/build2.py` from the
project folder (the folder that contains index.html and `source/`) and upload the rebuilt pages.
Do NOT edit the calculator .html pages by hand: the next rebuild would overwrite your edit.
Extra CSS for the articles is `source/part6.css` (added automatically to phademy.css).
Running build2.py twice gives the same site (checked), so it is safe to repeat.

V2 THEME (teal / orange / black / yellow)
- New look added as a block at the very end of phademy.css (also saved on its own as source/theme-v2.css).
- The page files at the top level are the final, current version. Do not re-run the old build scripts in source/, they would remove the new look.
- Light/dark colours are the variables at the top of that block (--teal, --accent, --key, --util, --yellow, --red).
- Fonts: Lato loads from Google Fonts (link in each page head).


V3.4 - Search snippet and clarity update (17 November 2026)
- Rewrote all 53 calculator meta descriptions to match the calculator's actual inputs, outputs and limitations.
- Shortened long SEO titles and kept each calculator title and description unique.
- Updated homepage, subject hub and calculator-card descriptions for consistent wording.
- Refreshed Open Graph descriptions, the shared page note and sitemap lastmod dates.
- Updated the browser bundle cache key. Calculator logic and layouts were not intentionally changed.
