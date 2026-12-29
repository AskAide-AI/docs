---
title: "Deployment Guide"
description: "How the frontend ships: the production build, environment variables, hosting, the GitHub Actions pipeline, and release checklists."
sidebar_position: 230
---

# Deployment Guide

> How to build and deploy the AskAideAI frontend application.
> Last Updated: December 6, 2026

---

## Build for Production

```bash
# Create production build
npm run build

# Build output is in dist/ directory
```

### Build Output
```
dist/
├── assets/
│   ├── react-vendor-[hash].js   # React + React DOM + React Router
│   ├── redux-vendor-[hash].js   # Redux Toolkit + react-redux
│   ├── ui-vendor-[hash].js      # lucide-react + headlessui
│   ├── index-[hash].js          # Main app bundle
│   ├── index-[hash].css         # Compiled CSS
│   └── [Page]-[hash].js         # Lazy-loaded route chunks
├── index.html                   # Prerendered: /
├── for-schools/index.html       # Prerendered: /for-schools/
├── about/index.html             # Prerendered: /about/ (also /pricing/, /how-it-works/)
├── try/index.html               # Prerendered: /try/
├── blog/<slug>/index.html       # Prerendered: each blog post
├── class/.../index.html         # Prerendered: class hubs, subjects, chapters
├── cbse-previous-year-question-papers/.../index.html  # Prerendered: previous-year paper pages
├── papers/*.pdf                 # 238 hosted CBSE papers, marking schemes and sample papers (about 265 MB)
├── chapter-content/*.json       # One file of questions per chapter (sharded at build time)
├── fonts/*.woff2                # Self-hosted fonts (preloaded by index.html)
├── favicon.ico, favicon.svg, apple-touch-icon.png, icons/
├── sw.js                        # PWA service worker (also loads push-sw.js for phone alerts)
├── 404.html                     # App shell + noindex, served with status 404
├── llms.txt                     # Site summary for AI assistants
└── sitemap.xml / robots.txt / _redirects / _headers
```

> **Build steps:** `npm run build` runs `npm run sitemap` (writes `public/sitemap.xml` and `public/_redirects`), `scripts/shard-chapter-content.mjs` (one JSON file per chapter), `vite build`, then `scripts/write-app-shell.mjs` (`404.html` and the Board Sprint app shell) and `scripts/write-llms-txt.mjs` (`llms.txt`).

> **Prerendering:** `vite-prerender-plugin` runs after the JS build and outputs real HTML for each public route, including the class, subject, chapter, past-paper, sample-paper, syllabus and date-sheet pages. Googlebot and other crawlers receive fully rendered HTML on first byte without needing to execute JavaScript.

---

## Environment Variables

Only `VITE_*` values reach the browser bundle. Set them in the build environment, not in committed files.

| Variable | Needed | Purpose |
|----------|--------|---------|
| `VITE_API_URL` | Required | Backend base URL, for example `http://localhost:4000/api/v1` in development |
| `VITE_SITE_URL` | Required | Public site address, used for canonical URLs, the sitemap and structured data |
| `VITE_CONTACT_EMAIL` | Optional | Overrides the public support address shown on public pages and in structured data |
| `VITE_GOOGLE_CLIENT_ID` | Optional locally, required for the production deploy | Without it the Google sign-in button silently disappears |
| `VITE_CLARITY_PROJECT_ID` | Optional | Turns on Microsoft Clarity session analytics |
| `VITE_AUTH_COOKIES` | Optional (default off) | `true` keeps sign-in tokens in the backend's httpOnly cookies. Turn it on only once the API is served from the app's own site |
| `VITE_BUDDY_ENABLED` | Optional | `false` turns the Pixel Buddy mascot off everywhere |
| `VITE_BOARD_SPRINT_ON_SALE` | Optional (default off) | `true` shows the Board Sprint buy card. The deploy passes it to the build step only, because tests assume it is off |
| `VITE_ADSENSE_SLOT_INLIST`, `_AFTERLIST`, `_TOP` | Optional | AdSense ad unit ids; an unset slot shows nothing |
| `VITE_CONTACT_PHONE` | Optional | Adds a telephone to the structured data |

### Development (.env or .env.local)
```env
VITE_API_URL=http://localhost:4000/api/v1
```

> **Fallbacks:** the PWA API-cache pattern in `vite.config.ts` and the chapter-content script fall back to the production backend when `VITE_API_URL` is unset, but the app's own API client has no fallback: calls would go to the page's own address and fail. Always set `VITE_API_URL`.

> **Phone alerts:** the frontend needs no extra setting for them. It asks the backend for the push key (`GET /notifications/push/key`), so alerts work once the backend has its web push settings. They work only on the production build served over HTTPS, because the service worker is off in `npm run dev`.

---

## Hosting: Cloudflare Pages

