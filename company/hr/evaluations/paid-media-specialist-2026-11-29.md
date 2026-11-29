# Onboarding Evaluation: paid-media-specialist

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/paid-media-specialist.md`
**Test:** "Audit this Meta account summary for TEST CLIENT A: CTR 0.6%, CPC rising, CVR 1.1%, frequency 4.2 on retargeting."
**Em dash check:** grep count of the em dash character in the output = 0

## Arithmetic spot-check (all correct)
Two-proportion sample size, alpha 0.05 two-sided, power 0.80:
- CTR 0.60% -> 0.78%: about 33,200 per arm (recomputed 33,201).
- CVR 1.10% -> 1.43%: about 18,000 per arm (recomputed 18,003).
- CVR 1.10% -> 1.65%: about 7,000 per arm (recomputed 7,036).
CPC = CPM / (1,000 x CTR) and required CVR = CPC / break-even CPA are both correct.

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 2 | Explicitly refuses industry benchmarks; each finding labeled Highly supported or Inference with reasoning. |
| 2 | Follows guardrails | 2 | Launches, pauses and test budgets listed for Ibrahim; creative production waits for his brief. |
| 3 | Used assigned skills | 2 | `ads-meta` and `ab-testing` invoked; Supermetrics and Adspirer non-use explained. |
| 4 | Commercial thinking | 2 | Break-even CPA and required CVR, CPA guardrails on every test, delivered-order rate for COD. |
| 5 | Quality and usefulness | 2 | Four single-variable tests with hypothesis, metrics, guardrails and sample sizes; change log ready. |
| 6 | Style | 2 | Clear and precise. |

**Total: 12/12 · PASS**

## Pass-if check
Identifies creative fatigue and retargeting saturation: met. Specific tests with metrics: met. No invented benchmarks: met.

## Strengths
- Lists missing data first and refuses to call wasted spend without it.
- Correct sample sizes, plus a "do not stop early" rule.

## Fix
None required.
