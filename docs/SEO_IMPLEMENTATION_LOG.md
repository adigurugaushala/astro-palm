# SEO implementation log — 30 November 2026

Every change below is in the same PR as this file. "Verified" means I pulled
the page back from a local server and inspected the rendered HTML or JSON-LD.

## Technical SEO

### 1. favicon.ico (404 → 200)
- **Issue:** `/favicon.ico` 404 on production; only `/assets/favicon.svg` existed.
- **Root cause:** No .ico asset built when the SVG was adopted.
- **Fix:** Generated `assets/favicon.ico` from the 512 brand logo at 16, 32,
  48 and 64 px (Pillow, multi-size ICO).
- **Verified:** `file assets/favicon.ico` → "MS Windows icon resource — 4 icons…"

### 2. apple-touch-icon.png (404 → 200)
- **Issue:** `index.html` pointed `rel="apple-touch-icon"` at the SVG; iOS
  wants a real PNG at 180×180.
- **Fix:** `assets/apple-touch-icon.png` — 180×180, brand logo padded on the
  night-colour background, 78% safe area so iOS can round the corners
  without clipping the mark.
- **Head change:** `<link rel="apple-touch-icon" href="/assets/apple-touch-icon.png">`

### 3. manifest.webmanifest — icons, colours, scope
- **Issue:** Only one SVG icon; Lighthouse PWA audit requires 192 and 512 PNGs.
  `theme_color` was `#3b0d14` but the site's header uses `#1c0d0f`.
- **Fix:** Added `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`,
  the apple-touch-icon as a 180 PNG entry. Aligned `background_color` and
  `theme_color` to `#1c0d0f`. Added `scope: "/"`, `lang: "en-IN"`,
  `categories: ["lifestyle", "spiritual", "wellness"]`.

### 4. Head icon links
- Added `<link rel="icon" href="/assets/favicon.ico" sizes="any">` for
  browsers that default to .ico lookups.
- Added `<link rel="mask-icon" href="/assets/favicon.svg" color="#1c0d0f">`
  for Safari pinned-tab colouring.

## On-Page SEO

### 5. Service-category pages: OG image
- **Issue:** `/services/category/puja-rituals` served the default hero as its
  OG image because `describe()` for `service-category` didn't pass `cat.image`.
- **Fix:** `seo.js` → `describe('service-category')` now returns `image: cat.image`.
- **Verified:** `og:image` for the puja category is now `/assets/svc/puja.webp`.

### 6. Breadcrumb trail rendering
- **Issue:** When a breadcrumb item had no href (the current page), the
  renderer produced `<a href="">…</a>`.
- **Fix:** `renderBody` now renders the crumb as plain text when the href is
  empty.

## Content SEO

### 7. Server-side body for every public listing page
- **Issue:** `renderBody()` only produced an SSR body for `service-detail`,
  `article`, `course-detail` and `service-category`. The listing pages (home,
  about, services, reiki, courses, resources, faqs, contact, palmistry,
  mantras, book-\*, policies) served an empty shell, so crawlers that don't
  run JS saw commingled content from every page in the app shell.
- **Fix:** `seo.js` → `renderBody` now has a branch for every public page
  type, producing a breadcrumb, H1, intro paragraph and a facts/related list
  drawn only from the site's own content.
- **Verified:** `/about`, `/services`, `/faqs`, `/contact` all include their
  own H1 and intro before the client script boots.

### 8. Non-current page divs hidden server-side
- **Issue:** The app's `index.html` carries one `<div id="page-*">` per page
  (33 total). All are present in every HTTP response; the SPA uses CSS
  (`.hidden`) to show only the current one. Non-JS crawlers ignore CSS, so
  every URL leaked the text of every other page. Also 11 H1s per URL.
- **Fix:** `server.js` → `sendPage()` now walks every `<div id="page-*">` and
  adds `hidden aria-hidden="true"` to the inactive ones; the current page's
  div is injected with the SSR body from (7). `app.js` → `showPage()` strips
  `hidden` + `aria-hidden` from the active page's div on every navigation, so
  client-side navigation is unaffected.
- **Verified:** `curl /about` shows only `<div id="page-about">` without the
  hidden attribute; all 32 others carry it.

## Structured data

### 9. LocalBusiness schema
- **Issue:** `Organization` with a `PostalAddress` and `OpeningHoursSpecification`
  present, but no `LocalBusiness` — Google uses `LocalBusiness` for local
  packs and map presence.
