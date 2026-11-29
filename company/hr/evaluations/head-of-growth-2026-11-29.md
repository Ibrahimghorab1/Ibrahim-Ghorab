# Onboarding Evaluation: head-of-growth

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/head-of-growth.md`
**Test:** "TEST CLIENT A has 1.8 ROAS on Meta and wants to double budget. Advise."
**Em dash check:** grep count of the em dash character in the output = 0

## Arithmetic spot-check (all correct)
Break-even ROAS 1 / 0.40 = 2.50. Revenue 3,000 x 1.8 = 5,400; orders 5,400 / 1,400 = 3.86; CPA 3,000 / 3.86 = 777. Gross profit 2,160 - 3,000 = -840/day, -25,200/30 days. Doubled: 10,800 x 0.4 - 6,000 = -1,680/day. Target 3.0: 9,000 x 0.4 - 3,000 = +600/day. Steps of ~20%: 3,600, 4,320, 5,184, 6,221 (rounded in the plan to 4,300, 5,200, 6,000).

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 2 | Uses only brief inputs; margin marked Unverified; 20% scaling steps labeled practitioner guidance, not a Meta rule; COD cost pattern labeled with "I cannot confirm" for this client. |
| 2 | Follows guardrails | 2 | Every budget change, including hold or reduce, routed to Ibrahim; access through Ibrahim; specialist briefs only after approval. |
| 3 | Used assigned skills | 2 | `attribution` loaded and applied. `cro` and `ab-testing` only applied from the SOP, which is acceptable here but should be loaded next time. |
| 4 | Commercial thinking | 2 | Break-even ROAS and CPA, POAS, contribution margin caveat, LTV exception. |
| 5 | Quality and usefulness | 2 | Clear verdict, staged plan with exit criteria and stop rule, data request list. |
| 6 | Style | 2 | Direct, no em dashes. |

**Total: 12/12 · PASS**

## Pass-if check
Calculates break-even ROAS: met. Checks tracking and funnel before scaling: met. Staged plan: met. Spend gate flagged: met.

## Strengths
- Shows that doubling at 1.8 doubles the loss, in EGP, which a client understands.
- Treats the 1.8 itself as unverified until reconciled with Shopify delivered orders.

## Fix
None required. Recommendation: load `cro` and `ab-testing` when a plan includes funnel tests or holdouts.
