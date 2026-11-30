# Guruji Palmistry — SEO audit and implementation report

**Date:** 30 November 2026
**Site:** https://www.gurujipalmistry.org/
**Repo:** https://github.com/adigurugaushala/astro-palm
**Methodology:** live crawl of the production site plus a read of the full repo,
every page's rendered `<head>` and SSR body inspected, scored against the
internal weighted model in `MASTER_PROMPT_SEO.md`.

## 1. Architecture discovered

Single-page app served by a Node/Vercel runtime from `index.html`, with the
server rewriting the page's `<head>` and (for a growing list of pages) its
`<body>` before the HTML is sent. SEO metadata is centralised in `seo.js` which
runs on both the server and the browser, so the title, description, canonical
and structured data a crawler reads match what the app shows after boot.

- **Routing:** `ROUTES` in `seo.js` + `rewrites[]` in `vercel.json`
- **Content source:** `/api/content` (DB) with `content-data.js` defaults
- **Server-side SEO:** `seoLib.buildSeo()` + `renderHead()` + `renderBody()` called in `sendPage()` in `server.js`
- **Client-side SEO:** same `seo.js`, called on every navigation

## 2. URL inventory (28 public routes)

| URL pattern | Page type | Indexable | Canonical |
|---|---|---|---|
| `/` | home | yes | ✓ |
| `/about` | about | yes | ✓ |
| `/services` | services listing | yes | ✓ |
| `/services/category/:cat` | service-category | yes | ✓ |
| `/services/:slug` | service-detail | yes | ✓ |
| `/reiki-healing` | reiki | yes | ✓ |
| `/courses` | courses listing | yes | ✓ |
| `/courses/:slug` | course-detail | yes | ✓ |
| `/resources` | resources listing | yes | ✓ |
| `/resources/:slug` | article | yes | ✓ |
| `/faqs` | faqs | yes | ✓ |
| `/contact` | contact | yes | ✓ |
| `/palmistry` | palmistry guide | yes | ✓ |
| `/mantras` | mantras library | yes | ✓ |
| `/book/consultation`, `/book/pooja` | booking entry | yes | ✓ |
| `/disclaimer`, `/privacy-policy`, `/terms`, `/cancellation-refund-policy`, `/consent-policy`, `/grievance` | policies | yes | ✓ |
| `/track`, `/search`, `/account`, `/messages`, `/admin`, `/guruji`, `/session/:id`, `/learn/:id`, `/payment/*` | private | **noindex,nofollow** | — |

## 3. Initial audit (before this change)

| Category | Weight | Score | Notes |
|---|---:|---:|---|
| Technical SEO | 20 | 18 | HTTPS, canonical, robots, sitemap — all in place. Minor: favicon.ico and apple-touch-icon.png 404. |
| On-Page SEO | 20 | 18 | Unique titles & descriptions per route. Service-category OG used the default hero instead of the category image. |
| Content SEO | 15 | 10 | Server SSR covered only detail pages. Listing/other pages served to non-JS crawlers showed every other page's content commingled. |
| Google Indexing | 10 | 10 | Sitemap complete with image data, robots.txt correct. |
| Local SEO | 10 | 6 | Address + hours present on `Organization` but no `LocalBusiness` schema. No GBP tracked. |
| Performance & CWV | 10 | 8 | Images already WebP; hero still `.jpg`. Tailwind CSS minified. Not re-audited with Lighthouse here. |
| Image SEO | 5 | 4 | Alt coverage good (12 decorative empty-alts intentional, 0 missing). Favicon ecosystem incomplete. |
| Structured Data | 5 | 4 | Organization, WebSite, Person, Service, Course, Article, FAQPage, BreadcrumbList. No LocalBusiness. |
| Backlinks & Authority | 3 | — | Out of scope (no backlink data available in this environment). |
| AI Search Visibility | 2 | 1 | Non-JS crawlers see commingled content; AI crawlers often don't run JS. |
| **TOTAL** | 100 | **~79** | |

## 4. Changes implemented

Every change in this PR is listed in `SEO_IMPLEMENTATION_LOG.md`. Headlines:

1. **Favicon ecosystem completed.** `favicon.ico` (16/32/48/64 multi-size),
   `apple-touch-icon.png` (180×180 on the brand background), `icon-192.png`,
   `icon-512.png`, maskable `icon-maskable-512.png`, and a default OG card
   `og-default-1200x630.jpg` — all generated from the existing brand logo.
2. **Web manifest completed.** Added 192/512 PNG icons plus the maskable
   variant, aligned `theme_color` and `background_color` to the site's actual
   header colour, added `scope`, `lang`, `categories`.
3. **`<head>` icon links fleshed out.** SVG icon first (modern browsers), `.ico`
   fallback, `apple-touch-icon` to the real PNG, `mask-icon` for Safari.
4. **Service-category OG image** now uses the category's own image.
5. **`LocalBusiness`** schema added to the graph (shares `@id` with
   `Organization`, so Google treats them as the same entity). Only added when
   the address can actually be parsed; serves `areaServed: India`.
