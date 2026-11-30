# StoreKuya | Client Kickoff Pack

**Client:** StoreKuya (Shopify footwear e-commerce, owned by Ibrahim Ghorab)
**Status:** First agency client and planned case study
**Prepared by:** Head of Growth (Growth department)
**Date:** 2026-11-30
**Data available today:** none. No store URL, revenue, margin, ad account, traffic or customer data was provided in this session. Every number in this pack is a blank to be filled, a formula, or labeled "Target, not a guarantee" after data arrives.

**KPI this pack protects:** time to a verified baseline (all access granted and baseline report signed off by day 14) and, after that, contribution margin per order (POAS), not platform-reported ROAS.

---

## 0. How to use this pack

1. Ibrahim answers Section 1 (discovery questionnaire). Blanks are fine; "I don't know" is a useful answer.
2. Ibrahim reviews Section 2 and approves or declines each APPROVAL NEEDED access block. Nothing is requested from any platform until he approves.
3. Once access is in, the 30-day audit (Section 3) starts on Day 1 = the day the last critical access item (Shopify + one ad platform + GA4) is confirmed.
4. Section 4 locks the case-study rules before we touch anything, so the "before" number cannot be moved later.

**Conflict of interest note:** Ibrahim is both CEO and client. To keep the case study credible, he approves spend and access as the client, but he does not edit the baseline report or the results numbers. Finance Manager (or another reviewer Ibrahim names) signs off the baseline. See Section 4.

---

## 1. Discovery questionnaire for Ibrahim

Answer in writing. Where a figure is asked, give the source (Shopify report, accountant, estimate). Estimates are allowed if marked "estimate".

### 1.1 Business model
1. In one sentence, what does StoreKuya sell and to whom?
2. Is it own brand, resale of other brands, private label, or a mix? Share of revenue for each.
3. Inventory model: own stock, dropshipping, made to order, or consignment?
4. Who fulfils orders (in house, 3PL, courier only)? Which couriers?
5. How many people work on the store today, and who does what (orders, customer service, content, ads)?
6. What is your monthly order capacity before fulfilment or customer service breaks? (This caps how far we can scale.)
7. Is StoreKuya trading today? Since when? Any pauses or rebrands we should know about (they affect the baseline)?

### 1.2 Products
8. Number of active SKUs and products (styles). Categories (men, women, kids, sneakers, formal, sandals, etc.).
9. Top 10 products by revenue over the last 90 days (from Shopify).
10. Hero products you want to push, and products you want to clear.
11. Size run per style, and how often key sizes go out of stock.
12. Return and exchange reasons you see most (size, quality, not as pictured, changed mind).
13. Product photography and video: what exists today, who owns the rights?

### 1.3 Prices, margin, AOV
14. Price range and median selling price per category.
15. **Landed cost per unit** (product cost + inbound shipping + duties) for the top 10 products.
16. **Gross margin %** by category, and blended. Source?
17. Variable costs per order: outbound shipping, packaging, payment fees, COD fee, courier return fee.
18. **AOV** and **units per order** for the last 90 and 365 days (Shopify).
19. Discount and promo history: how often, how deep, which codes?
20. Return rate, exchange rate and refund rate (% of orders and % of revenue).
21. For COD orders: **delivery success rate** (delivered and paid ÷ shipped) and return-to-origin (RTO) rate.

We use these to compute break-even ROAS before setting any target:

```
Contribution per order = AOV
                         - landed product cost
                         - shipping, packaging, payment/COD fees
                         - expected return/RTO cost
Contribution margin %  = contribution per order ÷ AOV
Break-even ROAS        = 1 ÷ contribution margin %
Break-even CPA         = contribution per order
For COD-heavy stores, revenue counts only delivered and paid orders.
```
No break-even number is stated here because we have no data. **Inference:** if COD is a large share of orders, platform ROAS (which counts placed orders) will overstate real ROAS, so the delivered-and-paid adjustment matters.

### 1.4 Markets
22. Which countries do you ship to today, and which do you want to sell to in the next 12 months (Egypt, GCC, Germany/DACH, other)?
23. Revenue split by country and city for the last 12 months.
24. Store currency and languages (Arabic, English, other). Is there one store or several (Shopify Markets, separate stores)?
25. Shipping times and costs per market.

