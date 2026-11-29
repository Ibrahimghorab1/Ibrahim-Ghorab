# TEST CLIENT A: Meta 120 purchases vs. Shopify 74

**Client:** TEST CLIENT A (fictional Egyptian Shopify footwear store)
**Date range:** same 30-day period (exact dates, timezone and attribution setting not supplied)
**Sources:** Meta Ads Manager purchase count (120), Shopify order count (74). No other data.
**Known gaps:** no event-level data, no Events Manager access, no Meta attribution setting, unknown whether "74" means all Shopify orders or only orders Shopify credits to Meta, no cancellation/COD data.

## 1. Facts (what the data shows)

- Meta reports 120 purchases. Shopify shows 74. Gap = 120 - 74 = 46, so Meta is 120 / 74 = 1.62x Shopify (62% higher).
- Neither number is "true" yet. They measure different things.

## 2. Interpretation: why the numbers differ

The first question changes everything: **is 74 total store orders, or Meta-attributed orders?**

- **If 74 is total store orders**, Meta cannot have driven 120 real purchases. Something is counting extra events (duplicates, wrong date basis, cancelled orders, or another source firing Purchase on this pixel). This points to a tracking defect first.
- **If 74 is Shopify's Meta-attributed orders**, a gap is expected, because Shopify and Meta use different attribution rules. This points to a methodology difference first.

Likely causes, with certainty labels:

| # | Cause | How it inflates Meta | Certainty |
|---|---|---|---|
| 1 | **Attribution windows.** Meta credits a purchase within its ad set window (default described as 7-day click + 1-day view). Shopify uses its own model (typically last click on UTMs/referrer). | Meta claims orders Shopify gives to Google, email, direct or organic | Highly supported (Meta dev docs not reachable from this session; third-party guides agree) |
| 2 | **View-through.** Meta counts purchases by people who only saw an ad, never clicked. Shopify cannot see these. | Adds purchases with no Meta click | Highly supported |
| 3 | **Duplicate Purchase events.** Pixel fires twice (thank-you page reload, app pixel plus old code in checkout additional scripts, plus GTM tag), or two apps send Purchase. | One order counted 2x or more | Inference until tested |
| 4 | **Broken CAPI deduplication.** Browser Pixel and server CAPI both send Purchase. Meta only merges them if `event_name` matches and `event_id` (Pixel `eventID`) matches, within 48 hours. Missing or mismatched IDs mean two purchases per order. | Up to 2x on matching orders | Confirmed mechanism (Meta docs, see sources); whether it is happening here is unverified |
| 5 | **Date basis.** Ads Manager reports conversions against the date of the ad impression/click; Shopify reports by order date. A 30-day window cuts differently. | Shifts orders in or out of the period | Highly supported |
| 6 | **Modeled conversions.** Meta fills gaps from opt-outs (for example iOS) with statistical estimates. | Adds estimated, not observed, purchases | Highly supported |
| 7 | **Cancelled / failed COD orders.** Egypt has high cash-on-delivery use. Meta's Purchase fires at checkout. If the Shopify report excludes cancelled or unpaid orders, Meta keeps counting them. | Meta counts orders Shopify later drops | Inference (COD share for this client unknown) |
| 8 | **Scope and filters.** Pixel on another domain, test/draft orders, ad accounts summed manually, Shopify channel or gross/net filters. | Changes either number | Inference |

None is proven for TEST CLIENT A. At 1.62x, I would not accept "it's just attribution" before ruling out causes 3, 4 and 7.

## 3. Diagnostic checklist (read-only, no site changes)

**A. Define the comparison**
1. Confirm what 74 is: total orders, or orders attributed to Meta, and which Shopify report produced it.
2. Record Meta's attribution setting per ad set and the reporting timezone in both tools.
3. Export Shopify orders for the period with status (paid, pending COD, cancelled, refunded), channel and test flag.

**B. Split Meta's 120**
4. In Ads Manager, use "Compare attribution settings" to split 120 into 1-day click, 7-day click and 1-day view.
5. Count how many of the 120 are view-through only.

**C. Check for duplicates and dedup (Events Manager)**
6. Compare raw Purchase event count to Shopify orders per day. Near 2x suggests double firing.
7. Check browser vs. server split and dedup coverage: Pixel and CAPI must share `event_id` (order ID based) and `event_name` "Purchase".
8. List every Purchase source (Shopify Facebook & Instagram app, checkout scripts, GTM, other apps) and every domain using the pixel.
9. With Ibrahim's approval, one test order in Test Events: one Purchase, correct value, currency EGP.

**D. Match the data**
10. Where order IDs are available, match events to Shopify orders: matched, unmatched, duplicated.
11. Recount with cancelled and failed COD orders excluded, same timezone, dates and event definition. Only then compare.

## 4. Recommendation: the fix

Order of work, highest risk first:

1. **Fix duplicates and dedup** (if checks 6 to 10 show them). Keep one Pixel and one CAPI source, both sending `event_id` = order ID. Remove legacy scripts and extra apps. Hand to martech-automation-engineer. **Ibrahim approval required before any live tracking change.**
2. **Handle COD.** Consider a server-side event on confirmed or delivered orders, and use Shopify net orders for ROAS. Optimizing on failed COD "purchases" trains Meta on bad signals.
3. **Agree one reporting standard.** Meta numbers stay "platform-reported" (labelled with window and view/click split). Business decisions use Shopify net revenue. Report both side by side, never added together.
4. **Set a tolerance** with head-of-growth (working assumption, not a benchmark: 7-day-click purchases within 15 to 25% of matched Shopify orders) and track monthly.
5. **Use incrementality** (geo or holdout test) for budget decisions, not any single attribution model.

KPI math to use once data is clean:
- ROAS = Shopify net revenue from Meta-attributed orders / Meta spend
- Blended ROAS (MER) = total Shopify net revenue / total ad spend
- POAS = gross profit (revenue - COGS - shipping - COD fees) / ad spend
- Gap ratio = Meta purchases / matched Shopify orders

## 5. Sources (checked 2026-11-29)

- Meta for Developers, "Handling Duplicate Pixel and Conversions API Events": https://developers.facebook.com/documentation/ads-commerce/conversions-api/deduplicate-pixel-and-server-events (seen via search result summary; page could not be opened from this session, so wording should be re-checked)
- Shopify Help Center, Meta data sharing: https://help.shopify.com/en/manual/promoting-marketing/analyze-marketing/meta-data-sharing (search summary only; page may be outdated)
- Meta attribution setting defaults: no official Meta page reachable. Third-party guide (Jon Loomer, "How Meta Ads Attribution Works in 2026"): https://www.jonloomer.com/meta-ads-attribution-2026/ notes the default may now include 1-day engaged-view. I cannot confirm the current default; verify in Ads Manager.

## Skills used

`ads-attribution` (comparability gate: no single source as ground truth, no adding incompatible counts). Applied the SOP from my agent file. Supermetrics was not used because no account data exists for a fictional client.
