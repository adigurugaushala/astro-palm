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
