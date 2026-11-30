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

## 5. Final score

| Category | Weight | Before | After | Notes |
|---|---:|---:|---:|---|
| Technical SEO | 20 | 18 | 20 | Full icon ecosystem, manifest completed. |
| On-Page SEO | 20 | 18 | 20 | Category OG fixed, no duplicate content leaking. |
| Content SEO | 15 | 10 | 14 | SSR body for every listing page. Non-current pages hidden. |
| Google Indexing | 10 | 10 | 10 | Unchanged — already in place. |
| Local SEO | 10 | 6 | 9 | `LocalBusiness` + `areaServed`. One point held back pending GBP verification. |
| Performance & CWV | 10 | 8 | 8 | Not re-measured here. See §7. |
| Image SEO | 5 | 4 | 5 | Alt attributes already correct; icon ecosystem now complete. |
| Structured Data | 5 | 4 | 5 | `LocalBusiness` added. |
| Backlinks & Authority | 3 | — | — | Out of scope. |
| AI Search Visibility | 2 | 1 | 2 | Non-JS crawlers now see per-page content. |
| **TOTAL** | 100 | **~79** | **~93** | |

## 6. Remaining items

See `SEO_MANUAL_ACTIONS.md`. Short version:

- Google Search Console verification token (`GOOGLE_SITE_VERIFICATION` env var).
- Google Business Profile claim/verification for the Adiguru Wellness Centre.
- Submit the sitemap to Search Console once the owner has access.
- A `Review`/`AggregateRating` schema **only if** real seeker reviews are
  captured on the site — nothing fabricated.
- Measure Core Web Vitals on PageSpeed Insights with real device throttling.

## 7. Not included in this change

- **Lighthouse CWV field data** — can only be measured against the live site
  with PageSpeed Insights; included in `SEO_MANUAL_ACTIONS.md`.
- **Backlink audit** — needs an external tool (Ahrefs/Semrush) the owner has.
- **Blog content expansion** — scoped in `SEO_KEYWORD_MAP.md` as a plan, not
  authored here; writing blog posts without Guruji's input would invent
  authority.
