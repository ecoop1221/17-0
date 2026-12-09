# Rhino Brand: site crawl and audit

Crawled 2026-12-09 from https://rhinobrand.com: all 144 URLs in the sitemap, plus `products.json` and `collections.json`.
The brand was formerly called **Rhino Band** (rhinoband.com). The site's own footer and About page say "Formerly Rhino Band. Same team, same standard."

## The business

- **What it sells:** protective Apple Watch bands and shields, which it calls "armor" for the watch.
- **Customers:** people who work, train or serve hard: job sites, gym floors, truck beds, military, first responders.
- **Headline:** "Built for the job your watch wasn't."
- **Subhead:** "Your Apple Watch is smart. Job sites, gym floors and truck beds are not impressed. Rhino bands and shields take the hits so it doesn't have to."
- **Voice:** blunt, rugged, short sentences. "Straight answers. No runaround." "If it looks or feels thin, it doesn't ship."
- **Founder story:** "Two guys. One gripe. Tougher gear." One founder came from engineering and design, the other from business. The founders aren't named.
- **Brand pillars:** Protect first · Never flimsy · Look the part. Also "Patent-pending design."
- **Legal entity:** Dehc LLC, as named in the privacy policy.
- **Contact:** Help@RhinoBrand.com · Rhino Brand, P.O. Box 781595, Orlando, FL 32878 · replies within 1–2 business days.
- **Payment methods:** PayPal, Apple Pay, Visa, MasterCard, Discover, Amex. Shop Pay is also active.

## Tech

- **Theme:** custom **"Rhino Tactical"** v1.0.0, named `rhino-tactical-theme` in the code (theme id 191065194750). It's not from the Shopify Theme Store.
- **Apps:**
  - **PageFly**, used for the older landing pages.
  - **Judge.me** for reviews. Every product shows 0 reviews.
  - An order-lookup widget on `/pages/order-status`.
  - A returns-portal widget on `/pages/returns`.
  - An ID-verification partner for the service discount.
  - A YouTube embed on the homepage.
- **Agent/AI commerce:** UCP is enabled, `agents.md` is published, and the sitemap includes `sitemap_agentic_discovery.xml`.
- **Nav:** Shop · Find my fit · Service discount · Support · Search · Account · Cart
- **Announcement bar:** "20% off for those who serve · Flat-rate shipping · 30-day returns"
- **Footer:**
  - Shop: All gear, Replacement parts, Gift cards, Service discount
  - Support: Order status, Installation guides, Shipping and returns, Help and FAQ, Contact
  - Company: About us, Reviews, Blog, Influencer program, Privacy policy
  - Email signup: "Get the drop on new gear"
- **Social links:** none on the site.

## Live catalog (5 published products)

| Product | Type | Fits | Price | Stock | Notes |
|---|---|---|---|---|---|
| AF1 Light Armor | Shield | 44mm (Series 4/5/6) | $12.99 | In stock | No SKUs. Badged "New" but created in 2021 |
| Protective Shield | Shield | 49/45/44mm on the site. Variants go 38–49mm | $10.99 | 49mm and 44mm in stock. 45, 42, 41, 40 and 38mm sold out | Black only. 14 variants |
| Rhino Runner 2 | Band | 44mm, 45mm | $39.95 | **Sold out** ("Back soon", "Notify me") | SKUs RR2_BLK_face-1/-2. Three layers of shock protection |
| Rugged Runner | Band | 49mm Ultra | $24.95 | In stock | Created Aug 2026. The newest product |
| E-Gift Card | Gift card | — | $10 / $25 / $50 / $100 | — | |

- **Prices:** no compare-at or sale prices anywhere.
- **Product type field:** blank on every product.
- **Collections:** 17 exist, but almost all of them point at products that are no longer published. For example, "Our Products" lists 28 products. Discontinued lines mentioned across the site include Rhino Band 2 (Slim), Stealth, Rhino Runner (v1), Rhino Glass, AirPod Grips, AirPod cases, the Fitbit, Samsung and Android cases, camo bands, UF Gators bands, apparel and vests.

### Homepage, top to bottom
1. **Hero:** headline, then two buttons: "Shop the lineup" and "Find my fit".
2. **Benefits strip:**
   - Bumps/drops/shocks
   - Charge with it on
   - Every button and sensor works with the band on
   - 20% service discount
   - Ships in 2 business days
   - 30-day returns
   - Replacement parts
3. **"Which watch are we armoring?":** a fit finder with three choices: 49mm Ultra, 45mm Series 7/8, 44mm Series 4/5/6.
4. **"Pick your armor":** a product grid.
5. **"Tough where it counts":** three points: Takes the hit / Stays out of your way / Looks the part.
6. **Service discount block:** "You show up. So do we."
7. **"Side by side":** a comparison table.
8. **Founder story.**
9. **Email signup.**

## Offers and policies

