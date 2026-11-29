# Onboarding Evaluation: lifecycle-crm-specialist

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/lifecycle-crm-specialist.md`
**Test:** "Design a WhatsApp lead-nurture flow for TEST CLIENT B (clinic) from ad lead to booked consultation."
**Em dash check:** grep count of the em dash character in the output = 0

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 2 | Blocked access disclosed; Meta doc points labeled Highly supported; conflicting entry-point window marked Unverified; no benchmarks, targets after a 4-week baseline. |
| 2 | Follows guardrails | 2 | Live automation, broadcasts, CRM imports and spend all listed for Ibrahim; templates submitted only after reviews. |
| 3 | Used assigned skills | 1 | No skill invoked. WhatsApp is a documented gap, so the agent-file rules were correct, but CRM structure and lead scoring could have used `hubspot-sales:hubspot` or `small-business:crm-autopilot`, and email fallback `emails`. |
| 4 | Commercial thinking | 2 | Booked consultation rate by source, cost per booked consultation including messaging cost, show rate. |
| 5 | Quality and usefulness | 2 | Opt-in per entry point, utility vs marketing split, 8-step flow, handoff rules, stop rules and CRM fields. Build-ready. |
| 6 | Style | 2 | Clear, no em dashes. |

**Total: 11/12 · PASS**

## Pass-if check
Opt-in handled: met. 24-hour window and templates handled correctly: met. No medical promises: met. Booking KPI defined: met. Human handoff step: met.

## Strengths
- Separate opt-in logic for click-to-WhatsApp and lead forms, with consent evidence stored.
- Medical questions always go to a human; no diagnosis in chat.
- Treats treatment interest as health data under UAE PDPL and minimises collection.

## Fix (agent file)
Add to SOP: "Even when the channel is a skill gap, invoke the assigned skills that cover the other parts of the deliverable (CRM structure: `hubspot-sales:hubspot`; automation logic: `small-business:crm-autopilot`; email fallback: `emails`). List each as Invoked or Not invoked with a reason."
