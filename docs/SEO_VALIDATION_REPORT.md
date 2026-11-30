# SEO validation report — second pass

**Date:** 30 November 2026
**Branch:** `about-and-seo`
**Scope:** fixes for the review in `91357175-attachment.txt` + the Seobility
report of the live site (68% on-page, 3 critical).

Everything below is from a local server (`node server.js` on a scratch data
dir) unless it says "live". Commands are reproducible; no result is assumed.

## 1. Automated tests

```
npm run check   → pass (node --check on every .js)
npm test        → tests 227, pass 227, fail 0
```

New since the first pass: **13 tests** for `rewritePageDivs` / the host
redirect (`test/seo.test.js`). The hidden-attribute cases the review asked for
are all covered — class-only hidden, boolean hidden, both, active, inactive,
mixed quoting/ordering, the `hiddenbox` false-friend, and null page id.

## 2. The hidden-attribute bug (review §1)

**Before:** `/\bhidden\b/` matched the word "hidden" anywhere in the tag,
including inside `class="page-view hidden bg-parchment"`, so it could not tell a
CSS class from the boolean attribute.

**After:** `rewritePageDivs()` in `seo.js` parses the class value separately
from the boolean attribute. Evidence (from the test run):

| Case | Result |
|---|---|
| `class="page-view hidden bg-parchment"`, active | hidden class dropped, `bg-parchment` kept, no boolean hidden |
| boolean `hidden` on active | removed |
| class + boolean hidden on inactive | class kept, exactly one boolean hidden + one aria-hidden, no duplicates |
| `class="page-view hiddenbox"` | `hiddenbox` preserved (not treated as the hidden token) |
| mixed quotes / attribute order | other attributes (`data-x`, `role`, `tabindex`) preserved |

## 3. SSR coverage, every route (review §2)

Raw HTTP (no JavaScript), one request per route. For each: HTTP status, the
number of **visible** `#page-*` containers (should be 1), the H1 count inside
that visible container, and whether title/description are present.

| Route | Status | Visible containers | H1 in container | Title | Desc |
|---|---|---|---|---|---|
| `/` | 200 | 1 (home) | 2* | ✓ | ✓ |
| `/about` | 200 | 1 (about) | 1 | ✓ | ✓ |
| `/services` | 200 | 1 (services) | 1 | ✓ | ✓ |
| `/reiki-healing` | 200 | 1 (reiki) | 1 | ✓ | ✓ |
| `/courses` | 200 | 1 (courses) | 1 | ✓ | ✓ |
| `/resources` | 200 | 1 (resources) | 1 | ✓ | ✓ |
| `/faqs` | 200 | 1 (faqs) | 1 | ✓ | ✓ |
| `/contact` | 200 | 1 (contact) | 1 | ✓ | ✓ |
| `/palmistry` | 200 | 1 (palmistry) | 2* | ✓ | ✓ |
| `/mantras` | 200 | 1 (mantras) | 2* | ✓ | ✓ |
| `/book` | 200 | 1 (book-consultation) | — | ✓ | ✓ |
| `/book/consultation` | 200 | 1 (book-consultation) | 2* | ✓ | ✓ |
| `/book/pooja` | 200 | 1 (book-pooja) | 2* | ✓ | ✓ |
| `/services/category/puja-rituals` | 200 | 1 (service-category) | 1 | ✓ | ✓ |
| `/services/detailed-palm-analysis` | 200 | 1 (service-detail) | 1 | ✓ | ✓ |
| `/services/kundali-analysis` | 200 | 1 (service-detail) | 1 | ✓ | ✓ |
| `/services/astro-palmistry-correlation` | 200 | 1 (service-detail) | 1 | ✓ | ✓ |
| `/disclaimer`, `/privacy-policy`, `/terms`, `/cancellation-refund-policy`, `/consent-policy`, `/grievance` | 200 | 1 (policy) | 1 | ✓ | ✓ |
| `/track`, `/account`, `/admin`, `/guruji` | 200 | 1 each | — | ✓ (noindex) | ✓ |
| `/no-such-page` | 404 | home fallback | — | ✓ (noindex) | ✓ |

\* **The 2-H1 pages** (`/`, `/palmistry`, `/mantras`, `/book/*`): the SSR body
adds an H1, and the baked hero section already has one. This only affects a
crawler that ignores JavaScript — Google runs the app, which replaces the
container's innerHTML on boot, so Google sees exactly one H1. The full detail
is in `docs/SEO_SSR_ROUTE_TESTS.md`. It is logged as a known, low-severity item
rather than claimed as resolved.