Production is served from **Cloudflare Pages** (since 2026-12-02; it ran on Render before, until the hosted previous-year PDFs used up Render's bandwidth quota). Pages has no bandwidth limit, and the generated `public/_redirects` works there. The Pages project is a **Direct Upload** project: Cloudflare does not watch git, so the GitHub Actions workflow below is what puts a build live.

### The deploy workflow (`.github/workflows/deploy.yml`)

It runs:
- on every push to `main`,
- when the weekly **Refresh chapter content** workflow finishes successfully (a push made with the workflow token never starts other workflows, so the deploy waits for it explicitly),
- on demand from the Actions tab (**Deploy** → **Run workflow**).

It has three jobs:
1. **test**: the test suite in three parallel parts.
2. **build** (runs alongside the tests): stops with an error if `VITE_API_URL`, `VITE_GOOGLE_CLIENT_ID`, `VITE_SITE_URL` or a Cloudflare setting is missing, then `npm ci` and `npm run build`, and keeps `dist/` as a short-lived artifact.
3. **deploy**: runs only when every test part and the build passed, and uploads that artifact with `wrangler pages deploy`.

A red **Deploy** run means the site stayed on the last good build. Runs are serialised (one at a time; a newer push cancels an older run in progress).

**Where the settings live:** the `VITE_*` build values and the Cloudflare account id are GitHub repository *variables* (they end up in the public bundle anyway); the one secret is the Cloudflare API token with Pages edit permission. Change a build value in the repository's Actions variables, not in `.env.local`.

**Manual deploy** (when Actions is unavailable): build locally with the production variables set, then upload `dist/`:
```bash
npm run build
npx wrangler pages deploy dist --project-name askaide --branch main
```

### Other static hosts

Any static host works: the output is plain files. Build with `npm run build`, publish `dist/`, set the `VITE_*` values in that host's settings, and add the single-page-app fallback described below. A host that ignores `_redirects` (Render did) will not 301 slash-less URLs, which is why `index.html` also redirects them in the browser.

---

## Manual Deployment

### Preview Production Build
```bash
# Build
npm run build

# Preview locally
npm run preview
```

### Deploy to Static Hosting
```bash
# Build
npm run build

# Upload dist/ folder to your hosting provider
# (AWS S3, Google Cloud Storage, any static host)
```

---

## CI/CD

Two GitHub Actions workflows besides the deploy:

| Workflow | When | What it does |
|----------|------|--------------|
| `ci.yml` (CI) | Every push and pull request to `main`, and Mondays 09:00 IST | `npm ci` and lint; on pull requests, the Monday run and manual runs also `npm test` and `npm run build` (on a push to `main`, Deploy runs those). A placeholder `VITE_GOOGLE_CLIENT_ID` is written because a login test clicks the Google button |
| `refresh-chapter-content.yml` | Mondays 09:30 IST, and on demand | Pulls each chapter's questions from the live backend (`npm run content`), regenerates the sitemap and, only if a chapter's question count changed, commits the snapshot to `main`. The deploy workflow then publishes it |
| `deploy.yml` (Deploy) | See above | Test and build in parallel, then upload to Cloudflare Pages |

Because the weekly job commits to `main`, run `git pull --rebase` before pushing local work. There are no pre-commit hooks; run `npm run lint` and `npm test` before pushing, and treat a red CI run on `main` as something to fix.

---

## Post-Deployment Checklist

- [ ] Verify homepage loads correctly
- [ ] Test login/signup flow
- [ ] Check API connectivity
- [ ] Test all main user flows
- [ ] Verify environment variables are loaded
- [ ] Check browser console for errors
- [ ] Run Lighthouse performance audit
- [ ] Test on mobile devices

---

## SPA Routing Configuration

For single-page apps, configure your server to redirect all routes to `index.html`:

### Vercel (`vercel.json`), if you host there
```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

### Netlify (`_redirects`)
```
/*  /index.html  200
```

On Cloudflare Pages, rewrite to `/` instead: a rewrite to `/index.html` is answered with a redirect to `/`.

AskAide itself no longer uses a catch-all, because it answered every mistyped URL with a `200` copy of the homepage. The generated `public/_redirects` (written by `npm run sitemap`) 301s each slash-less prerendered path to its slash form and rewrites only the client-rendered app routes to `/` (the list is in `scripts/lib/app-routes.mjs`; a test fails if a new route in `App.jsx` is neither prerendered nor listed). Every other unknown URL gets `404.html` with status 404. `public/_headers` adds `X-Robots-Tag: noindex` for sign-in and private link pages, HSTS, and long caching for hashed assets and fonts. Don't edit `_redirects` by hand.

---

## Rollback Procedure

### Cloudflare Pages
1. Open the Pages project's **Deployments** tab.
2. Find the previous good deployment and roll production back to it.
3. Then fix `main` and let the next push deploy again (a rollback does not stop the next push from replacing it).

### Through git
```bash
# Revert to previous commit; the push starts a new deploy
git revert HEAD
git push origin main
```

---

## Monitoring

### Error Tracking (Optional)
Add Sentry for error monitoring:

```bash
npm install @sentry/react
```

```jsx
// main.jsx
import * as Sentry from '@sentry/react';

Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN,
  environment: import.meta.env.MODE,
});
```

### Analytics
The app uses Microsoft Clarity for session analytics when `VITE_CLARITY_PROJECT_ID` is set. Sessions are tied to the account id only (never a name or email), and the app sends named events for funnel steps and for failures (`fail_<area>_<kind>`). Nothing else is needed at deploy time.

---

## Troubleshooting

### Build Fails
- Check the Node.js version matches CI (22)
- Verify all dependencies are in package.json
- Check environment variables are set
- Review build logs for specific errors

### 404 on Route Refresh
- On AskAide's own site, a new client-rendered route needs its first path segment in `scripts/lib/app-routes.mjs`
- On another static host, configure SPA redirects (see above)

### API Errors in Production
- Verify `VITE_API_URL` is set correctly
- Check CORS configuration on backend
- Verify SSL certificates

### Environment Variables Not Working
- Variables must start with `VITE_`
- Restart deployment after adding variables
- Check spelling and casing

---

*Document maintained by AskAideAI Development Team*