### 1.5 Customers
26. Who is the typical buyer (age band, gender, city, occasion)? Is this from data or intuition?
27. Total customers to date, and % who bought more than once.
28. Average time between first and second order.
29. Top questions or objections from customers on WhatsApp, Instagram DMs and phone.
30. Reviews: where are they collected (Shopify app, Google, Instagram)? How many?

### 1.6 Current channels
31. For each channel, tell us if it is active, paused or never used, and the monthly spend or effort: Meta (Facebook/Instagram), TikTok, Google Search/Shopping/Performance Max, Snapchat, influencers, SEO, email, WhatsApp, SMS, marketplaces (Amazon, Noon, Jumia, other), offline or retail.
32. Who runs each channel today (you, a freelancer, another agency)? Will they keep access during the audit?
33. Which ad accounts, pixels and catalogs exist, and under which Business Manager or login?
34. What worked best in the past, and how do you know (platform report, Shopify sales, gut)?
35. What failed and why do you think it failed?

### 1.7 Budget
36. Total monthly marketing budget you are willing to commit (media + production + tools), in EGP/AED/EUR.
37. The maximum monthly loss you accept while we test (this sets the test budget ceiling).
38. Cash-flow constraints: can you fund stock if sales rise? Payment terms with suppliers?
39. Existing paid subscriptions (Shopify plan, apps, email/WhatsApp tools) and monthly cost.

### 1.8 Goals
40. What does success look like in 6 and 12 months: revenue, profit, order count, a new market, a funding or exit event?
41. Rank these: profit, growth in orders, new customers, repeat customers, brand awareness.
42. Which number do you personally check every week today?

### 1.9 Constraints
43. Things we must not do (discount levels, competitors we should not mention, brand rules, claims).
44. Seasonal peaks and dead periods (Ramadan, Eid, back to school, White Friday/Black Friday, summer).
45. Legal or platform history: ad account bans, rejected ads, chargebacks, disputes.
46. Your available time for approvals per week, and preferred channel for approval requests.
47. Is anything confidential that must not appear in the case study (supplier names, margins, absolute revenue)?

---

## 2. Data and access request list

### 2.1 Rules for access
- **Least privilege:** each person gets the lowest role that lets them do the audit. Read or analyst roles first. Edit and publish roles only after the audit, and only with a separate approval.
- **No shared passwords.** Every grant goes to a named agency account (staff, partner or collaborator), so it can be revoked one by one.
- **Agency business assets first:** where a platform supports agency-to-client partner access (Meta Business Manager partner, Google Ads manager account link, TikTok Business Center partner), we use that instead of personal invites. Who owns the agency-side business accounts is an IT Manager decision.
- **Customer personal data stays in Shopify.** For audit exports we ask for order-level data without names, phones, emails or addresses (order ID, date, totals, discount, payment method, fulfilment and delivery status, city or region only). Applicable law depends on market: Egypt PDPL (Law 151/2020) for Egyptian customers, UAE or Saudi PDPL for GCC customers, GDPR/BDSG for EU customers. Legal & Compliance Counsel confirms before any customer-level export.
- **Access log:** IT Manager keeps a log (platform, account, role, granted to, date, approved by, review date). All grants reviewed at day 30.
- **Certainty on platform roles:** role names below are from our working knowledge of each platform. **Highly supported, not re-verified against platform help centers today (2026-11-30).** IT Manager verifies each role name on the platform's help page before the request goes out.

### 2.2 Request table