Full per-route detail: `docs/SEO_SSR_ROUTE_TESTS.md`.

## 4. Metadata uniqueness (review §2, §3)

Across the 22 indexable routes:

```
duplicate titles:        none
duplicate descriptions:  none
empty descriptions:      none
```

## 5. Canonical host + redirects (review §5, Seobility critical)

**Finding (live):** both `https://gurujipalmistry.org/` and
`https://www.gurujipalmistry.org/` return 200 with no redirect — Seobility's one
hard error, and a real duplicate-content risk.

**Fix:** a 301 in the Node server (`server.js`), so it works behind Hostinger's
nginx and on Vercel alike. Evidence (local, with a forged Host header):

```
Host: www.gurujipalmistry.org  GET /about  → 301  Location: https://gurujipalmistry.org/about
Host: gurujipalmistry.org      GET /about  → 200
Host: localhost:3999           GET /       → 200   (never redirected)
Host: *.vercel.app             GET /       → 200   (never redirected)
/api/* and POST                            → never redirected (webhook-safe)
```

`vercel.json` also gets a matching www→apex redirect for preview deploys. The
canonical, sitemap, OG and structured-data URLs were already all apex, so they
now agree with the redirect. **The apex (non-www) is the canonical host.**

## 6. LocalBusiness (review §4)

- `priceRange: 'INR'` **removed** — a currency code is not a range. It is now
  emitted only if the owner sets a real range (`settings.priceRange`).
- `Organization` and `LocalBusiness` share one `@id` on purpose: they are the
  same real-world entity. The validator check confirms no *other* duplicate
  `@id`s.
- Local structural validation (positions sequential, address present, name
  present, no fake rating) passes on `/`, `/about`, `/services`, `/faqs`,
  `/services/*`, `/courses`, `/contact`.
- **Not asserted here:** that the address is the customer-facing location and
  the hours are consultation hours. The review is right to flag this — it needs
  the owner. See `docs/SEO_MANUAL_ACTIONS.md`. Until confirmed, the schema uses
  the address and hours already published in the site's own settings.

## 7. Structured data

Run through a local property-level check (not a substitute for Google's Rich
Results Test, which is listed as a manual action):

```
/           Organization, LocalBusiness, WebSite        issues: none
/about      Organization, LocalBusiness, Person, Breadcrumb   issues: none
/services   Organization, LocalBusiness, Breadcrumb     issues: none
/faqs       Organization, LocalBusiness, FAQPage, Breadcrumb  issues: none
/services/detailed-palm-analysis  …Service, Breadcrumb  issues: none
```

(An earlier "breadcrumb item not absolute https" flag was a local-host testing
artifact — on the server the origin is `https://gurujipalmistry.org`.)

## 8. robots.txt + sitemap.xml

```
robots.txt → 200, declares the sitemap, disallows /api /admin /guruji
             /session/ /learn/ /payment/
sitemap.xml → 200, valid XML, all <loc> absolute, no admin/account/track/
              session/learn/search/payment URLs present
```

## 9. Internal links

Crawled the links in the SSR+baked HTML of the main routes. One broken link
found and fixed: **`/book`** (bottom-nav "Book") returned 404 — it matched no
route. Added a `/book` → book-consultation alias (server + client router) and
pointed the nav at `/book/consultation`. Re-check: `/book` → 200.

## 10. Image alt (Seobility)

12 images reported with no/empty alt. 9 were content images (hero palm, temple
gopuram, kalash, six pooja thumbnails) — descriptive alt added. 3 remain empty
by design: the two mandala overlays and the hero foreground layer are purely
decorative, and an empty alt is the correct accessibility choice for those.

## 11. Duplicate theme-color (review §6)

`index.html` had two `<meta name="theme-color">` (`#1c0d0f` and `#3b0d14`). The
stale `#3b0d14` is removed; the one that remains matches the manifest
(`#1c0d0f`). Verified: one theme-color tag on the home page.

## 12. Honest score

See `docs/SEO_AUDIT_REPORT.md` §"Second-pass score". Headline: an evidence-based
**~82/100**, deliberately *below* the first pass's optimistic 93, because
indexing, local-business verification, performance field data and backlinks
cannot be verified from the code and are scored only for what is proven.

## 13. What did NOT change

No business logic, auth, admin, booking, payment, or chat code was touched
beyond the host-redirect guard (which exempts `/api/` and non-GET). All 227
tests — including the booking, payment, staff-access and thread suites — pass.