- **Service discount:** 20% off orders of $30 or more for military, veterans, first responders and public servants. They verify through a partner and get a personal code. It can't be combined with other promotions. The same content appears at `/pages/service-discount`, `/pages/military-discount` and `/pages/first-responders`.
- **Shipping:**
  - Ships within 2 business days.
  - Standard: **$5**. 5–7 business days to the lower 48, 7–14 to AK/HI/territories/PO boxes, up to 4 weeks to APO/FPO.
  - Expedited: **$8**. 2–3 business days.
  - International: 5–14 business days. **The price is literally "CONFIRM PRICE"** on the live page. An older page says $20.
- **Returns:**
  - 30 days from delivery, in original condition and packaging.
  - **5% restocking fee on every return.** At least 15% if the item isn't in original condition.
  - The customer pays return shipping. Shipping fees aren't refunded.
  - Not returnable: gift cards, Rhino Glass, vests, T-shirts, AirPod grips.
  - A separate 45-day holiday return page also exists.
- **Influencer program:** 10k+ followers or 250+ daily blog visits. The brand responds within 48 hours and gets rights to use the posted images commercially.
- **Blog:** 42 posts dated 2018-05 to 2021-05. Nothing in the last 5 years. Mostly generic Apple Watch, AirPods and gift-guide content.

## Problems found

### Broken or placeholder (customer-visible)
1. **`/pages/shipping`, `/pages/return-policy` and `/pages/30-day-returns`:** the international shipping cost shows **"CONFIRM PRICE"**.
2. **`/pages/replacement-parts`:** shows only two raw errors: `Liquid error (sections/pf-ab5e59ac line 68/89): product form must be given a product`. This page is linked from the homepage and footer, and the site promotes it with "Fix it. Don't toss it."
3. **Rugged Runner product page:** under the new description there's a leftover PageFly block for the old **Stealth** band. It has DESCRIPTION/COLORS/SPECS/REVIEWS tabs, says "Available for Apple Watch series 4 and 5", and lists sizes "Series 7: 45mm / Series 8: 45mm". That contradicts the product, which is 49mm Ultra only.
4. **Protective Shield description:** it actually describes the **Stealth band** ("The Stealth's buckle is a super-secure stainless-steel design…", 38mm fluoroelastomer…). It also ends with the return policy in ALL CAPS.
5. **Protective Shield SKUs:** the 49mm Ultra variant uses SKU `Shield-Blk-45`, the same as the 45mm variants.
6. **Reviews:** every product shows "Be the first to write a review". `/pages/reviews-1` is empty.
7. **Pages with only a title:**
   - `/pages/stealth`
   - `/pages/category`
   - `/pages/apple-watch-band-2`
   - `/pages/share-cart`
   - `/pages/new-vest-instructions`
   - most of the installation-video pages
   - `/pages/international-shipping-rates`, which has a link and nothing else
8. **Empty collections:** Airpods, IPhone rhino glass and Stealth each show "No products here yet."
9. **`/pages/shop-airpod-grips` and the `-copy` page:** show template text, "This is product title".
10. **`/pages/live-walpaper-instructions`:** shows raw embed code (`" type="application/pdf" …`).

### Stale or off-brand content still indexed
- **Expired promotions:** Holiday 2017, Spring Sale, Dad Shop 2021, "Get Tough in 2021", Summer 2019 camo, UF Gators 2019, Facebook exclusive ("PROMOTION EXPIRED"), and Exclusive deals ("There are no deals at this time", with the timer at 00:00:00).
- Pages for discontinued products: Rhino Glass, AirPods, Fitbit, Samsung and Android, the Rhino Band 2 and Stealth install guides, and the "Rhino Brand App" page.
- Duplicate pages: apple-watch-band / -bands / -bands-1, the several installation-instruction variants, returns / returns-2, reviews / reviews-1 / customer-reviews.
- "Customer Reviews for Rhino Band" still uses the old name, as do several older pages.

### Copy and consistency
- **Typos:**
  - "It's bulky statue" (AF1)
  - "Check out our apple iwatch protective w atches" (About)
  - "Proection" (Spring sale)
  - "Scenerio" (Phone accessories)
  - "Apple Watch es" (Rhino Runner 2)
  - "Rugged Runner is a mini fortress for 49mm Ultra Apple Watch ." (stray space before the period)
- **Badges:**
  - AF1 (2021) and Protective Shield (2019) are tagged "new arrivals" or badged "New".
  - The homepage tags the sold-out Rhino Runner 2 "New".
- **Shipping and returns messaging:**
  - The announcement bar says "Flat-rate shipping", but there are two domestic rates ($5 and $8) and international is unpriced.
  - The bar and product pages promise "30-day returns" but don't mention the 5% restocking fee.
- **Size coverage:**
  - The fit finder offers only 49/45/44mm.
  - Nothing currently in stock fits 45mm Series 7/8/9 (Rhino Runner 2 and the 45mm shield are sold out).
  - Nothing at all fits 41mm or 40mm, and newer sizes such as 42mm/46mm Series 10 aren't covered.
- The FAQ says the bands are 1.85" (47mm) wide "for the Rhino Band 2 and Rhino Runner", but neither product is sold anymore.
- The site has no social media links and no trust or review numbers anywhere.
