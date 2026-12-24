# Articles & Publications implementation

Prepared 2026-12-24 on `codex/articles-publications`, based on production `7a7b690`. Julia approved production merge and deployment on 2026-12-24, subject to the final checks.

## Changes

- New `publications/index.html` serves the conventional GitHub Pages directory URL `/publications/`. `/publications` is expected to redirect to its trailing-slash form after deployment; canonical and discovery links use `/publications/` consistently.
- Exact supplied heading, introduction, SEO title/description and first card retained. The original external article is not reproduced.
- Reuses shared fonts, colour tokens, navigation, footer, buttons and card styling. Small scoped CSS supports a two-column publication list on desktop and one column at 768px and below. No new script, image downloads, framework or dependency.
- Card identifies Julia Cher as author and ResumeQuick as publisher, with visible and machine-readable December 23, 2026 publication date. The original link opens in a new tab with `noopener noreferrer` and an accessible new-tab announcement.
- Subtle contextual links point to the existing resume-writing page, Career Clarity services section and About Julia.
- About Julia has an Articles & Publications section/link. Resources has a short discovery link above existing articles. Main navigation, homepage and conversion CTAs unchanged.
- XML sitemap preserves all 25 existing URLs and adds the collection (26 unique URLs). Only About, Resources and the collection receive December 24, 2026 lastmod values.
- CollectionPage, Person, ItemList and BreadcrumbList JSON-LD identify the local collection and Julia's verified author profile links. The referenced external Article uses its external URL/mainEntityOfPage and explicitly names ResumeQuick as its original publisher. Social metadata uses the existing brand image. No review/rating/FAQ schema added.
- `scripts/check-site.py` now discovers nested publications HTML and checks collection relationships, list count/order, external publication attribution, original-link security, visible/schema date agreement and discovery links.

## Verification

- Original ResumeQuick URL returned HTTP 200. Its public title, Julia Cher byline and December 23 date matched the supplied information (checked 2026-12-24). Existing resume-writing, services and diagnostic destinations returned HTTP 200; Career Clarity fragment validated in source.
- `python scripts/check-site.py`: PASS across 27 pages, all local links/fragments, metadata, H1s, JSON-LD and sitemap destinations, plus new collection checks.
- `node --test scripts/test-service-click.cjs`: 11/11 PASS, including consent, service navigation and contact-success safeguards.
- Local Chromium/axe: 81 checks (27 pages at 375, 768 and 1440 pixels), zero detected WCAG A/AA or best-practice violations, overflow, missing images or JavaScript errors. Mobile menu Enter/Escape and expandable FAQ keyboard checks passed. Zero analytics requests with rejected consent; no real forms, bookings or diagnostic assessments submitted.
- New collection desktop/mobile screenshots visually reviewed. Captures and local build/browser helpers remain outside the repository.
- Existing `site.js`, `styles.css`, contact form, service pages, homepage and diagnostic integration source unchanged. No tracking or analytics allowlist changes.
- No project package/build/lint configuration or Ruby/Bundler/Jekyll executable is available locally. Static validation and local serving passed; the real GitHub Pages/Jekyll build and production URL redirect must be checked after publication approval.
- Physical iPhone Safari/Android and manual screen-reader testing not performed. Automated checks do not establish universal accessibility.

## Adding future publications

Add another `<li><article>` to the publication list, newest publication first, following the same title/byline/publisher/date/summary/original-link pattern. Add the corresponding ItemList entry with its real publisher and original URL; update sequential positions and numberOfItems. Keep visible and schema publication dates identical. Update only the collection sitemap lastmod when its content changes and run `python scripts/check-site.py`. No new page or JavaScript is needed for another card. First-party full articles remain in Resources; this page lists externally published work without copying it.

## Remaining release work

Final pre-deployment review: latest main remains `7a7b6908aef29662b2d077860f0d5311949dfd9f`, identical to the feature base; no intervening production changes or conflicts. Only the six intended feature/documentation/test files are included. Shared CSS, analytics, contact forms, services, homepage and diagnostic remain unchanged. No sensitive values or unrelated local files are included. Remote rollback branch `codex/rollback-before-publications-2026-12-24` preserves that production commit. To roll back this feature, revert its merge commit on main and allow the existing Pages workflow to redeploy; do not reset over subsequent work.

After merge, verify the existing main-branch GitHub Pages workflow, `/publications` to `/publications/` redirect, live metadata/schema/sitemap, About/Resources discovery links and mobile layout. No Search Console indexing request has been submitted.
