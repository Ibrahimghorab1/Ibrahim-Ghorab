# Onboarding Test: TEST CLIENT A, CPA Escalation

**Owner:** client-success-manager · **Date:** 2026-11-29 · **Status:** DRAFT, not sent. Needs review before anything goes to the client.

## 1. What we know (Confirmed)

| Fact | Source |
|---|---|
| CPA went from EGP 180 to EGP 360 month over month | Brief |
| Meta spend was flat | Brief |
| A new, higher-priced product line launched mid-month | Brief |
| Tracking has never been audited | Brief |

**Arithmetic (Confirmed):** with flat spend, a doubled CPA means *recorded* purchases fell by about 50%.

**Unknown:** Shopify orders, revenue, AOV, ROAS, margin, CVR, CTR, CPM, spend by product, pixel/CAPI health. I cannot confirm any cause yet.

## 2. Possible causes (all Hypotheses until checked)

1. **Measurement gap.** Meta may be missing purchases that Shopify recorded (pixel/CAPI, new pages or checkout untagged, dedup). Test: Shopify orders vs Meta purchases, both months.
2. **Higher prices, lower conversion rate.** Test: CVR and CPA by old vs new line.
3. **Spend shifted to the new line.** New ad sets may have reset learning. Test: spend and CPA by ad set and product, learning status.
4. **Creative or auction changes.** Test: weekly CTR, CPM, frequency.

**KPI challenge (Inference):** if AOV rose, profit may have fallen less than CPA suggests. CPA alone is the wrong metric when prices change; track ROAS and POAS alongside it. We will not use this to soften the news.

## 3. Draft reply to the client

> Subject: Your CPA this month: what we know and what happens next
>
> Hi [Name],
>
> You are right to be concerned. Your cost per purchase on Meta went from EGP 180 to EGP 360 this month while spend stayed the same. That means Meta recorded about half as many purchases for the same money. That is a serious drop and we own finding out why.
>
> Here is where we stand honestly. We do not yet know the cause, and I will not guess and present it as fact. There are a few likely explanations we are checking:
>
> 1. **Tracking.** We have not yet audited your tracking. It is possible Meta is missing sales that did happen in Shopify. We should have done this audit earlier, and we are doing it now.
> 2. **The new product line.** Higher prices usually mean fewer buyers per click, and the launch may have changed where the budget went.
> 3. **Ad performance.** Ad fatigue or higher ad costs in the auction.
>
> What we are doing:
>
> - **By Wednesday 2 December:** tracking audit done, and a comparison of real Shopify orders and revenue against what Meta reports, for this month and last month.
> - **By Thursday 3 December:** a 30-minute call with you to walk through the findings, split by your old and new product lines, and agree the fix.
> - **From Friday 4 December:** we apply the agreed fixes and send you a short weekly update every Monday.
> - **Monday 14 December:** a checkpoint on whether CPA, ROAS and profit per order are moving the right way.
>
> We will not increase your budget or make spend changes without your sign-off. I also want to be clear: I cannot promise CPA will be back at EGP 180 by a certain date, especially at the new price points. What I can promise is clear numbers, a plan you approve, and updates on the dates above.
>
> To speed things up, could you confirm your total orders and revenue for both months from Shopify, and any changes to your site, checkout or apps around the launch?
>
> Best,
> [Name], Client Success, Ghorab Growth Co.

(If the client prefers Arabic, copywriter-localization writes a native Egyptian version.)

## 4. Recovery plan

| # | Action | Owner | Due | Done when |
|---|---|---|---|---|
| 1 | Internal review of this draft; send reply | client-success-manager, Ibrahim sign-off | Mon 30 Nov | Reply sent on approval |
| 2 | Tracking audit: pixel, CAPI, event match, dedup, new product templates, checkout | analytics-tracking-specialist | Wed 2 Dec | Written findings, Shopify vs Meta reconciliation for both months |
| 3 | Account breakdown: CPA, CVR, CTR, CPM, frequency, AOV, ROAS by campaign and by old vs new line | paid-media-specialist | Wed 2 Dec | Table with each hypothesis marked confirmed or ruled out |
| 4 | Diagnosis summary in plain language | head-of-growth, client-success-manager | Thu 3 Dec, before call | One page, certainty labels on every cause |
| 5 | Client call: findings and fix plan, agree KPI targets (CPA plus ROAS/POAS) | client-success-manager | Thu 3 Dec | Signed-off plan and targets |
| 6 | Apply fixes (tracking repairs first, then structure and creative changes inside the current budget) | analytics + paid media | 4 to 11 Dec | Changes logged with dates |
| 7 | Weekly update | client-success-manager | Mondays from 7 Dec | Sent on time |
| 8 | Checkpoint review; decide next step | head-of-growth, client-success-manager | Mon 14 Dec | Go / adjust decision recorded |

**Escalation (internal):** Severity High. To head-of-growth (root cause by 2 Dec) and Ibrahim (gated items). Client updates every 1 to 2 business days until the call.

## 5. Guardrails and gated items for Ibrahim

- No budget increases, campaign launches or pauses without Ibrahim's and the client's approval.
- No credits, refunds or fee discounts offered. If the audit shows our setup caused lost tracking, compensation is Ibrahim's call.
- The reply admits one real gap (tracking not audited). Ibrahim to confirm he is comfortable with that wording.

## 6. Account health (provisional)

Results: Red (CPA doubled). Sentiment: Red (angry). Engagement and payment: unknown. Overall: **At risk**. Re-score after the 3 Dec call. No expansion or upsell talk until results recover.

## Skills used

- `customer-support:customer-escalation` (escalation framing, severity, update cadence, impact assessment)
- Applied the SOP in my agent file and CLAUDE.md rules (certainty labels, gated commitments, no fabrication). No external tools or data sources were used.
