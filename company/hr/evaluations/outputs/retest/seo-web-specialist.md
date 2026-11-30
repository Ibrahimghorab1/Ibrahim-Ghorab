# TEST CLIENT A: 90-Day SEO Plan (Egypt, Shopify footwear, Arabic + English)

**Owner:** seo-web-specialist | **Reviewer:** head-of-growth | **Date:** 2026-11-29
**KPIs protected:** organic sessions, organic revenue and CVR from collection and product pages (Shopify + GA4).
**Status:** no site, Ahrefs or GSC data. Per hard rule 5b.3, everything below is a plan structure plus a data request list. No volume, ranking, traffic or timeline is predicted.

## 0. Source check (2026-11-29)
- developers.google.com (merchant listing, hreflang, AI features pages) was **blocked** in this session (DNS refused by the network proxy). Nothing below is "Confirmed". Google rules are cited from the installed skill references: **Highly supported** at most.
- Shopify URL and Markets behaviour: **Unverified** (help center not opened). Verify before build.

## 1. Data request list (Week 1, blocks everything else)
1. Store URL, Shopify plan, theme name, collaborator access (requested by Ibrahim, not by me).
2. GSC + GA4 access; Merchant Center status.
3. Catalogue export (categories, sizes, EGP prices), review source, shipping and returns policy.
4. Top 3 to 5 competitor stores in Egypt.
5. Ahrefs pull: Egypt database, Arabic + English seeds below. **All volumes: to be pulled from Ahrefs.**

## 2. Keyword clusters (skill: searchfit-seo:keyword-clustering)
Seeds are Egyptian Arabic hypotheses, not translations. Volume and difficulty: to be pulled from Ahrefs. One cluster = one URL.

| # | Cluster (intent) | Arabic seeds | English seeds | Arabic URL | English URL |
|---|---|---|---|---|---|
| 1 | Men's sneakers (transactional) | كوتشي رجالي، كوتشيات رجالي | men's sneakers egypt | /ar/collections/men-sneakers | /collections/men-sneakers |
| 2 | Women's sneakers (transactional) | كوتشي حريمي | women's sneakers egypt | /ar/collections/women-sneakers | /collections/women-sneakers |
| 3 | Men's leather shoes (transactional) | جزمة جلد طبيعي رجالي، جزم كلاسيك | men's leather shoes | /ar/collections/men-leather-shoes | /collections/men-leather-shoes |
| 4 | Women's boots (seasonal, transactional) | بوت حريمي، هاف بوت | women's boots egypt | /ar/collections/women-boots | /collections/women-boots |
| 5 | Sandals and slippers (seasonal) | صنادل حريمي، شبشب رجالي | sandals egypt | /ar/collections/sandals | /collections/sandals |
| 6 | Size guide (informational) | مقاسات الجزم، جدول مقاسات الأحذية | shoe size chart eu uk us | /ar/pages/size-guide | /pages/size-guide |
| 7 | Delivery and payment (commercial) | الدفع عند الاستلام، شحن لكل المحافظات | cash on delivery shoes egypt | /ar/pages/shipping-payment | /pages/shipping-payment |
| 8 | Care guide (informational) | تنظيف الكوتشي الأبيض، العناية بالجلد | how to clean white sneakers | /ar/blogs/guides/clean-white-sneakers | /blogs/guides/clean-white-sneakers |
| 9 | Brand (navigational) | [brand] بالعربي + [brand] احذية | [brand] shoes | /ar | / |

Notes: cluster 7 only if COD and nationwide shipping are true (no fabrication). Arabic handles stay Latin for clean URLs; titles, H1, copy and meta are native Egyptian Arabic written by copywriter-localization. Whether handles can be localized per market: Unverified, check during build.

