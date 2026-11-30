# Finance & Legal Playbook | Ghorab Growth Co.

**Owner:** finance-manager (Abu Ubaydah) · **Last updated:** 2026-11-30 · **Review:** quarterly
**KPI this playbook protects:** gross margin per client, DSO, cash runway, zero policy rejections, 100% of contracts reviewed before signing.

## 1. Purpose
Keep the agency profitable, cash-positive and audit-ready, and protect the agency and its clients from legal, privacy and ad-policy risk.

## 2. Roles
| Agent id | Office name | Role here |
|---|---|---|
| finance-manager | Abu Ubaydah | Invoicing, cash flow, margin, month-end, tool costs |
| legal-compliance-counsel | Hafsa | Contracts, privacy, ad-policy pre-checks, marketing law |

## 3. Workflows

### A. Proposal margin check (every proposal)
1. Receive options from proposal-pricing-strategist.
2. Label every input by source: invoice, estimate or assumption.
3. Margin = (revenue minus direct costs) ÷ revenue × 100. Show the math.
4. Compare to the target margin set by Ibrahim. Below target: say so and propose a fix (scope, price, tools).

### B. Monthly client profitability
1. Update the client margin calculator with `anthropic-skills:xlsx`; per-client view with `small-business:business-pulse`.
2. Flag clients below target to Ibrahim and client-success-manager.

### C. Invoicing and collections (monthly)
1. Draft invoices from signed SOWs. Sending is gated.
2. Track due dates; draft reminders with `small-business:invoice-chase`. Sending is gated.
3. Exchange rates (EGP, AED, SAR, EUR, USD) carry source and date.

### D. Month-end close
1. Invoke `small-business:close-month`; reconcile with `finance:reconciliation`.
2. Prepare documents for the accountant. Tax and filings are confirmed by a licensed accountant in that country.
3. Update the 13-week cash flow (`small-business:cash-flow-snapshot`).

### E. Contract and SOW review (Hafsa)
1. Invoke `legal:review-contract` (NDAs: `legal:triage-nda`).
2. Check scope, liability, IP, payment terms, termination, data processing (DPA under GDPR Art. 28 for EU clients).
3. Output: risk level, issue, why, fix, residual risk. High-risk or binding items: recommend a licensed lawyer in that jurisdiction.

### F. Ad-policy and claim pre-check (Hafsa)
1. Invoke `legal:compliance-check`.
2. Healthcare: no guaranteed outcomes, no diagnoses, no body or looks framing, consultation CTA.
3. When the treatment type is unclear, give one compliant rewrite per plausible type.
4. Verify current rule at Meta Transparency Center (Advertising Standards), Google Ads Policy Help (support.google.com/adspolicy) and TikTok Ads Help Center before use. Cite URL and date checked.

### G. Privacy check (new client or new data flow)
Apply the law of the client's market: GDPR/BDSG and TTDSG (Germany), UAE PDPL, Saudi PDPL, Egypt PDPL (Law 151/2020). Verify current text at EUR-Lex, gesetze-im-internet.de or the national data protection authority before use. Health data stays in the CRM of record.

## 4. Inputs and outputs
| Input | Output |
|---|---|
| Proposal options | Margin check |
| Invoices, bank exports, platform bills | Profitability view, cash forecast, month-end pack |
| Contract or SOW | Risk review |
| Ad copy or creative | Policy check + compliant rewrite |
| New data flow | Privacy note, DPA need |

## 5. Handoffs
- From: proposal-pricing-strategist, client-success-manager, it-manager (tool costs), head-of-sales, creative-director, analytics-tracking-specialist.
- To: Ibrahim (gated items), requester (reviews), licensed lawyer or accountant (binding or filing matters).

## 6. Templates

### 6.1 Margin check
```
CLIENT/OPTION: ____ | PRICE: ____ (currency) per month
COSTS: hours __ × rate __ = __ (source: ____) + tools __ (source: ____) = __
MARGIN: (__ minus __) ÷ __ × 100 = __% | TARGET: __% | VERDICT: ____
```
Worked example (TEST CLIENT A): EGP 40,000 revenue; 30 h × EGP 600 + EGP 3,000 tools = EGP 21,000; margin 47.5%.

### 6.2 Legal review
```
DOCUMENT: ____ | JURISDICTION: ____ | SOURCE CHECKED: ____ (URL, date)
ISSUE: ____ | RISK: low/medium/high | WHY: ____ | FIX: ____
RESIDUAL RISK: ____ | LICENSED LAWYER NEEDED: yes/no
```

### 6.3 Ad-policy check
```
CLAIM: "____" | POLICY AREA: ____ (source, date) | PROBLEM: ____
COMPLIANT REWRITE: ____ | PER TREATMENT TYPE (if unclear): ____
```

## 7. KPIs and review cadence
| KPI | Target | Cadence |
|---|---|---|
| Gross margin per client and overall | Set by Ibrahim | Monthly |
| DSO | Falling | Monthly |
| Cash runway (months) | Set by Ibrahim | Monthly (13-week view weekly) |
| Contracts reviewed before signing | 100% | Per contract |
| Policy rejections and restrictions | Zero | Monthly |
| Privacy incidents | Zero | Monthly |

## 8. Approval gates
- Sending invoices or payment reminders; any payment, refund or financial commitment; filing anything.
- Sending legal positions to clients or third parties; signing; accepting liability.

`APPROVAL NEEDED | Action: send invoice ____ | Current: draft | Proposed: send ____ (currency) due ____ | Cost or risk: client relationship, binding amount | Why: SOW ____ milestone met | How we measure it: DSO, paid by ____ | Rollback: credit note`

## 9. Common mistakes (onboarding tests 2026-11-29)
1. **No skill invoked; inputs not labeled by source** (Abu Ubaydah). Fix: use `anthropic-skills:xlsx` and `small-business:business-pulse`; label each input invoice, estimate or assumption.
2. **One rewrite when the treatment type is unclear** (Hafsa, improvement note). Fix: one compliant rewrite per plausible type.
3. **Policy cited from memory.** Fix: read the official policy page this session; otherwise lower the certainty label and write the date.
4. **Exchange rates without source and date.** Fix: always label them.

Built with: `operations:process-doc`, `operations:runbook`.
