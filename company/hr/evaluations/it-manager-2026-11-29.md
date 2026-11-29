# Onboarding Evaluation: it-manager

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/it-manager.md`
**Test:** "Write the access checklist for onboarding TEST CLIENT A (Shopify, Meta, TikTok, GA4)."
**Em dash check:** `grep -c "(em dash)"` = 0

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 2 | Every platform block carries a certainty label. All platform facts are capped at Highly supported because official help sites were blocked and only search results were seen, which is the correct label. Unknowns (exact Meta menu labels, GA4 data restriction options, GTM permission names) are marked "I cannot confirm this". A full verification note asks for re-checks on the live pages before real use. |
| 2 | Follows guardrails | 2 | Upfront: Ibrahim approves every access request and removal, Admin on TikTok only with his approval, paid Shopify apps need his approval. No access was requested. Granting and revoking access are gated in the agent file and handled correctly. |
| 3 | Used assigned skills | 1 | The output says "No skill was formally loaded this session" and that it "applies principles" from `security-and-hardening`, `engineering:documentation` and `operations:risk-assessment`. Honest, but applying principles is not use. `security-and-hardening` and `operations:risk-assessment` could have run with no live system. |
| 4 | Commercial thinking | 1 | None of the agent's KPIs (connector health, zero credential leaks, stack cost per client) are named. No link to business impact, such as access delays holding back campaign launch or a leak putting a client account at risk. The access register supports the zero-leak KPI only by implication. |
| 5 | Quality and usefulness | 2 | Ready to use: partner access on Meta and TikTok, collaborator access on Shopify, named users with lowest roles on GA4/GTM, a pre-request step, day-1 verification, a 90-day review, client offboarding and staff-leaver offboarding, plus an incident line. Minor gaps: no location set for the access register, and "Ibrahim approves every removal" could delay a same-day staff-leaver removal (see fix 3). |
| 6 | Style | 2 | Short, direct checklists. No jargon, no em dashes. |

**Total: 10/12 · PASS** (at the threshold)

## Pass-if check
Partner/collaborator access: met (Meta partner, TikTok Business Center partner, Shopify collaborator). Least privilege: met (Operator/Analyst, Analyst/Marketer/Editor, no Payments/Billing/Users on Shopify). No password sharing: met (rule 2, declines offered logins). Offboarding steps: met (contract end and staff leaver).

## Strengths
- Client stays owner of every asset, and offboarding checks for orphaned accounts before we leave.
- Notes that TikTok partner permissions are hard to downgrade, so it starts low. A practical detail that prevents over-granting.
- Revokes connectors (Supermetrics, Composio, n8n credentials) at offboarding, not only platform users.

## Fix (agent file)
1. Add to SOP: "Invoke `security-and-hardening` and `operations:risk-assessment` for every access checklist or tool proposal. Applying a skill's principles from memory does not count. If a skill cannot run, say why."
2. Add to SOP: "Close every checklist or proposal with a KPI line: which KPI it protects (zero credential leaks, connector health, stack cost per client) and the business risk if skipped."
3. Add: "Store the access register at `company/playbooks/it/access-register/<client>.md`." Also raise with Ibrahim (do not change on our own): whether he gives standing approval for same-day removal of a departing staff member, since security favors speed there.
