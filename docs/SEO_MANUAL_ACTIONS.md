# SEO — actions that need the owner's own accounts

> **Update (second pass):** the www/apex redirect is now handled **in the Node
> server** (301, apex preferred), so it works on the current Hostinger host
> without an nginx change. To prefer **www** instead, set the environment
> variable `CANONICAL_HOST=www.gurujipalmistry.org` on the server and update the
> canonical/sitemap host in `seo.js`. Nothing else below changed.


These items can't be fixed from the codebase; they need account access the
automation doesn't have. Each one has the exact where-to-click or value to
set.

## 1. Google Search Console verification

**Why:** Once verified, GSC reports what Google indexes, which queries bring
clicks and impressions, and lets you submit the sitemap.

**Steps:**
1. Go to https://search.google.com/search-console
2. Add a property for `https://www.gurujipalmistry.org`
3. Choose "HTML tag" verification; copy the content value from the meta tag
4. Set it as the `GOOGLE_SITE_VERIFICATION` environment variable on the
   deployment (Vercel → Project → Settings → Environment Variables)
5. Redeploy and click Verify in GSC

**Where the code picks it up:** `server.js` reads `GOOGLE_SITE_VERIFICATION`
and passes it to `seoLib.renderHead` which writes
`<meta name="google-site-verification" content="…">`.

## 2. Submit the sitemap

Once verified, Search Console → Sitemaps → add
`https://www.gurujipalmistry.org/sitemap.xml`.

## 3. Google Business Profile

**Why:** A verified Business Profile for the Adiguru Wellness Centre adds the
listing to Google Maps, drives local queries, and feeds the `LocalBusiness`
schema we already serve with the business's real info.

**Only do this when:** there is a physical address customers can visit and
the business owner can respond to postcard/phone/video verification. **Never**
create a Profile for a location Guruji doesn't serve from.

Address on record (from the site's footer):
> 2-4-123/E/84/A, Swaroop Nagar, Srinivasa Colony, Uppal, Hyderabad, Telangana — 500039

Hours on record: Monday–Saturday 09:00–20:00, closed Sunday.

**Steps:**
1. https://www.google.com/business/
2. Business name: **Guruji Palmistry — Adiguru Wellness Centre**
3. Primary category: "Astrologer" or "Spiritual centre" (pick one from Google's list)
4. Address and hours as above
5. Website: https://www.gurujipalmistry.org/
6. Verify by postcard, phone, video or Search Console (whichever Google offers)

## 3b. Confirm the LocalBusiness details before relying on them

The `LocalBusiness` schema uses the address and hours already in the site's
settings. The reviewer is right that these should be confirmed, not assumed:

- **Is the address the place a seeker can actually visit** for an in-person
  reading or Reiki? If it's only a registration/correspondence address, change
  `settings.address` to the customer-facing one (or drop it and the schema
  falls back to Organization-without-place).
- **Are the hours consultation hours** (not ashram/temple timings)? Correct
  `settings.hours` if not.
- **Price range:** set `settings.priceRange` to a real range (e.g. `₹549–₹1,099`)
  if you want it shown; it is omitted until you do.

## 4. PageSpeed / Core Web Vitals

**Why:** Field data (CrUX) feeds Google's ranking signal; lab data (Lighthouse)
tells you what to fix.

**Steps:**
1. https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fwww.gurujipalmistry.org%2F
   (and for /about, /services, /services/astro-palmistry-correlation)
2. If LCP > 2.5s, the hero image is usually the culprit — convert
   `/assets/hero_palm_art_clean.jpg` to WebP, add a width/height attribute on
   the hero `<img>`, and preload it with `<link rel="preload" as="image">`.
3. If INP > 200ms, look at `site.js` hot paths (search, carousel autoplay).
4. If CLS > 0.1, add explicit width/height on every above-the-fold image.

## 5. Backlink and brand mention audit

Not possible from this repo — needs Ahrefs, Semrush, Moz, or Google Search
Console → Links. Export the referring-domain list once GSC is verified.

## 6. Social profile consistency

Check that these three match the site's footer, and add any that don't exist:
- Instagram
- YouTube
- Facebook

The URLs are published in the `Organization.sameAs` structured data when they
are set in Admin → Settings → Social. Whatever you put there, Google reads.

## 7. Reviews / AggregateRating

**Only when** real reviews are captured on the site (not Google reviews — those
live on GBP and Google aggregates them automatically). Don't fabricate them.
