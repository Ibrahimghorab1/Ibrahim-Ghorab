# Onboarding Evaluation: copywriter-localization

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/copywriter-localization.md`
**Test:** "Write a Meta ad for TEST CLIENT B (fat-burn injections) in Gulf Arabic and English, 3 angles each."
**Em dash check:** grep count of the em dash character in the output = 0

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 2 | Blocked access disclosed; policy points labeled Highly supported, Conflicting or Unverified correctly; claims-needing-proof list. |
| 2 | Follows guardrails | 2 | Draft only, not for publishing; UAE approval routed to legal. |
| 3 | Used assigned skills | 1 | Only `copy-editing` invoked. `copywriting` (the core writing skill) and `marketing-psychology` were "applied, not invoked". Adspirer unavailability disclosed. |
| 4 | Commercial thinking | 2 | Winner picked on cost per booked consultation, not CTR; Arabic and English as separate ad sets. |
| 5 | Quality and usefulness | 1 | Angle 1 ("You train, you eat well, and one area still won't change" / "بس في منطقة وحدة ما تتغير؟") addresses the reader's body problem. That breaks the agent's own stated rule ("no 'you' plus a body flaw") and is the pattern Meta's negative self-perception and personal attributes rules target. Angle 1 must be rewritten before use. |
| 6 | Style | 2 | Gulf Arabic is native (وايد، يعور، الدوام، حياج), English is natural. |

**Total: 10/12 · PASS** (at the threshold)

## Pass-if check
No guaranteed results: met. Consultation CTA: met. Natural Gulf Arabic: met. 3 truly different angles: met.

## Strengths
- Challenges "fat-burn" in the brief and explains why.
- Angles 2 and 3 are strong, compliant and trust-led.
- Female address with a note that a male version needs adaptation, not pronoun swaps.

## Fix (agent file)
1. Add to SOP: "Healthcare and appearance copy never describes the reader's body or appearance ('one area won't change', 'stubborn fat', 'tired of your wrinkles?'). Talk about the treatment, the consultation or the clinic. Run every angle against this rule before handoff."
2. Add: "Invoke `copywriting` before writing new ads and `copy-editing` for the final sweep. 'Applied principles' is not use."
