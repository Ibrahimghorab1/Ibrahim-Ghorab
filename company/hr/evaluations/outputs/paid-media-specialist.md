# Meta Account Audit: TEST CLIENT A (Egyptian Shopify footwear store)

**Prepared by:** paid-media-specialist · **For:** head-of-growth · **Date:** 2026-11-29
**Status:** Draft. No account access used, no changes made. All inputs are the four summary metrics below.

## 1. Inputs and gaps

| Metric | Value | Source |
|---|---|---|
| CTR | 0.6% (link or all clicks: not stated) | Brief |
| CPC | Rising (no values, no time window) | Brief |
| CVR | 1.1% (click to purchase assumed) | Brief |
| Frequency, retargeting | 4.2 (window not stated) | Brief |

Missing: spend, CPM, ROAS, AOV, gross margin, audience sizes, date range, attribution setting, CTR and CVR by campaign, ad-level history. Without these I cannot confirm break-even, wasted spend or which campaign drives the averages.

**Benchmarks:** I am not comparing these numbers to any industry average. I cannot confirm a current, sourced CTR, CVR or frequency benchmark for Egyptian footwear on Meta. The right comparison is the account's own trailing 30/60/90 days, plus the break-even math in section 4.

## 2. Metric chain diagnosis

CPC = CPM ÷ (1,000 × CTR). A rising CPC means either CPM is up, CTR is down, or both. We have no CPM, so the root cause is open.

| Finding | Certainty | Reasoning |
|---|---|---|
| **Retargeting saturation.** 4.2 frequency on a retargeting pool means the same small audience sees each ad repeatedly. | Highly supported | Retargeting pools are finite. High frequency on a fixed pool lifts CPM and drags CTR as people tune out. Severity depends on the window (4.2 over 7 days is far worse than over 90). |
| **Creative fatigue.** Low CTR plus rising CPC plus high frequency is the classic fatigue pattern. | Highly supported, not confirmed | Confirm by plotting CTR and CPM per ad over time against cumulative frequency. Fatigue shows as CTR falling while frequency climbs. |
| **CVR 1.1% may be a site or offer problem, not an ad problem.** | Inference | Cannot judge without AOV and margin. If CVR held steady while CTR fell, the post-click side is fine and the ads are the weakest link. |
| **Tracking reliability unknown.** Egyptian e-commerce often runs on cash on delivery, so Shopify "purchases" may include orders later refused at the door. | Inference | Reported CVR and ROAS could overstate real revenue. Check delivered-order rate before optimizing to the purchase event. |

**Weakest link (provisional):** CTR on retargeting, caused by saturation and fatigue. Fix that first, then revisit CVR once tracking is verified.

## 3. Audit checklist to run once access is granted

1. Pixel and Conversions API: both live, deduplication working, Event Match Quality per event (Events Manager).
2. Purchase event fires on order confirmation only, not on checkout start. Compare Meta purchases to Shopify orders and to delivered orders.
3. Retargeting exclusions: purchasers excluded (suggest last 30 to 180 days, set by repurchase cycle), no overlap with prospecting.
4. Audience size per retargeting ad set and frequency by 7-day window.
5. Ad-level CTR and CPM trend; count of active creatives per ad set and last refresh date.
6. Placement breakdown for CPM and CTR outliers.
7. Policy: footwear is not a special ad category. Low risk, but check any claims (for example "original", "leather") are true and any discount shown is real.

## 4. Break-even math (fill in with client data)

- Break-even CPA = AOV × gross margin (after delivery, COD fees and return cost).
- Required CVR to break even = CPC ÷ break-even CPA.
- If actual CVR (1.1%) is below required CVR, the account loses money at current CPC regardless of CTR fixes.

## 5. Test plan (one variable per test)

Sample sizes use 95% confidence (two-sided) and 80% power, calculated from the baselines given. Minimum spend = required impressions ÷ 1,000 × CPM, or required clicks × CPC, once those values are pulled.

**Test 1: Retargeting creative refresh**
- Hypothesis: Because retargeting frequency is 4.2 and CTR is 0.6%, new creative concepts (for example a try-on UGC video in Egyptian Arabic, or a product-in-use carousel) will lift retargeting CTR by 30%+ versus current ads, same audience, same offer.
- Variable: creative concept only.
- Primary metric: link CTR. Secondary: CPC, CPM. Guardrail: CPA, purchase CVR.
- Read: about 33,200 impressions per arm to detect 0.6% → 0.78%.

**Test 2: Retargeting audience split by intent**
- Hypothesis: Splitting retargeting into high intent (add to cart or checkout, last 7 days) and low intent (product view, 8 to 30 days), with purchasers excluded, will lower CPA on the high-intent segment and cut wasted impressions on the low-intent one.
- Variable: audience structure only, same creative.
- Primary metric: CPA. Secondary: frequency, CTR. Guardrail: total purchases.
- Read: at least 2 full weeks and a pre-set minimum of purchases per segment (number set once current purchase volume is known).

**Test 3: Prospecting hook test**
- Hypothesis: A stronger first 3 seconds (problem hook such as comfort or sizing worry, versus current product-only opening) will raise prospecting CTR, feeding fresher users into retargeting and reducing pool saturation.
- Variable: opening hook, same body and offer.
- Primary metric: link CTR. Secondary: thumb-stop rate (3-second views ÷ impressions). Guardrail: CVR.
- Read: about 33,200 impressions per arm for a 30% CTR lift.

**Test 4: Post-click trust signal (hand to SEO & Web for CRO)**
- Hypothesis: Showing delivery time, COD availability and exchange policy near the add-to-cart button (only what the client really offers) will lift CVR.
- Variable: one PDP element.
- Primary metric: purchase CVR. Guardrail: delivered-order rate.
- Read: about 18,000 sessions per arm for 1.1% → 1.43% (30% lift), or about 7,000 per arm for a 50% lift. If traffic is lower, test only bold changes.

Do not stop any test early on a platform "winning" label before the planned sample is reached.

## 6. Change log (proposed, nothing applied)

| What | Why | Expected effect | How we measure |
|---|---|---|---|
| Add purchaser exclusion to retargeting | Stops paying to reach buyers | Lower frequency, lower waste | Frequency, CPA |
| Launch Test 1 and Test 3 creatives | Fatigue and saturation | CTR up, CPC down | Per test above |
| Restructure retargeting (Test 2) | Intent-based spend | CPA down | CPA by segment |

## 7. For Ibrahim to approve (gated)

1. Launch new ad sets and creatives for Tests 1 to 3 (spends money).
2. Pause the current retargeting ads with the lowest CTR once Test 1 replacements are live.
3. Test budget split per arm, sized after CPM and CPC are pulled.

Creative production for Tests 1 and 3 starts only after Ibrahim issues the ad creation brief.

## 8. Handoffs

- analytics-tracking-specialist: CAPI, deduplication, COD delivered-order reconciliation.
- creative-director: briefs for Tests 1 and 3 once approved.
- seo-web-specialist: Test 4.

## Skills used
`ads-meta` (audit framework and cold-start evidence rules), `ab-testing` (hypothesis format, sample size method, readout rules). Supermetrics and Adspirer were not used: no test account data exists and the Adspirer connector is not reachable in this session.
