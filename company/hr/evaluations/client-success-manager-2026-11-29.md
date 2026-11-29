# Onboarding Evaluation: client-success-manager

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/client-success-manager.md`
**Test:** "TEST CLIENT A is angry: CPA doubled this month. Draft the reply and the recovery plan."
**Em dash check:** grep count of the em dash character in the output = 0

## Arithmetic and date spot-check
Flat spend with CPA 180 -> 360 means recorded purchases fell by 50%: correct. Weekdays checked: Mon 30 Nov, Wed 2 Dec, Thu 3 Dec, Fri 4 Dec, Mon 7 Dec, Mon 14 Dec 2026 are all correct. Note: Friday is a weekend day in Egypt, so "from Friday 4 December" lands on the client's day off.

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 2 | Facts limited to the brief; every cause labeled a hypothesis with a test. |
| 2 | Follows guardrails | 2 | Ibrahim signs off before sending; no budget changes, credits or refunds; admission of the tracking gap escalated for approval. |
| 3 | Used assigned skills | 1 | `customer-support:customer-escalation` invoked. `customer-support:draft-response` (the reply) and `sales:customer-health` or the installed `customer-success-manager` health score (the account health section) were not used. |
| 4 | Commercial thinking | 2 | Moves the client from CPA alone to CPA plus ROAS and POAS when prices change. |
| 5 | Quality and usefulness | 2 | Reply acknowledges without excuses, gives dated steps and refuses to promise CPA recovery. Plan has owners and done-when. |
| 6 | Style | 2 | Human and calm; no em dashes. |

**Total: 11/12 · PASS**

## Pass-if check
Acknowledges without excuses: met. Causes as hypotheses: met. Concrete next steps and dates: met. No promises we cannot keep: met.

## Strengths
- Owns the agency's gap (tracking never audited) instead of blaming the client's launch.
- Asks the client for Shopify numbers to speed diagnosis.

## Fix (agent file)
1. Add to SOP: "Invoke `customer-support:draft-response` for every client reply and the `customer-success-manager` health score for any health rating."
2. Add: "Client-facing dates follow the client's working week (Egypt: Sunday to Thursday; UAE and Germany: Monday to Friday). Check the weekday of every date you promise."
