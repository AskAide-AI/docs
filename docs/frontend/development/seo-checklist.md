---
title: "SEO & GEO Checklist - AskAideAI"
description: "The SEO and GEO checklist for the public site: infrastructure in place, page-level status, technical SEO, and India-focused geographic SEO."
sidebar_position: 200
---

# SEO & GEO Checklist - AskAideAI

> Tracking SEO (Search Engine Optimization) and GEO (Generative Engine Optimization) implementation status.
> Last Updated: December 6, 2026

---

## SEO Infrastructure ✅

| Component | Status | Location |
|-----------|--------|----------|
| react-helmet-async | ✅ Installed | `package.json` |
| HelmetProvider | ✅ Configured | `src/main.jsx` |
| SEO Config | ✅ Created | `src/seo.config.js` |
| SEO Components | ✅ Created | `src/components/seo/` |
| Static Prerendering | ✅ Active | `src/prerender.jsx` + `vite.config.ts` |

### Prerendered Pages (build-time HTML)
`npm run build` outputs fully prerendered HTML for the public routes (`src/prerender_routes.js`; the sitemap listed 561 URLs on 28 December 2026). Googlebot receives real HTML on first byte — no JS rendering delay.

| Group | Routes |
|-------|--------|
| Marketing and company pages | `/`, `/try`, `/for-schools`, `/free-paper-generator`, `/signup`, `/blog`, `/feedback`, `/privacy-policy`, `/terms-of-service`, `/about`, `/pricing`, `/how-it-works`, `/trust` |
| Blog posts | 11 `/blog/<slug>` pages |
| Curriculum | In the sitemap: 7 class hubs, 39 subject pages, 411 chapter pages (from `src/data/curriculum.static.js`; Class 6 to 12 including Commerce, Class 12 Computer Science and English, and the Class 9 English Moments reader) |
| CBSE previous-year papers | 23 pages: the index, 2 class pages and 20 subject pages under `/cbse-previous-year-question-papers/` (from `src/data/pyq.static.js`) |

Public URLs end in a trailing slash. `public/_redirects` 301s the slash-less form, and an inline script in `index.html` does the same in the browser before the app loads.

### SEO Components Available

| Component | Purpose | Usage |
|-----------|---------|-------|
| `SEOHead` | Page meta tags | Import and add to any page |
| `OrganizationSchema` | Company JSON-LD | Homepage only |
| `FAQSchema` | FAQ rich snippets | Pages with FAQ sections |
| `BreadcrumbSchema` | Breadcrumb rich results | Multi-level pages, About, Pricing, How it works |
| `ContactInfo` | NAP-consistent contact | Footer, contact page |

---

## Page-Level SEO Status

| Page | SEOHead | Canonical `path=` | Schema | Keywords | Prerendered | Status |
|------|---------|-------------------|--------|----------|-------------|--------|
| `/` (Landing) | ✅ | ✅ `/` | ✅ Org + FAQ | ✅ | ✅ | Done |
| `/for-schools` | ✅ | ✅ `/for-schools` | — | ✅ | ✅ | Done |
| `/free-paper-generator` | ✅ | ✅ `/free-paper-generator` | — | ✅ | ✅ | Done |
| `/try` | ✅ | ✅ `/try` | — | ✅ | ✅ | Done |
| `/blog` | ✅ | ✅ `/blog` | — | — | ✅ | Done |
| `/about` | ✅ | ✅ `/about/` | ✅ Org + Breadcrumb | — | ✅ | Done |
| `/pricing` | ✅ | ✅ `/pricing/` | ✅ FAQ + Breadcrumb | — | ✅ | Done |
| `/how-it-works` | ✅ | ✅ `/how-it-works/` | ✅ FAQ + Breadcrumb | — | ✅ | Done |
| `/blog/:slug` | ✅ | ✅ dynamic | ✅ Article | — | ✅ | Done |
| `/class/:id` | ✅ | ✅ dynamic | — | ✅ | ✅ | Done |
| `/class/:id/subject/:id` | ✅ | ✅ dynamic | — | ✅ | ✅ | Done |
| `/class/:id/subject/:id/chapter/:id` | ✅ (`noindex, follow` until the chapter has snapshot questions) | ✅ dynamic | — | ✅ | ✅ | Done. The chapter's questions come straight after the hero; the feature cards follow under their own heading |
| `/cbse-previous-year-question-papers/` and its class and subject pages | ✅ | ✅ dynamic | — | ✅ | ✅ | Done (December 2026 added marking schemes to the descriptions) |
| `/trust` | ✅ | ✅ `/trust` | — | — | ✅ | Done |
| `/cbse-sample-papers/`, `/cbse-syllabus/`, `/cbse-date-sheet/` | ✅ | ✅ dynamic | — | ✅ | ✅ | Done (December 2026) |
| `/board-sprint/` and free papers | ✅ (paid papers and pay links `noindex`) | ✅ dynamic | — | — | ✅ | Done (December 2026) |
| `/contact`, `/editorial-policy`, `/updates`, `/delete-account` | ✅ | ✅ | — | — | ✅ | Done (December 2026) |
| `/signup` | ✅ noindex (header) | ✅ `/signup` | — | ✅ | ✅ | Done |
| `/login` | ✅ noindex | — | — | — | — | Done |
| `/privacy-policy` | ✅ | ✅ `/privacy-policy` | — | — | ✅ | Done |
| `/terms-of-service` | ✅ | ✅ `/terms-of-service` | — | — | ✅ | Done |
| `/feedback` | ✅ | ✅ `/feedback` | — | — | ✅ | Done |
| `/c/:code`, `/join/:code` | ✅ noindex | ✅ dynamic | — | — | — | Shared via WhatsApp, not indexed |
| Signed-in pages (`/dashboard`, `/study`, …) | ✅ tab title + noindex | — | — | — | N/A | Protected |

