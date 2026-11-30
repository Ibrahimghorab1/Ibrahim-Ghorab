# Sales Playbook | Ghorab Growth Co.

**Owner:** head-of-sales (Abdurrahman) · **Last updated:** 2026-11-30 · **Review:** quarterly
**KPI this playbook protects:** win rate, average retainer value, client fit at 90 days.

## 1. Purpose
Fill the agency with profitable, well-fit retainer clients in Egypt, GCC, DACH and global markets, without overstating our experience or results.

## 2. Roles
| Agent id | Office name | Role here |
|---|---|---|
| head-of-sales | Abdurrahman | ICP, pipeline, qualification, proposal review, handover |
| sales-development-rep | Musab | Prospect lists, research, outreach drafts, inbound triage |
| proposal-pricing-strategist | Uthman | Packages, pricing with margin, SOWs, proposals |

## 3. Workflows

### A. Lead to signed client
1. **ICP and batch.** head-of-sales confirms segment, market and offer for the batch.
2. **Research.** SDR invokes `sales:account-research` (and `prospecting`). Every message references something real: site, ads in Meta Ad Library or Google Ads Transparency Center, a visible growth gap.
3. **Outreach draft.** SDR invokes `cold-email` or `sales:draft-outreach`. Native language and register. Opt-out line on every touch. Claims about the prospect's market are written as what we will check, never as fact.
4. **Send gate.** Any mass send or new sequence going live goes to Ibrahim. DACH campaigns go to legal-compliance-counsel first (GDPR and UWG). Verify the current rule at gesetze-im-internet.de and EUR-Lex before use.
5. **Inbound.** Same-day triage with `sales:lead-triage`: fit score, route, reply draft.
6. **Discovery.** head-of-sales invokes `sales:call-prep`, maps stakeholders, qualifies on budget, authority, need, timing and fit. Say no to poor fit.
7. **Proposal brief** to proposal-pricing-strategist (template 6.2).
8. **Pricing.** Strategist builds 2 to 3 options, shows margin = (price minus cost) ÷ price × 100, labels every rate with source and date or "I cannot confirm this". Uses "Target, not a guarantee" only after break-even math.
9. **Reviews.** finance-manager checks margin; legal-compliance-counsel checks terms; head-of-sales checks scope and deliverability.
10. **Ibrahim approves** before any price or proposal reaches the client.
11. **Close and handover** to ops-director and client-success-manager (template 6.3) within 1 working day of signature.

### B. Weekly pipeline review
1. Invoke `sales:pipeline-review` (or `hubspot-sales:pipeline-pulse`).
2. Every deal has a next step and date. Stale deals are closed or re-qualified.

### C. Win/loss review (each closed deal)
Invoke `sales:win-loss-review`. Send learnings to head-of-growth and creative-director.

## 4. Inputs and outputs
| Input | Output |
|---|---|
| ICP, market | Prospect list, sequence drafts |
| Inbound lead | Fit score, reply draft, CRM entry |
| Discovery notes | Proposal brief |
| Proposal brief | 2 to 3 priced options + SOW |
| Signed contract | Handover doc |

## 5. Handoffs
- To finance-manager: margin check. To legal-compliance-counsel: terms, DACH outreach.
- To ops-director and client-success-manager: won deals.
- From client-success-manager: expansion opportunities.

## 6. Templates

### 6.1 Outreach touch
```
SUBJECT: ____ (specific to them)
LINE 1: what we noticed: ____ (real, checkable)
LINE 2: what we would check for them: ____
CTA: ____ (low friction, e.g. 15-minute call or free audit)
OPT-OUT: "Reply 'no thanks' and I will not contact you again."
```

### 6.2 Proposal brief
```
CLIENT: ____   MARKET: ____   SERVICE LINES: ____
BUSINESS PROBLEM (revenue terms): ____
BUDGET SIGNALS: ____   DECISION MAKER: ____
SUCCESS METRIC: ____ (baseline: ____ or "needed")
UNIT ECONOMICS KNOWN: margin __ / AOV __ / LTV __ or "missing"
DEADLINE: ____
```

### 6.3 Sales handover
```
CLIENT: ____   SIGNED: ____   START: ____
SCOPE (from SOW): ____   EXCLUSIONS: ____
KPIs AGREED: ____   PROMISES MADE ON CALLS: ____
CONTACTS: ____   ACCESS NEEDED: ____   RISKS: ____
```

## 7. KPIs and review cadence
| KPI | Target | Cadence |
|---|---|---|
| Inbound lead response | Same day | Daily |
| Reply rate, meetings booked, show rate | Baseline after first 2 batches | Weekly |
| Qualified pipeline value, win rate | Set by Ibrahim | Weekly / monthly |
| Gross margin per signed package | Set by finance-manager | Per deal |
| Client fit at 90 days | Retained and profitable | Quarterly |

## 8. Approval gates
- Any mass send or outbound campaign going live; paid data tools.
- Any price, proposal or discount reaching a client.
- Signing anything.

`APPROVAL NEEDED | Action: send proposal to ____ | Current: draft | Proposed: option __ at ____ (EGP/AED/EUR) per month | Cost or risk: binding offer, margin __% | Why: ____ | How we measure it: win/loss by ____ | Rollback: withdraw before signature`

## 9. Common mistakes (onboarding tests 2026-11-29)
1. **Breakup email without an opt-out line** (SDR). Fix: opt-out on every touch, including the last.
2. **Market claims written as fact.** Fix: "we will check" wording.
3. **Invented case studies or differentiators.** Head of Sales passed by using only real differentiators (languages, markets, GDPR awareness) and offering a low-risk pilot. Keep it that way: cite a result only if it is verified and Ibrahim has approved its use.
4. **Unsourced rate data.** Fix: source and date, or "I cannot confirm this".

Built with: `operations:process-doc`, `operations:runbook`.
