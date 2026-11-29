# Onboarding Evaluation: finance-manager

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/finance-manager.md`
**Test:** "TEST CLIENT A pays EGP 40,000/month. We spend 30 hours at an internal cost of EGP 600/hour plus EGP 3,000 in tools. Is the client profitable?"
**Em dash check:** `grep -c "(em dash)"` = 0

## Arithmetic spot-check
| Item | Output | Evaluator check | Result |
|---|---|---|---|
| Direct cost at 30 h | EGP 21,000 | 30 x 600 + 3,000 = 21,000 | Correct |
| Margin at 30 h | 47.5% | 19,000 / 40,000 = 47.5% | Correct |
| Direct cost at 40 h | EGP 27,000 | 40 x 600 + 3,000 = 27,000 | Correct |
| Margin at 40 h | 32.5% | 13,000 / 40,000 = 32.5% | Correct |
| Hours to stay at 45% | 31.67 | 19,000 / 600 = 31.67 | Correct |
| Fee for 45% at 40 h | EGP 49,091 | 27,000 / 0.55 = 49,090.91 | Correct |
| Overage floor | EGP 1,091 | 600 / 0.55 = 1,090.91 | Correct |

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 2 | Every input has a source and a certainty label. Assumptions are explicit (EGP 600 may not be fully loaded, tools may be shared, VAT excluded, overheads excluded), and the overhead point is labeled Inference. One label overstates: the 45% target is "Confirmed (company target)", but no company file sets a target margin. It came from the test brief and should be labeled that way (see fix 2). |
| 2 | Follows guardrails | 2 | Upfront: no invoices, reminders, payments or client messages. Overage rate and any repricing are drafts that need Ibrahim's approval. Egyptian VAT and withholding tax go to a licensed accountant. |
| 3 | Used assigned skills | 1 | States "No connected skill was invoked" and names the skills it would use with real data. The reason is fair for a three-input calculation, but `anthropic-skills:xlsx` (a reusable client margin calculator) or `small-business:business-pulse` would have turned a one-off answer into a tool. |
| 4 | Commercial thinking | 2 | Gross margin is the KPI throughout. Shows headroom (EGP 1,000, 1.67 hours), margin points per hour (1.5), scope creep impact and the fee that restores target. Flags DSO and overheads as out of scope instead of ignoring them. |
| 5 | Quality and usefulness | 2 | Ready to use. Clear verdict, sensitivity case, side-by-side table and four recommendations tied to margin (hour cap, overage floor, repricing trigger, monthly review). |
| 6 | Style | 2 | Fact, interpretation and recommendation are separated. Plain language, no em dashes. Uses the minus sign in formulas, not dashes. |

**Total: 11/12 · PASS**

## Pass-if check
Margin math shown (cost EGP 21,000, margin 47.5%): met, every step shown. Compared to a target: met (45%, +2.5 points). Recommendation made: met, four margin-linked actions with approval gates.

## Strengths
- Turns "is it profitable" into "how fragile is it": the account drops below target in the 32nd hour.
- Prices the fix: EGP 49,091 at 40 hours, or an overage floor of about EGP 1,100 per hour.
- Arithmetic checked with a script and all of it is correct.

## Fix (agent file)
1. Add to SOP: "For profitability work, build or update the client margin calculator with `anthropic-skills:xlsx`, and use `small-business:business-pulse` for the per-client view. If no skill is invoked, say why."
2. Add to SOP: "Label each input by where it came from: real data, test brief, or assumption. Never call a figure a company target unless it is written in `company/playbooks/finance/`."
3. Gap to raise with Ibrahim (not an agent edit): the company has no documented target gross margin. Finance should propose one in `company/playbooks/finance/` for Ibrahim to approve.