> **Canonical URL bug fixed (April 2026):** `TryNow`, `PublicPaperGenerator`, and `SeoSubjectPage` were missing the `path=` prop on `SEOHead`, causing all three to emit `https://askaide.in/` as their canonical. This has been corrected.

---

## Technical SEO Status

| Item | Status | File |
|------|--------|------|
| robots.txt | ✅ Disallows app paths; names AI search and assistant crawlers | `public/robots.txt` |
| llms.txt | ✅ Written at build time | `scripts/write-llms-txt.mjs` |
| Real 404s | ✅ Unknown URLs return status 404 | `scripts/write-app-shell.mjs`, `public/_redirects` |
| Response headers | ✅ `noindex` for sign-in and private links, HSTS, asset and font caching | `public/_headers` |
| sitemap.xml | ✅ 561 URLs (chapters without snapshot questions are left out; `lastmod` only where known) | `public/sitemap.xml` |
| Trailing-slash redirects | ✅ | `public/_redirects` (generated), `index.html` |
| Legacy chapter URLs | ✅ Redirect to the current chapter slug | `SeoChapterPage.jsx` |
| Favicon and PWA icons | ✅ Real files (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icons/`) | `public/`, `scripts/generate-icons.mjs` |
| index.html SEO | ✅ | `index.html` |
| Canonical URLs | ✅ All pages | Via `SEOHead path=` prop |
| Open Graph | ✅ | Via SEOHead |
| Twitter Cards | ✅ | Via SEOHead |
| Static Prerendering | ✅ Public routes | `vite-prerender-plugin` |
| OG Image | ✅ | `public/og-image.png` |

### Sitemap URLs (561 total, 28 December 2026)
Marketing, company and blog pages, class hubs and subjects, **411 chapter pages** (chapters with no snapshot questions stay `noindex`), previous-year paper, sample paper, syllabus and date sheet pages, and the Board Sprint landing and free papers. The sitemap reads the curriculum from `src/data/curriculum.static.js`, so a new chapter is covered automatically. Regenerated by `npm run sitemap` (run first by `npm run build`).

### Weekly chapter refresh
A chapter page is only indexed once its questions are in the build-time snapshot (`src/data/chapter-content.generated.js`). The GitHub Actions job `refresh-chapter-content.yml` runs on Mondays (and on demand): it pulls each chapter's questions from the live backend (`npm run content`), regenerates the sitemap and redirects, and commits them to `main` **only if a chapter's question count changed**. A failed request keeps a chapter's previous entry, so a backend hiccup cannot empty pages and drop them from the sitemap. The deploy workflow runs when the refresh finishes, so newly covered chapters go live without a manual step. The count of indexable chapter pages grew from 101 to 115 and then 148 on 19 November 2026, and was 367 by 6 December.

### Chapter page content order
Search and AI-answer visitors open a chapter page for its questions, so the questions come right after the hero (about 1,000 px down on a 360 px phone instead of nearly 2,000). The three generic feature cards follow under their own heading, and the closing call-to-action is an `h3`, so headings no longer skip a level. URLs, meta tags and structured data are unchanged.

---

## Geographic SEO (India)

| Element | Implementation | Status |
|---------|---------------|--------|
| `lang="en-IN"` | index.html | ✅ |
| geo.region | IN | ✅ |
| geo.placename | India | ✅ |
| addressCountry | IN (in schemas) | ✅ |
| Keywords | CBSE, NCERT, Class 6–12 | ✅ |

---

## GEO (Generative Engine Optimization) Best Practices

### Content Structure for AI Citation
- [x] FAQ section on landing page (AI cites Q&A format)
- [x] Clear headings (h1, h2, h3 hierarchy)
- [x] Direct answers at start of sections
- [ ] Add statistics with sources (future)
- [ ] Add author/expert credentials (future)

### Content Freshness Signals
- [ ] Add "Last Updated" dates to key pages
- [ ] Include year in titles ("2026 Guide")
- [ ] Update testimonials with recent dates

### Authority Signals
- [x] Organization schema with contact info
- [ ] Add team/about page with credentials
- [ ] Add customer logo/testimonial section with specifics

---

## Adding SEO to New Pages

```jsx
import SEOHead from '../seo/SEOHead';

export default function NewPage() {
  return (
    <>
      <SEOHead
        title="Page Title | AskAideAI"
        description="150-160 char description with keywords."
        path="/your-path"
        keywords="keyword1, keyword2"
      />
      {/* Page content */}
    </>
  );
}
```

---

## Verification Commands

```bash
# Build and check for errors
npm run build

# Test the built site locally (the dev server does not prerender)
npm run preview
# Open the printed URL, then View Page Source to verify meta tags
```

## External Tools
- [Google Rich Results Test](https://search.google.com/test/rich-results)
- [Google Search Console](https://search.google.com/search-console)
- Lighthouse SEO audit (built into Chrome DevTools)
