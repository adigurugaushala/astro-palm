# SSR route tests — raw HTML, no JavaScript

Each public route fetched with `Accept: text/html` and **no JS execution**,
the way a crawler that doesn't render sees it. Method: `urllib` against a local
`node server.js`. Reproduce with the script in the PR description, or:

```
DATA_DIR=/tmp/x PORT=3999 node server.js &
curl -s -H 'accept: text/html' http://localhost:3999/<route>
```

## What each route serves

For every route the server:
1. rewrites the `<head>` (title, description, canonical, robots, OG, JSON-LD),
2. injects a server-rendered body (breadcrumb + H1 + intro + facts/links) into
   that route's `#page-*` container,
3. marks every **other** `#page-*` container `hidden aria-hidden="true"`.

So the initial HTML carries exactly one visible page's content.

## Visible container per route

| Route | Container | Visible H1(s) in container |
|---|---|---|
| `/` | page-home | "Guruji Palmistry" (SSR) + "Ancient Wisdom. Personal Guidance. Inner Clarity." (hero) |
| `/about` | page-about | "About Adiguru Swamiji" |
| `/services` | page-services | "Services" |
| `/reiki-healing` | page-reiki | "Reiki Healing" |
| `/courses` | page-courses | "Courses" |
| `/resources` | page-resources | "Resources & Articles" |
| `/faqs` | page-faqs | "Frequently Asked Questions" |
| `/contact` | page-contact | "Contact & Enquiries" |
| `/palmistry` | page-palmistry | "Palmistry Guide" (SSR) + "What You'll Explore" (hero) |
| `/mantras` | page-mantras | "Mantras & Stotras" ×2 (SSR + hero) |
| `/book`, `/book/consultation` | page-book-consultation | "Book a Consultation" ×2 (SSR + hero) |
| `/book/pooja` | page-book-pooja | "Book a Pooja Seva" ×2 (SSR + hero) |
| `/services/category/:cat` | page-service-category | category title |
| `/services/:slug` | page-service-detail | service title |
| `/disclaimer` … `/grievance` | page-policy | policy title |

## The 2-H1 pages

`/`, `/palmistry`, `/mantras`, `/book`, `/book/consultation`, `/book/pooja`
have two H1s **in the raw HTML**: one from the SSR body, one from the baked hero
markup. This matters only for a non-JS crawler.

- **Google / Bing (render JS):** the app replaces the container's `innerHTML`
  on boot, so the SSR H1 is gone before indexing. One H1 remains. ✓
- **Non-JS crawlers:** see two. Not a ranking rule (Google's own guidance says
  multiple H1s are fine), so this is accepted rather than worked around. The
  alternative — stripping the baked hero H1 — would mean editing the hero
  markup of five pages for a cosmetic win on non-rendering crawlers.

Every other route has exactly one H1.

## noindex routes (correctly excluded from indexing)

`/track`, `/account`, `/admin`, `/guruji`, `/messages`, `/session/*`,
`/learn/*`, `/search`, `/payment/*` → `robots: noindex,nofollow`, and they are
absent from the sitemap. `/admin`, `/guruji`, `/session/`, `/learn/`,
`/payment/` are additionally disallowed in robots.txt.

## 404

`/no-such-page` → HTTP 404, title "Page not found | Guruji Palmistry",
`robots: noindex,nofollow`, with the home content as a usable fallback body.