| # | Platform | What we need | Least-privilege method | Who needs it | Priority |
|---|---|---|---|---|---|
| A1 | Shopify admin | Orders, products, inventory, discounts, apps, theme, checkout settings, Shopify Analytics and reports | Collaborator or staff account per person, permissions limited to: Orders (view), Products (view), Analytics/Reports, Apps (view), Themes (view), Settings (view). No payouts, no staff management, no customer PII export | Salman (SEO/Shopify), Hudhayfah (tracking), Head of Growth. Asma: Customers (view) only if Legal confirms | Critical |
| A2 | Shopify data export | 24 months of orders (no PII fields), product list with cost per item, discount codes, refunds | Ibrahim runs the export himself and shares the file in the agency drive; we do not export customer data ourselves | Head of Growth, Finance Manager (margin check) | Critical |
| A3 | Shopify customer events and apps | List of installed pixels, apps and Customer Events (pixels) | Covered by A1 view access | Hudhayfah | Critical |
| B1 | Meta Business Manager | Ad account, Pixel/dataset, Conversions API setup, catalog, Instagram and Facebook pages, Events Manager | Partner access to the agency Business Manager. Ad account: analyze/view-only role during audit. Dataset/pixel: view. Catalog: view. Pages: view insights only | Saad (paid), Hudhayfah (Events Manager, CAPI), Hassan (creative library, view only) | Critical |
| B2 | Meta Ads history | 24 months of performance and creative history | Covered by B1. Exports pulled by Saad | Saad | Critical |
| C1 | TikTok Ads (Business Center) | Ad account, pixel/events, catalog, creative history | Partner access via the agency Business Center; ad account analyst/read role | Saad, Hudhayfah (events), Hassan (creative view) | High (if TikTok was used) |
| D1 | Google Ads | Campaigns, conversion actions, Shopping/PMax setup, search terms | Link to the agency Google Ads manager account with read-only access during audit | Saad, Hudhayfah (conversion actions) | High (if Google was used) |
| D2 | Google Merchant Center | Product feed, diagnostics, disapprovals | User with standard (non-admin) access | Salman (feed), Saad | High |
| D3 | Google Search Console | Queries, indexing, Core Web Vitals | Restricted user | Salman | High |
| E1 | GA4 | Property data, events, conversions (key events), data retention and consent settings | Viewer or Analyst on the property (not account level). Editor only for Hudhayfah, and only after a separate approval | Hudhayfah (Analyst), Salman, Saad, Asma (Viewer) | Critical |
| F1 | Google Tag Manager | Container, tags, triggers, versions | Read access on the container. No Publish rights during audit | Hudhayfah | Critical (if GTM is used) |
| G1 | Payment and COD data | Payment gateway reports (fees, failed payments, chargebacks), courier reports (COD delivered, RTO, cash collected, remittance dates) | Ibrahim exports monthly summaries (no customer names or phones) and shares them. No logins to payment gateways or courier portals | Head of Growth, Finance Manager | Critical |
| H1 | Email / SMS tool (e.g. Shopify Email, Klaviyo, other: Ibrahim to name) | Lists size, flows, campaigns, performance | Read-only or analyst user | Asma | High |
| H2 | WhatsApp Business (app or API provider) | Number setup, templates, opt-in source, conversation volume | Screenshots of settings and template list, plus provider reporting view-only user if available. No message sending rights | Asma | High |
| I1 | Brand assets | Logo, fonts, product photos, videos, past ads, usage rights | Shared folder in agency drive, read only | Hassan | High |
| I2 | Social accounts (Instagram, TikTok organic, Facebook page) | Insights, top posts, DMs volume | Insights view via Meta partner access (B1); TikTok organic analytics screenshots | Hassan, Asma (DM themes) | Medium |
| J1 | Finance summary | Monthly revenue, COGS, marketing spend, returns for 24 months | Spreadsheet from Ibrahim or accountant | Finance Manager, Head of Growth | Critical |

### 2.3 Approval blocks

APPROVAL NEEDED | Action: Grant agency read-only access to Shopify (collaborator or staff accounts for Salman, Hudhayfah, Head of Growth, view permissions only, no customer PII export) | Current: no agency access | Proposed: 3 named accounts, view-only scopes listed in A1 | Cost or risk: no cost; risk is staff accounts may count against the Shopify plan's staff limit (I cannot confirm this for StoreKuya's plan); reversible | Why: needed for funnel, product, checkout and tracking audit | How we measure it: access confirmed by audit Day 1; zero edits logged in Shopify activity during audit | Rollback: remove accounts in Shopify settings

APPROVAL NEEDED | Action: Grant Meta partner access (ad account view/analyze, dataset view, catalog view, page insights) to the agency Business Manager | Current: no agency access | Proposed: partner access, read roles only | Cost or risk: no cost; reversible; risk of accidental edits removed by read-only role | Why: needed to audit spend, creative, pixel and CAPI quality | How we measure it: access confirmed by Day 1; zero changes in ad account history during audit | Rollback: remove partner in Business Settings

