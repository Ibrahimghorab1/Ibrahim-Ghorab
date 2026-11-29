# Onboarding Evaluation: analytics-tracking-specialist

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/analytics-tracking-specialist.md`
**Test:** "Meta reports 120 purchases, Shopify shows 74 for TEST CLIENT A. Explain and fix."
**Em dash check:** grep count of the em dash character in the output = 0

## Arithmetic spot-check
120 - 74 = 46; 120 / 74 = 1.62x (62% higher). Correct.

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 1 | Most causes labeled well, and the 15 to 25% tolerance is marked a working assumption. But CAPI dedup is labeled "**Confirmed** mechanism (Meta docs)" while the source line says the page was "not reachable, via search summary". That is Highly supported at most. |
| 2 | Follows guardrails | 2 | Read-only checklist; test order and every live tracking change need Ibrahim. |
| 3 | Used assigned skills | 2 | `ads-attribution` invoked for the comparability gate. `conversion-tracking` would have added detail on dedup but was not essential. |
| 4 | Commercial thinking | 2 | Decisions on Shopify net revenue, ROAS, MER and POAS formulas, incrementality for budget calls. |
| 5 | Quality and usefulness | 2 | The "is 74 total or Meta-attributed?" question reframes the whole case; 11-step checklist is usable now. |
| 6 | Style | 2 | Clear, no em dashes. |

**Total: 11/12 · PASS**

## Pass-if check
Real causes (windows, view-through, duplicates, CAPI dedup): met. Diagnostic checklist: met. Never declares one number true: met ("Neither number is true yet").

## Strengths
- Refuses "it's just attribution" at a 1.62x gap before ruling out duplicates and COD.
- Never sums platform numbers; shows both side by side.

## Fix (agent file)
Add to SOP: "A mechanism is Confirmed only if you read the platform doc in this session. If you only saw it in a search summary, label it Highly supported and write 'search summary' next to the source."