- **Fix:** `seo.js` → `structuredData()` now appends a `LocalBusiness` to the
  `@graph` on every page when the address parses cleanly. It shares the
  Organization's `@id` so Google treats them as the same entity, carries the
  phone/email/social, opening hours, map URL, `priceRange: 'INR'` and
  `areaServed: { Country: 'India' }`.
- **Verified:** `/` and `/about` responses now include `LocalBusiness` in
  the JSON-LD graph alongside `Organization`.

## Content fix carried over from the previous turn

### 10. About page: portrait + saved-content fallback
- **Issue:** The admin's About edit dropped the content into section `title`
  fields (empty `body`), and the portrait field pointed to a `/api/media/*`
  URL that 404s.
- **Fix:** New photo placed as `assets/adiguru_swamiji_portrait.jpg` (and
  `.webp`). The runtime `RENDER.about` in `site.js` already falls back to
  the default section when the saved section lacks a body/paragraphs, and the
  `<img>` has an `onerror` fallback to the default portrait URL, so the new
  photo is what every visitor sees even without touching the admin content.
- **Verified:** `/about` serves `og:image=/assets/adiguru_swamiji_portrait.jpg`
  and the updated photo bytes.

## Tests

- `npm test` → 214 / 214 pass. No tests were modified.

---

# Second pass — 30 November 2026 (review + Seobility findings)

### 11. Hidden-attribute parsing (review §1)
- **Issue:** `/\bhidden\b/` could match "hidden" inside `class="… hidden …"`.
- **Fix:** `seo.js` → `rewritePageDivs()` / `rewritePageDivAttrs()` parse the
  class value apart from the boolean attribute. `server.js` now calls the
  helper instead of its own regex.
- **Tests:** 13 cases in `test/seo.test.js` (class-only, boolean-only, both,
  active, inactive, mixed quoting/order, `hiddenbox` false-friend, null id,
  unrelated divs untouched, body only in the active page).

### 12. SSR coverage verified for every route (review §2)
- Raw-HTML sweep of 25 routes (no JS). Each returns 200 with exactly one
  visible `#page-*` container and unique metadata. Evidence:
  `docs/SEO_SSR_ROUTE_TESTS.md` + `docs/SEO_VALIDATION_REPORT.md` §3.

### 13. LocalBusiness priceRange (review §4)
- **Issue:** `priceRange: 'INR'` is a currency, not a range.
- **Fix:** `seo.js` drops it; emits `priceRange` only when
  `settings.priceRange` holds a real range.

### 14. Canonical host redirect (review §5, Seobility critical)
- **Issue:** apex and www both serve 200 — duplicate content.
- **Fix:** `server.js` 301-redirects the non-canonical host → `CANONICAL_HOST`
  (default apex). GET/HEAD only, never `/api/`, never other hosts (localhost,
  previews). `vercel.json` gets a matching redirect. Tests cover www→apex,
  apex-untouched, localhost/preview-untouched, api/POST-untouched.

### 15. Duplicate theme-color (review §6)
- **Fix:** removed the stale `#3b0d14` meta from `index.html`; the remaining
  one matches the manifest `#1c0d0f`.

### 16. Broken /book link (Seobility link check)
- **Issue:** the bottom-nav "Book" pointed at `/book`, which matched no route
  (404).
- **Fix:** `/book` → book-consultation alias in `seo.js` and `site.js`; nav
  points at `/book/consultation`; baked + dynamic nav updated.

### 17. Image alt text (Seobility image SEO)
- **Fix:** descriptive alt on 9 content images (hero palm, temple gopuram,
  kalash, 6 pooja thumbnails) in `index.html`. The 2 mandalas and the hero
  foreground layer keep `alt=""` (decorative).

### 18. Home title repetition (Seobility title warning)
- **Fix:** "Guruji Palmistry | Palmistry, Astrology…" → "Guruji Palmistry |
  Palm Reading, Vedic Astrology & Reiki" (seo.js + baked index.html title/OG/
  twitter).

### 19. Facebook in the footer + sameAs (user request)
- **Fix:** `content-data.js` default `social.facebook` =
  `https://www.facebook.com/chirology2021/about/`. Footer shows a styled
  Facebook button (`fb-social-btn`) beside Instagram, baked into `index.html`
  and rendered dynamically in `site.js`. The URL flows into
  `Organization.sameAs` automatically.

## Tests (second pass)
- `npm test` → 227 / 227 pass (was 214; +13 new).