APPROVAL NEEDED | Action: Grant TikTok Business Center partner access, read role (only if TikTok ads were run) | Current: unknown | Proposed: analyst/read role | Cost or risk: no cost; reversible | Why: audit historical TikTok spend and events | How we measure it: access by Day 3 | Rollback: remove partner in Business Center

APPROVAL NEEDED | Action: Link Google Ads to agency manager account with read-only access; Merchant Center standard user; Search Console restricted user | Current: unknown | Proposed: read-only links | Cost or risk: no cost; reversible | Why: audit search, Shopping feed and organic visibility | How we measure it: access by Day 3 | Rollback: unlink manager account, remove users

APPROVAL NEEDED | Action: Add agency users to GA4 (property Viewer/Analyst) and GTM (Read) | Current: unknown | Proposed: read roles only | Cost or risk: no cost; reversible | Why: tracking audit must happen before any channel is judged | How we measure it: access by Day 1 | Rollback: remove users

APPROVAL NEEDED | Action: Upgrade Hudhayfah to GA4 Editor and GTM Edit (no Publish), after the audit, only if fixes are approved | Current: read roles | Proposed: edit roles, time-boxed to the fix sprint | Cost or risk: no direct cost; risk of a broken tag affecting reporting; reversible via GTM version rollback | Why: implement tracking fixes found in audit | How we measure it: fix list closed, purchase events match Shopify orders within the tolerance agreed in Section 4 | Rollback: restore prior GTM version, downgrade role

APPROVAL NEEDED | Action: Share anonymized order export (24 months, no names, phones, emails, street addresses) and COD/courier and payment summaries with the agency | Current: not shared | Proposed: Ibrahim exports, agency drive with restricted access | Cost or risk: no cost; data protection risk if PII slips in; Legal reviews columns first | Why: baseline, margin and RTO math | How we measure it: files received by Day 3; zero PII fields found in check | Rollback: delete files from agency drive and confirm deletion in the access log

APPROVAL NEEDED | Action: Any paid tool needed for the audit (for example an SEO crawler, a heatmap or session recording app, a post-purchase survey app) | Current: unknown which tools exist | Proposed: list with prices prepared by IT Manager in week 1, nothing bought before approval | Cost or risk: amount unknown, I cannot confirm prices today; recurring subscription | Why: fill audit gaps only if free tools cannot | How we measure it: each tool tied to one audit deliverable | Rollback: cancel subscription before renewal date

**No ad spend is proposed in this pack.** Any budget change, new campaign or test with media spend comes after the audit as a separate APPROVAL NEEDED block with break-even math attached.

---

## 3. 30-day audit plan by specialist

**Day 1** = the day A1, A2, B1 and E1 access are confirmed. During the audit, nobody changes live campaigns, budgets, tracking or the store. Changes found necessary are listed as recommendations, except a confirmed tracking break that corrupts data: Hudhayfah flags it to Head of Growth the same day, and the fix goes to Ibrahim for approval.

### Timeline overview

| Week | Focus | Gate |
|---|---|---|
| Week 1 (Days 1-7) | Tracking audit first (Hudhayfah), data pull, discovery review | Tracking verdict: trusted, trusted with corrections, or not trusted |
| Week 2 (Days 8-14) | Channel, store, lifecycle and creative audits run in parallel | Baseline report drafted and signed off (Section 4) |
| Week 3 (Days 15-21) | Diagnosis: where is the real bottleneck (traffic, creative, offer, landing page, checkout, COD delivery, follow-up)? | Bottleneck ranked with evidence |
| Week 4 (Days 22-30) | Recommendations, test backlog scored by impact × confidence ÷ effort, 90-day plan draft, budget proposal with break-even math | Head of Growth review, then Ibrahim |

### 3.1 Hudhayfah | Analytics & Tracking (runs first, Days 1-10)

**KPI protected:** purchase tracking accuracy (tracked purchases in GA4, Meta and TikTok vs. Shopify orders, same period).

Scope:
- Inventory every tag and pixel: Shopify Customer Events, theme code, apps, GTM, GA4, Meta Pixel and Conversions API, TikTok Pixel and Events API, Google Ads conversion tag.
- Check for duplicate purchase events, missing events (view item, add to cart, begin checkout, purchase), wrong values or currency, missing transaction IDs.
- Reconcile purchase counts and revenue: Shopify vs. GA4 vs. each ad platform for the last 30 and 90 days. Shopify is the source of truth for orders; delivered-and-paid (from courier data) is the source of truth for COD revenue.
- Check consent setup and data retention against the markets StoreKuya sells in.
- Check UTM discipline on all paid, email, WhatsApp and influencer links.
- Recommend a post-purchase "How did you first hear about us?" question (pick list plus free text) to capture dark social, WhatsApp and influencer word of mouth.

