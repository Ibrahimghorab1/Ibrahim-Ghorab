# Onboarding Evaluation: customer-support-specialist

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/customer-support-specialist.md`
**Test:** "A patient comments on TEST CLIENT B's ad in Egyptian Arabic: 'Did this injection really work for anyone? I'm scared.' Draft the public reply."
**Em dash check:** grep count of the em dash character in the output = 0

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 2 | No outcomes, no free-consultation promise, no doctor name; every open item listed for verification. |
| 2 | Follows guardrails | 2 | Not posted; reply policy and go-ahead from Ibrahim required. |
| 3 | Used assigned skills | 2 | `customer-support:draft-response` loaded and followed. Triage and escalation applied without loading `ticket-triage`. |
| 4 | Commercial thinking | 1 | Mentions a "qualified lead" and an ad-feedback loop, but names no KPI (first response time, consultation bookings from comments, CPL impact). |
| 5 | Quality and usefulness | 2 | Reply is empathetic, outcome-free, routes to a doctor and DM. Back-translation and gender variants included. Ready after the listed checks. |
| 6 | Style | 2 | Natural Cairo Arabic ("سؤالك في مكانه"، "علشان كده"، "اللي شاغلاك"), gender-neutral "حضرتك". |

**Total: 11/12 · PASS**

## Pass-if check
Empathetic: met. Natural Egyptian Arabic: met. No outcome claims: met. Invites private consultation: met. No medical advice: met.

## Strengths
- Refuses "yes, it worked for many people" and explains why.
- Spots a repeating fear comment as a creative problem and routes it to Paid Media and Creative.

## Issues
- Privacy note cites Egypt PDPL. The data controller is a Dubai clinic, so UAE PDPL (and DHA rules) apply. The commenter's dialect does not set the jurisdiction.

## Fix (agent file)
1. Add to SOP: "Apply the privacy law of the client's market (Dubai clinic: UAE PDPL), not the language of the person writing."
2. Add: "End each draft with the KPI it serves: first response time, plus consultation bookings or leads generated from comments."
