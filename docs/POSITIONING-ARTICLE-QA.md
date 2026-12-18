# Positioning article: implementation and QA

Prepared 2026-12-18 on `codex/qualified-positioning-article`, based on main `6a49a6a`. Publication authorized by Julia on 2026-12-18.

## Content and integration

- New page: `/qualified-but-not-getting-interviews.html`.
- Exact supplied H1, SEO title and meta description; self-referencing production canonical, index/follow, English Canadian Article language, Open Graph and Twitter metadata, image descriptions.
- Article and BreadcrumbList JSON-LD follow the existing article architecture. Author Julia Cher links to About and the supplied LinkedIn profile; publisher links to the homepage. No FAQ, reviews or ratings added.
- All approved narrative, headings, list items and byline retained. The standalone diagnostic URL is the requested labelled CTA button; the signature is represented in the author block. Contextual anchors do not change the approved wording. No em dashes added.
- Anonymous client case retains the confirmed three-week employment outcome after consultation, resume revision and strategy adjustment. The explicit caveat that other revisions may not produce the same outcome remains. No identifying client details were added; Julia's existing public photo is the only person pictured.
- New branded headline graphic uses existing wordmark and website font families, with the supplied navy, cream, light teal and gold palette. WebP 50,738 bytes; JPEG 86,980 bytes; both 1086 x 1448, no EXIF. Descriptive alt text and image dimensions supplied. Shared site colours/styles remain unchanged.
- Contextual outgoing links: international experience, foreign job titles, newcomer resumes, professional resume writing, Career Clarity Session, and the primary free diagnostic. All destination pages returned HTTP 200; the service fragment exists.
- Resources has one new first card (nine total); both international-experience and foreign-titles articles have one contextual backlink. Existing article content is otherwise preserved, apart from modification dates.
- XML sitemap has 25 unique URLs, preserving the original 24. Updated lastmod only for the new page, Resources and the two backlink articles. Existing `llms.txt` discovery list includes the article.
- No RSS, HTML sitemap, category archive, site search or homepage latest-articles component exists to update. Category appears in the new page, Resources card and Article schema.
- No published article duplicates this pre-interview positioning intent. The overlapping planned roadmap brief is explicitly superseded to avoid a competing future article.

## Files

Created: article HTML; `images/qualified-but-not-getting-interviews.webp`; corresponding JPEG; this QA document.

Modified: `resources.html`, `international-work-experience-canadian-resume.html`, `explain-foreign-job-titles-canadian-resume.html`, `sitemap.xml`, `llms.txt`, `docs/CONTENT-ROADMAP.md`.

## Validation

- `python scripts/check-site.py`: PASS across 26 HTML pages, including internal links/fragments, H1s, canonical/description checks, JSON-LD and sitemap destinations.
- `node --test scripts/test-service-click.cjs`: 11/11 PASS, including consent withdrawal, native navigation, duplicate prevention and contact-success safeguards.
- Local Chromium responsive/axe run: 26 pages x 375/768/1440 = 78 PASS. No WCAG A/AA or best-practice violations reported, horizontal overflow, missing images after lazy-load resolution, or page JavaScript errors. Keyboard mobile menu Enter/Escape and existing expandable FAQs passed.
- Analytics rejected and endpoints intercepted: zero tracking requests. No real forms, bookings or diagnostic assessments submitted. Existing consent/CTA analytics conventions reused without adding tracking code or extending service-click allowlists.
- Approved attachment compared against rendered text: every nonempty approved line retained, with the raw diagnostic URL represented by its button destination. Images checked for dimensions and absence of EXIF. Source reviewed for client privacy.
- New page visually reviewed at mobile and desktop; tablet checked by responsive/axe suite. Captures and test helpers remain outside the repository.
- `site.js`, `styles.css`, homepage, contact form, service packages/pricing and dedicated resume-service page unchanged against base (normalizing Git checkout line endings). Diagnostic repository untouched.
- Final diff whitespace check PASS. No package/build/lint configuration exists beyond the existing validation scripts. Ruby/Bundler/Jekyll are unavailable locally, so a GitHub Pages/Jekyll production build was not run.

## Review and release requirements

1. Publication authorized. Visible article and Resources dates, Article `datePublished`/`dateModified`, `article:published_time` and sitemap lastmod consistently use 2026-12-18, the verified Toronto publication date.
2. Generated article HTML, both optimized image files and all integration changes are included in the release commit. Build helpers and browser captures are excluded.
3. Verify GitHub Pages build, live page/images/metadata/sitemap and social preview cropping after merge. Social platforms control their image crops.
4. Physical iPhone Safari/Android testing and manual assistive-technology testing were not performed; automated Chromium/axe checks do not replace those checks or prove universal accessibility.

Business guidance consulted: BUS-001 Brand Identity Standard and MKT-003 Content Strategy & Content Pillar Standard. Strategy-first voice, accurate anonymous evidence, educational value and one primary diagnostic CTA preserved. No private operating documents or client records copied into the repository.