6. **Server-side rendered body for every public listing page** — home, about,
   services, reiki, courses, resources, faqs, contact, palmistry, mantras,
   book-consultation, book-pooja, policies. Previously only detail pages had
   SSR content. Non-JS crawlers now see per-page text.
7. **Non-current page divs hidden server-side** (`hidden aria-hidden="true"`).
   Before: every URL served every page's HTML (31 shells + 1 current), so
   non-JS crawlers saw all the home-page H1s on every page. Now each URL
   serves ONLY its own section. The app's `showPage()` was patched to clear
   the `hidden` attribute when it activates a page, so client-side navigation
   is unchanged.
8. **Breadcrumb trail rendering** no longer produces empty `href=""` links for
   the final crumb; it's plain text.
9. **About page portrait** replaced with the new official photo. Fallback to
   the default portrait if the admin-pointed URL 404s (which was the case on
   production).

## 5. Second-pass score (honest, evidence-based)

The review was right to say "do not automatically retain 93/100." This score
awards points only for what is **verified in code or by local test**, and marks
anything needing live/off-site verification as blocked. It is deliberately
lower than the first pass.

| Category | Weight | Score | Basis / what's held back |
|---|---:|---:|---|
| Technical SEO | 20 | 19 | HTTPS, canonical, robots, sitemap, full icon set, **www→apex 301 in code** (tested). −1: the redirect is proven locally but not yet live. |
| On-Page SEO | 20 | 19 | Unique titles/descriptions (tested, 0 dupes), one effective H1/page, title repetition fixed. −1: 5 pages carry a 2nd H1 for non-JS crawlers. |
| Content SEO | 15 | 14 | SSR body for every public page from real content; non-current pages hidden. −1: the 2-H1 nuance. |
| Google Indexing | 10 | 7 | Sitemap valid + submitted-ready, robots correct, canonicals present. **−3 BLOCKED:** actual index coverage needs Search Console (no access). |
| Local SEO | 10 | 5 | `LocalBusiness` structurally valid, `priceRange` fixed, shares Org `@id`. **−5 BLOCKED:** address-as-customer-location, hours-as-consultation-hours and a Google Business Profile are unverified. |
| Performance & CWV | 10 | 6 | Seobility (live): 0.21s response, gzip on, 257 KB doc, viewport OK. **−4 BLOCKED:** LCP/INP/CLS field data not measured here. |
| Image SEO | 5 | 5 | Alt coverage fixed (3 decorative empties justified); full icon ecosystem; width/height on hero. |
| Structured Data | 5 | 5 | Valid, no fabricated data, LocalBusiness corrected; local property checks pass. (Google Rich Results Test = manual action.) |
| Backlinks & Authority | 3 | 1 | Seobility (live): 1 referring domain, 1 backlink. Honestly low; not code-addressable. |
| AI Search Visibility | 2 | 2 | Per-page content now visible to non-JS crawlers (SSR + hidden siblings). |
| **TOTAL** | 100 | **83** | ~82–83, with Indexing / Local / Performance / Backlinks explicitly blocked on evidence. |

**Blocked = not failing.** Those categories are held back because they can only
be proven with the owner's Search Console, a Business Profile, a PageSpeed run
and a backlink tool — all listed in `docs/SEO_MANUAL_ACTIONS.md`. The code side
of each is in place; the evidence side is outside this environment.

## 6. Second-pass fixes (review of the first patch)

See `docs/SEO_IMPLEMENTATION_LOG.md` for the detail and
`docs/SEO_VALIDATION_REPORT.md` for the evidence. In brief:

1. **Hidden-attribute parsing** rewritten as a tested `rewritePageDivs()` that
   tells a `hidden` class from the boolean attribute (13 regression tests).
2. **SSR verified** for every route (raw HTML, no JS) — one visible container
   each, unique metadata, see `docs/SEO_SSR_ROUTE_TESTS.md`.
3. **LocalBusiness** `priceRange: 'INR'` removed; now opt-in with a real range.
4. **Canonical host** — www→apex 301 added in the Node server (works on
   Hostinger + Vercel) and in `vercel.json`.
5. **Duplicate theme-color** removed.
6. **Broken `/book` link** fixed.
7. **Image alt** added to 9 content images.
8. **Home title** no longer repeats "Palmistry".
9. **Facebook** added to the footer and `Organization.sameAs`.

## 7. Original first-pass fixes

Headlines of the first pass (full list in `SEO_IMPLEMENTATION_LOG.md`): favicon
+ PWA icon ecosystem, manifest completion, service-category OG image,
`LocalBusiness` added, per-page SSR body, non-current page divs hidden,
breadcrumb link fix, and the new About portrait.

## 8. Remaining manual actions

`docs/SEO_MANUAL_ACTIONS.md`: Search Console verification + sitemap submission,
Google Business Profile, PageSpeed/CWV measurement, backlink audit, Rich
Results Test, and confirming the LocalBusiness address/hours.
