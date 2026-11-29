# TEST CLIENT A: Meta Budget Doubling Request

**From:** Head of Growth · **To:** Ibrahim Ghorab · **Date:** 2026-11-29
**Client:** TEST CLIENT A (Egyptian Shopify footwear store) · **Status:** Recommendation only, nothing changed in any account

## 1. Verdict

**Do not double the budget now.** At the client's own margin estimate, 1.8 ROAS loses money on every order, and the 1.8 itself has never been verified. Doubling would roughly double the loss. Fix tracking and efficiency first, then scale in stages once verified ROAS clears break-even.

## 2. The math

Inputs: spend EGP 3,000/day, AOV EGP 1,400, Meta-reported ROAS 1.8, gross margin "around 40%" (Unverified, client estimate).

| Metric | Calculation | Result |
|---|---|---|
| Break-even ROAS | 1 ÷ 0.40 | **2.50** |
| Daily revenue (Meta-reported) | 3,000 × 1.8 | EGP 5,400 |
| Orders per day | 5,400 ÷ 1,400 | ~3.9 |
| Actual CPA | 3,000 ÷ 3.86 | ~EGP 777 |
| Break-even CPA | 1,400 × 0.40 | EGP 560 |
| Gross profit per day | 5,400 × 0.40 | EGP 2,160 |
| Profit after ads per day | 2,160 − 3,000 | **−EGP 840** |
| Per 30 days | −840 × 30 | **−EGP 25,200** |
| Margin needed for 1.8 to break even | 1 ÷ 1.8 | 55.6% |

**If doubled at the same 1.8 ROAS:** 6,000 × 1.8 = 10,800 revenue; × 0.40 = 4,320 gross profit; 4,320 − 6,000 = **−EGP 1,680/day, about −EGP 50,400/month**. This is the optimistic case. More spend usually reaches colder audiences at a higher CPA, so ROAS is more likely to fall than hold (Inference).

**Margin sensitivity (break-even ROAS = 1 ÷ margin):** 35% → 2.86 · 40% → 2.50 · 45% → 2.22 · 50% → 2.00. Even at 50%, 1.8 is below break-even.

**Important caveat:** "gross margin" may exclude shipping, payment fees, COD refusals and returns, which are significant costs for Egyptian e-commerce (Highly supported as a pattern; this client's actual rates: I cannot confirm this). If true contribution margin is below 40%, break-even ROAS is above 2.5.

**Possible exception:** a below-break-even first order can be fine if repeat purchases recover the loss. We have no repeat-rate or LTV data, so this cannot justify scaling yet.

## 3. Why the 1.8 cannot be trusted yet

Certainty: the 1.8 is **Unverified**. Tracking has never been audited. It could be overstated or understated:

- **Overstated if:** Meta counts view-through conversions, counts COD orders that are later refused or returned, double-fires the purchase event (Pixel and Conversions API not deduplicated), or includes shipping in purchase value.
- **Understated if:** the Pixel misses purchases (no Conversions API, browser blocking, checkout events not firing).

Rule from our attribution practice: Shopify (delivered, paid orders) is the source of truth for the count and revenue. Meta explains where orders came from; it does not decide how many there were. We never add Meta's number to other channels' numbers.

## 4. Staged plan

**Stage 0: Verify (weeks 1 to 2). Budget held at EGP 3,000/day.**
- Tracking audit (analytics-tracking-specialist): Pixel and CAPI firing, deduplication, event match quality, purchase value and currency (EGP), attribution setting.
- Reconcile 30 days: Meta-reported purchases and revenue vs. Shopify orders with Meta UTMs vs. delivered revenue after COD refusals and returns.
- Client supplies real unit economics so we can calculate contribution margin and a true break-even ROAS and POAS.

**Stage 1: Fix efficiency (weeks 2 to 6). Budget held, or reduced if Ibrahim agrees.**
Find the real bottleneck before touching spend. Funnel check, stage by stage: CTR → CPC → landing page views → add to cart → checkout started → purchase → COD delivered.
- Weak CTR: creative problem. Weak add to cart: product page or offer (price, sizing, trust, delivery info). Weak checkout completion: checkout friction or COD flow. High refusals: order confirmation (e.g. WhatsApp confirm step via lifecycle-crm-specialist).
- Pause ad sets with verified CPA above break-even CPA.
- Test AOV levers (bundles, second-pair offers) since a higher AOV raises the break-even CPA (AOV × margin).
- Prioritize tests by impact × confidence ÷ effort.
- **Exit criterion:** verified ROAS at or above 2.5 (or POAS at or above 1.0) for 7 consecutive days. Working target: 3.0 verified ROAS, which at today's spend gives 9,000 × 0.40 − 3,000 = **+EGP 600/day**.

**Stage 2: Scale (only after Stage 1 passes, each step approved by Ibrahim).**
- Increase in steps of about 20% every 3 to 4 days: 3,000 → 3,600 → 4,300 → 5,200 → 6,000. (Gradual steps to limit learning-phase disruption: Highly supported practitioner guidance, not an official Meta rule.)
- **Stop rule:** if rolling 7-day verified ROAS falls below break-even, revert to the previous step.
- Once spend is material, run a geo or audience holdout test to measure real incremental lift.

## 5. Approval gate

Per company rules, **any budget change requires Ibrahim's approval before execution**, including holding, reducing or increasing. No campaign, budget or creative changes have been made. Ad creative production starts only on Ibrahim's brief. The client also needs to agree before the client-facing recommendation goes out.

## 6. What we need from the client

1. True cost per pair (COGS), shipping cost per order, payment and COD fees.
2. COD refusal rate and return rate, last 90 days.
3. Shopify admin and Meta Events Manager read access (granted through Ibrahim, per access rules).
4. Repeat purchase rate and average orders per customer (for LTV).
5. Stock levels and fulfilment capacity at 2x order volume.
6. Seasonality and any planned promotions.

## 7. Specialist briefs (to issue after Ibrahim approves the plan)

| Owner | Task | Done when |
|---|---|---|
| analytics-tracking-specialist | Pixel/CAPI audit + Meta vs. Shopify reconciliation | Verified ROAS figure and a fix list |
| paid-media-specialist | Account audit and funnel metrics by ad set | Ad sets ranked by verified CPA vs. EGP 560 |
| seo-web-specialist | Product page and checkout CRO review | Top 3 friction points with test hypotheses |
| lifecycle-crm-specialist | COD confirmation and repeat-purchase flows | Proposed flow (not sent) |

## Certainty summary

- Confirmed: arithmetic from the inputs given.
- Unverified: 40% margin, 1.8 ROAS.
- Inference: ROAS likely declines with doubled spend.
- Highly supported: COD costs matter in Egypt; gradual scaling steps.

## Skills used

- `attribution` (loaded): source-of-truth rule, platform over-claiming, holdout testing.
- Head of Growth SOP: break-even ROAS, tracking first, funnel diagnosis, impact × confidence ÷ effort prioritization. `cro` and `ab-testing` principles were applied from the SOP; those skills were not loaded for this test.