## 3. Collection-page structure (skill: searchfit-seo:technical-seo)
- **URL rule:** one indexable URL per cluster. Filtered/tag URLs (size, colour, `?filter.`, `/collections/x/tag`) get canonical to the parent collection and no internal links in nav. Products link via `/products/handle` canonical, not `/collections/x/products/handle` (Shopify default: Unverified).
- **Template (both languages):** H1 with primary term, 60 to 100 word intro above the grid, product grid, a short FAQ block (sizing, delivery, returns), links to size guide and two sibling collections, breadcrumbs.
- **Hreflang (Highly supported, via skill refs):** each Arabic/English pair cross-references itself and the other; `ar-EG`, `en-EG`, `x-default` pointing to the English root. `<html lang="ar" dir="rtl">` on Arabic pages. If Shopify Markets generates hreflang, audit output for missing return links rather than adding a duplicate set.

## 4. Product schema (skill: schema)
JSON-LD per product page, data pulled from Shopify fields only:
- `Product` (or `ProductGroup` with `hasVariant` for size/colour variants): name, image, description, sku, brand.
- `Offer`: price, `priceCurrency: "EGP"`, availability, url; add `shippingDetails` and `hasMerchantReturnPolicy` only when the policy text exists.
- `BreadcrumbList` on collections and products; `Organization` + `WebSite` on home. Validate in Rich Results Test before launch.
- **No `aggregateRating` or `review` unless real reviews exist on the page.**
- FAQ markup: semantic only. Per the schema skill reference, Google stopped FAQ rich results (May 2026). Highly supported, not confirmed (Google page blocked).

## 5. AI search visibility (skill: ai-seo)
- Index check first: priority pages in Google (GSC) and Bing (Bing Webmaster Tools, feeds ChatGPT/Copilot per skill reference).
- robots.txt: allow search crawlers (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`); training crawler policy is Ibrahim's decision.
- Extractable facts as text on owned pages: size chart table, delivery areas and times, payment methods, return window, materials. Date facts that change.
- Merchant Center feed in both languages (Google highlights Merchant Center for ecommerce in AI Search, per skill reference: Highly supported).
- Prompt tracking: 15 to 20 Arabic + English buyer prompts ("أحسن كوتشي رجالي في مصر", "where to buy leather shoes online egypt"), each run 3 to 5 times per engine, logged as a rate (e.g. 2/5). Baseline in Month 1, re-check monthly.

## 6. 90-day roadmap (priority = revenue impact x effort)
| Window | Work | Owner | KPI |
|---|---|---|---|
| Days 1 to 14 | Data requests, Ahrefs pull, GSC/GA4 baseline, technical crawl, AI prompt baseline | SEO | baseline report delivered |
| Days 15 to 30 | Finalize clusters with real volumes, hreflang + canonical fix list, schema drafts | SEO, handoff to martech-automation-engineer | zero hreflang/schema errors in validation |
| Days 31 to 60 | Clusters 1 to 5 collection copy (AR native + EN), product schema live, Merchant Center feed | copywriter-localization, martech | organic sessions and CVR on collections vs baseline |
| Days 61 to 90 | Clusters 6 to 8 guides, internal links, AI prompt re-check, report | SEO, copywriter | organic revenue, AI mention rate vs baseline |

Targets set only after the baseline and labeled "Target, not a guarantee".

APPROVAL NEEDED | Action: publish schema, hreflang and collection copy to live TEST CLIENT A theme | Current: none | Proposed: changes in sections 3 to 4 | Cost or risk: EGP 0 media spend; live theme edit, reversible | Why: fixes indexation and eligibility for product results | How we measure it: GSC errors, organic CVR, 30 days post-launch | Rollback: restore duplicated theme

## 7. Skills used
| Skill | Status |
|---|---|
| searchfit-seo:keyword-clustering | Invoked (section 2) |
| searchfit-seo:technical-seo | Invoked (section 3) |
| schema | Invoked (section 4) |
| ai-seo | Invoked (section 5) |
| seo-audit | Not invoked: no live site to audit; scheduled Days 1 to 14 |
| shopify-admin | Not invoked: no store access, brief forbids edits |
| small-business:seo-ai-visibility | Not invoked: online store, no local/GBP scope in brief |
| Ahrefs MCP | Not used: no client domain; plan access for Egypt keyword queries not confirmed |