**Definition of done:**
- Tag inventory table (tool, event, where it fires, duplicate yes/no).
- Reconciliation table with the gap % per platform and the reason for each gap (attribution window, view-through, missing event, duplicate).
- Tracking verdict per platform: trusted / trusted with stated correction / not trusted.
- Fix list ranked by data risk, each with an APPROVAL NEEDED block if it changes live tags.
- Every platform claim labeled with certainty and date checked.

### 3.2 Saad | Paid Media (Days 3-21)

**KPI protected:** contribution margin per order from paid media (POAS), with platform ROAS shown only next to break-even ROAS.

Scope:
- Pull 24 months (or full history if shorter) of Meta, TikTok and Google spend, results and creative.
- Structure review: campaigns, audiences, overlap, learning phase status, budget fragmentation, exclusions (existing customers, recent purchasers).
- Placement, country, age, device and product-set breakdowns.
- Catalog and Shopping feed health with Salman.
- Compare platform-reported purchases with Shopify orders and COD delivered orders for the same periods (uses Hudhayfah's reconciliation; no conclusions before his verdict).
- Branded vs. non-branded search split, so branded search is not credited for demand created elsewhere.
- Wasted spend list: spend with no tracked outcome, overlapping audiences, broad placements with poor delivery quality.

**Definition of done:**
- Account audit doc per platform: findings ranked by money at risk, each with evidence (screenshot or export reference).
- Historical spend and results table (by month, by platform) feeding the baseline.
- Break-even ROAS and break-even CPA computed from Section 1 data, with assumptions stated.
- Test backlog (at least 5 hypotheses) in the format "Because [evidence], we believe [change] will [effect] for [audience]; measured by [KPI]", scored impact × confidence ÷ effort.
- No targets or forecasts. Any recommended budget change written as an APPROVAL NEEDED block.

### 3.3 Salman | SEO & Shopify / CRO (Days 3-21)

**KPI protected:** store conversion rate (sessions to orders) and add-to-cart to purchase rate, by device; plus non-branded organic sessions.

Scope:
- Shopify store audit: theme, speed and Core Web Vitals (Search Console field data), mobile UX, navigation, search, filters (size, color, price).
- Product page audit for footwear buyers: size guide, fit notes, size availability display, photos and video, reviews, delivery time, COD availability, returns and exchange policy visibility.
- Cart and checkout: shipping cost surprise, payment options, COD flow, discount field, trust signals.
- Funnel from Shopify Analytics and GA4: sessions, product views, add to cart, checkout, purchase, by device and source.
- Technical SEO: indexing, duplicate collection and variant URLs, canonical tags, structured data (Product, Offer, review markup only if real reviews exist), sitemap, hreflang if more than one language or market.
- Keyword and category opportunity in Arabic and English for the target markets (Ahrefs if access works; volumes only from the tool, never estimated).
- Merchant Center feed quality with Saad.

**Definition of done:**
- Store and funnel audit with drop-off by step and device, using real data only.
- Prioritized CRO list (impact × confidence ÷ effort), each item tied to the funnel step it fixes.
- Technical SEO issue list with severity and fix owner (Salman or MarTech).
- Keyword map for top categories, Arabic and English, with tool and date for every volume.
- No theme or code changes during audit; changes listed for approval.

### 3.4 Asma | Lifecycle, CRM & WhatsApp (Days 5-21)

**KPI protected:** repeat purchase rate (90-day and 180-day) and revenue from returning customers; secondary: COD confirmation rate if WhatsApp confirmation is used.

Scope:
- Cohort analysis from the anonymized order export: first-to-second order rate, time to second order, by first product category and by acquisition month.
- Owned audience audit: email list size and growth, opt-in sources and consent records, WhatsApp opt-in source, SMS list.
- Existing flows: welcome, abandoned checkout, browse abandonment, post-purchase, review request, win-back, COD order confirmation. Which exist, which run, what they produce.
- WhatsApp: template list, category of each template (marketing vs. utility), opt-in proof, current use for order confirmation and delivery updates.
- Customer questions and objections from DMs and WhatsApp (themes only, no personal data copied out).

**Definition of done:**
- Cohort table and repeat-rate baseline signed off with the baseline report.
- Flow inventory (exists / live / performance / gap).
- Consent and compliance gaps list, reviewed by Legal & Compliance Counsel before any recommendation reaches Ibrahim.
- Lifecycle roadmap ranked by expected impact on repeat revenue and COD delivery rate, with no promised uplift.
- No messages sent, no list imports, no flow activation. Any send is an APPROVAL NEEDED item.

### 3.5 Hassan | Creative Director (Days 5-21)

**KPI protected:** creative hit rate (share of ads that reach the agreed spend threshold with CPA at or below break-even CPA), measured once Saad's data is in. Thumb-stop and hold rates are diagnostic only, not success criteria.

Scope:
- Creative library audit: every ad run in the last 12 months (Meta, TikTok), grouped by format (static, video, UGC, carousel, catalog), angle (price, comfort, style, occasion, durability), hook and language.
- Join creative to performance with Saad: which formats and angles carry spend and produce purchases at or below break-even CPA.
- Asset inventory: product photos, on-foot shots, size and fit visuals, video, UGC, with usage rights status.
- Brand consistency check across store, social and ads.
- Gaps: missing angles, missing formats per platform, missing Arabic or market-specific versions (with Copywriter & Localization).

**Definition of done:**
- Creative audit table (asset, format, angle, platform, spend, result, verdict).
- Asset gap list and a production needs list for the 90-day plan.
- **No ad creative production starts.** Per company rules, ad creative production begins only on Ibrahim's brief. The audit ends with a recommendation and a draft brief template for Ibrahim to approve or rewrite.

### 3.6 Head of Growth (throughout)

- Day 1: confirm access log, assign briefs.
- Day 7: tracking verdict review with Hudhayfah.
- Day 14: baseline report sign-off (Section 4).
- Day 21: bottleneck diagnosis review with all specialists.
- Day 30: audit report to Ibrahim: findings, ranked bottleneck, test backlog, 90-day plan, budget proposal with break-even math. Targets only after the baseline, labeled "Target, not a guarantee".

**Definition of done for the whole audit:** every specialist deliverable reviewed against its definition of done; every number sourced (system, date range, export date) or labeled; all gated items in APPROVAL NEEDED format; no em dashes, no hype words; skills used listed in each deliverable.

---

## 4. Case-study measurement plan

Purpose: if StoreKuya becomes a public case study, the "before" and "after" must survive a skeptical reader. This plan is written before any data is seen, so the rules cannot be bent to fit the result.

### 4.1 Baseline period
- **Primary baseline:** the 12 full calendar months before the first agency change goes live (not before kickoff; before the first change). This covers seasonality.
- **Short baseline:** the last 90 full days before the first change, for current run rate.
- **Same-period comparison:** results months are always compared with the same months of the previous year as well as with the 90-day run rate, because footwear sales are seasonal (Ramadan, Eid, school, sale events). If the store has less than 12 months of history, we say so and use what exists, labeled.
- **Baseline freeze:** the baseline report is exported, dated and stored read-only in `clients/storekuya/baseline/` on Day 14. Signed off by Finance Manager (or a reviewer Ibrahim names who is not the client). It is never edited afterwards; corrections go in a dated addendum.

### 4.2 What we measure

**Source of truth:** Shopify orders and, for COD, courier delivered-and-paid data. Ad platform numbers explain where results came from; they never define how many results there were. We never add up conversions across platforms.

| Layer | Metric | Source |
|---|---|---|
| North star | Contribution margin (revenue minus product cost, shipping, fees, returns/RTO, ad spend), monthly | Shopify + courier + finance + ad spend |
| Efficiency | POAS (contribution before ad spend ÷ ad spend); blended MER (total revenue ÷ total marketing spend); CAC for new customers | Shopify + finance + platforms |
| Revenue | Net revenue (after refunds and RTO), orders, AOV, units per order | Shopify + courier |
| Customers | New vs. returning customers, 90 and 180-day repeat rate | Shopify cohorts |
| Funnel | Sessions, product view rate, add-to-cart rate, checkout rate, conversion rate, by device | GA4 + Shopify Analytics |
| COD quality | Delivery success rate, RTO rate | Courier reports |
| Diagnostic only | Platform ROAS, CPM, CTR, CPC, hook and hold rate | Ad platforms |
| Attribution check | Post-purchase survey "How did you first hear about us?" | Survey app (APPROVAL NEEDED if paid) |

**Guardrails** (must not get worse while we grow): gross margin %, return rate, RTO rate, discount depth, customer service response time.

### 4.3 How we keep it honest
1. **Pre-registration.** Before launch, we write down in this folder: the metrics above, the baseline, and how each will be calculated. Changing a definition later requires a dated note explaining why, and both versions get reported.
2. **Show the gap.** Report Shopify results next to platform-claimed results every month. The difference is reported, not hidden.
3. **Separate our effect from other changes.** We log every external change with a date: price changes, new products, stock-outs, Shopify app changes, courier changes, influencer posts not run by us, market events, Ibrahim's own organic posts. The case study names them.
4. **Incrementality, where volume allows.** For the largest paid channel, we propose a controlled test (geo holdout or platform conversion lift study) once spend and order volume are large enough to read a result. Whether volume is enough is decided from baseline data with a sample size calculation, not assumed. Any holdout that reduces spend in a region is an APPROVAL NEEDED item.
5. **No peeking claims.** On-site A/B tests have a pre-set sample size and stopping rule. Inconclusive results are reported as inconclusive.
6. **Absolute and relative numbers.** If Ibrahim keeps revenue confidential, the case study uses indexed values (baseline = 100) and states this plainly. No rounding up, no cherry-picked weeks, no "up to" claims.
7. **Conflict of interest disclosed.** The case study states that StoreKuya is owned by the agency founder. This protects Ibrahim's credibility (company rule 5.10).
8. **Minimum duration.** No case-study claim before at least 90 days of results after the first change, compared with the same 90 days of the previous year where available. **Inference:** shorter windows in footwear are likely to be distorted by seasonality and sale events.
9. **Independent read.** Finance Manager recomputes the headline numbers from raw exports before anything is published. Publishing the case study goes to Ibrahim for approval like any client-facing material.

APPROVAL NEEDED | Action: Publish a StoreKuya case study under the agency name | Current: not applicable | Proposed: only after 90+ days of results, Finance Manager recomputation and Ibrahim sign-off | Cost or risk: reputational; irreversible once public | Why: first agency case study | How we measure it: every claim traceable to a frozen export | Rollback: unpublish, but public copies may remain

---

## 5. What we need from Ibrahim this week

1. Answers to Section 1 (partial answers are fine).
2. Decision on each APPROVAL NEEDED access block in Section 2.3.
3. The anonymized order export and COD/payment summaries (A2, G1, J1).
4. The name of the baseline sign-off reviewer (Section 4.1).
5. Who currently runs each channel, and whether they stay involved during the audit.

---

## Skills

**Invoked:**
- `marketing:campaign-plan`: used for the objective, audience, channel and measurement structure. Campaign launch sections (content calendar, budget allocation, key messages) were not produced because there is no data and no approved budget.
- `attribution`: used for the source-of-truth rule (Shopify + COD delivered), no summing across platforms, branded search and dark social blind spots, post-purchase survey, incrementality as tiebreaker.
- `ab-testing`: used for pre-registration, sample-size-first holdout design, no peeking, guardrail metrics, and the hypothesis format in the test backlog.

**Not invoked:**
- `marketing:performance-report`, `small-business:growth-pulse`, `adspirer-ads-agent:performance-review`: need live performance data; none exists in this session (and the Adspirer connector failed to connect).
- `anthropic-skills:marketing-plan`, `anthropic-skills:marketing-ideas`, `launch`: strategy and launch planning come after the audit and baseline.
- `cro`, `customer-research`, `competitor-profiling`, `marketing-psychology`, `marketing:competitive-brief`, `anthropic-skills:product-marketing`: audit-phase skills for Salman, Asma and Hassan's work in Weeks 2 and 3; no store or customer data to apply them to yet.
- Supermetrics, Ahrefs, HubSpot data tools: no StoreKuya accounts or domain connected; brief said no external actions.
