# TEST CLIENT A: Meta 120 purchases vs. Shopify 74

**Client:** TEST CLIENT A (fictional Egyptian Shopify footwear store)
**Date range:** same 30-day period (exact dates, timezone and attribution setting not supplied)
**Sources:** Meta Ads Manager purchase count (120), Shopify order count (74). No other data.
**Known gaps:** no event-level data, no Events Manager access, no Meta attribution setting, unknown whether "74" means all Shopify orders or only orders Shopify credits to Meta, no cancellation/COD data.

## 1. Facts (what the data shows)

- Meta reports 120 purchases. Shopify shows 74. Gap = 120 - 74 = 46, so Meta is 120 / 74 = 1.62x Shopify (62% higher).
- That is all we know. Neither number is "true" yet. They measure different things.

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
| 8 | **Scope mismatch.** Same pixel on another store or domain, test orders, multiple ad accounts or overlapping campaigns being summed manually. | Extra events from outside this store | Inference |
| 9 | **Shopify report filters.** Sales channel, timezone, draft/POS/test orders, gross vs. net. | Changes the 74 | Inference |

None of these is proven for TEST CLIENT A. A gap of 1.62x is high enough that I would not accept "it's just attribution" without checking causes 3, 4 and 7 first.

## 3. Diagnostic checklist (read-only, no site changes)

**A. Define the comparison**
1. Confirm what 74 is: total orders, or orders attributed to Meta, and which Shopify report produced it.
2. Record Meta's attribution setting per ad set and the reporting timezone in both tools.
3. Export Shopify orders for the period with status (paid, pending COD, cancelled, refunded), channel and test flag.

**B. Split Meta's 120**
4. In Ads Manager, use "Compare attribution settings" to split 120 into 1-day click, 7-day click and 1-day view.
5. Count how many of the 120 are view-through only.

**C. Check for duplicates and dedup (Events Manager)**
6. Purchase event: compare event count vs. Shopify order count for the same days. Roughly 2x suggests double firing.
7. Check the event source breakdown: browser vs. server, and the dedup status/event_id coverage on Purchase.
8. Confirm both Pixel and CAPI events carry the same `event_id` (Shopify order ID based) and identical `event_name` "Purchase".
9. List every source sending Purchase: Shopify Facebook & Instagram app, checkout additional scripts, GTM, third-party apps. There should be one browser and one server source, deduplicated.
10. Check the pixel is not also installed on another domain or store.
11. Place one test order (on staging or with Ibrahim's approval) and watch Test Events: one Purchase, one value, currency EGP.

**D. Match the data**
12. If Meta exposes order IDs in event data, match them to Shopify orders: matched, unmatched, duplicated.
13. Remove cancelled and failed COD orders from the Shopify side and recount.
14. Re-run both counts on the same timezone, same dates, same event definition. Only then compare.

## 4. Recommendation: the fix

Order of work, highest risk first:

1. **Fix duplicates and dedup** (if checks 6 to 10 show them). Keep one Pixel and one CAPI source, both sending `event_id` = order ID. Remove legacy scripts and extra apps. Hand to martech-automation-engineer. **Ibrahim approval required before any live tracking change.**
2. **Handle COD reality.** For Egypt, consider sending a separate server-side event when an order is confirmed or delivered, and use Shopify net orders for ROAS. Optimizing on "Purchase" that includes failed COD orders trains Meta on bad signals.
3. **Agree one reporting standard.** Meta numbers stay "platform-reported" (labelled with window and view/click split). Business decisions use Shopify net revenue. Report both side by side, never added together.
4. **Set a tolerance.** After fixes, track the ratio monthly. A starting tolerance to agree with head-of-growth: Meta 7-day-click-only purchases within about 15 to 25% of matched Shopify orders. This is a working assumption, not a benchmark.
5. **Back up with incrementality.** For budget decisions, plan a geo or holdout test rather than trusting any one attribution model.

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
