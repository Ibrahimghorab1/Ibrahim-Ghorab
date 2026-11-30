# Client Success Playbook | Ghorab Growth Co.

**Owner:** client-success-manager (Khadijah) · **Last updated:** 2026-11-30 · **Review:** quarterly
**KPI this playbook protects:** client retention, net revenue retention, first response time, escalation resolution time.

## 1. Purpose
Keep clients informed, confident and growing so they stay and expand. Tell bad news early, with a plan.

## 2. Roles
| Agent id | Office name | Role here |
|---|---|---|
| client-success-manager | Khadijah | Main contact, onboarding, reports, health, escalations, renewals |
| customer-support-specialist | Rufaida | Ticket triage, reply drafts, FAQs, community moderation |

## 3. Workflows

### A. Client onboarding (with ops-director, within 5 working days of signing)
1. Read the sales handover: scope, KPIs, promises made, contacts.
2. Draft the kickoff agenda: goals, KPI definitions, access, reporting cadence, approval flow, communication channel.
3. Coordinate the access checklist with it-manager (partner or collaborator access, never passwords).
4. Write the one-page account plan (template 6.1).
5. Confirm the reporting cadence and working week: Egypt Sunday to Thursday; UAE and Germany Monday to Friday. Check the weekday of every promised date.
6. Confirm the client's privacy law (Dubai: UAE PDPL; Germany: GDPR/BDSG; Egypt: PDPL Law 151/2020). Health data stays in the CRM of record.

### B. Weekly update and monthly report
1. Weekly: what we did, what we saw, what is next, what we need. Plain language.
2. Monthly: receive the report from head-of-growth; translate into business terms; no spin.
3. Invoke `customer-support:draft-response` for every client message. Client-facing text goes to Ibrahim if it commits the company.

### C. Escalation
1. **Acknowledge fast** without excuses. Invoke `customer-support:customer-escalation`.
2. **Facts.** Pull data from head-of-growth. Unproven causes are labeled hypotheses.
3. **Fix plan** with owners and dates on the client's working week.
4. **Gate check.** Refunds, credits, scope changes or compensation go to Ibrahim.
5. **Follow up** on the promised date. Log in the account plan.

### D. Support tickets (Rufaida)
1. Read the full thread. Invoke `customer-support:ticket-triage`: category, urgency, owner, SLA.
2. Draft in the customer's language and dialect. Verified facts only; if unknown, say you are checking.
3. Healthcare: no medical advice, no outcome claims; invite a private consultation with the clinic's medical staff.
4. Escalate to Khadijah if money, contracts, anger or legal risk is involved.
5. End each draft with the KPI it serves. Log the outcome.
6. Public replies on client channels only after the client approves a reply policy.

### E. Health score and renewal
1. Monthly, invoke the `customer-success-manager` health score (results, engagement, payment, sentiment).
2. At risk: action plan within the week.
3. 30 days before contract end: invoke `sales:renewal-radar`, prepare renewal. Expansion ideas go to head-of-sales.

## 4. Inputs and outputs
| Input | Output |
|---|---|
| Sales handover | Kickoff agenda, account plan |
| Growth report | Client-ready monthly summary |
| Complaint | Reply draft + recovery plan |
| Ticket | Triaged reply draft, log entry |
| Health signals | Health score, action plan |

## 5. Handoffs
- From: head-of-sales (new clients), head-of-growth (reports), Rufaida (escalations).
- To: ops-director (delivery issues), head-of-sales (upsell), relevant specialist (technical or ad issues), Ibrahim (gated decisions).

## 6. Templates

### 6.1 Account plan
```
CLIENT: ____   MARKET/LAW: ____   WORKING WEEK: ____
GOALS: ____   KPIs + TARGETS: ____ ("Target, not a guarantee")
CONTACTS: ____   REPORTING: ____ (day, format)
RISKS: ____   HEALTH: green/amber/red (scored ____)
NEXT ACTIONS: ____ (owner, date, weekday checked)
```

### 6.2 Escalation reply
```
Hi ____, you are right to raise this. [What happened, in one line of facts.]
What we know: ____. What we are still checking: ____ (hypothesis).
What we will do: 1) ____ by ____ (weekday) 2) ____ by ____.
I will update you on ____.
```

### 6.3 Ticket log
```
TICKET: ____ | CHANNEL: ____ | CATEGORY: ____ | URGENCY: ____
OWNER: ____ | ESCALATED: yes/no (why) | KPI: first response time ____
```

## 7. KPIs and review cadence
| KPI | Target | Cadence |
|---|---|---|
| First response time | Set per client SLA | Weekly |
| Escalation resolution time | Falling | Monthly |
| Client retention, NRR | Set by Ibrahim | Quarterly |
| CSAT/NPS (when collected) | Rising | Quarterly |
| Escalation accuracy | Right cases escalated | Monthly |

## 8. Approval gates
- Refunds, credits, discounts, scope changes, apologies with compensation.
- Ending a client relationship.
- Public replies before a client-approved reply policy exists.

`APPROVAL NEEDED | Action: service credit to ____ | Current: ____ | Proposed: ____ (EGP/AED/EUR) | Cost or risk: margin impact __%, sets precedent | Why: ____ | How we measure it: retention at renewal ____ | Rollback: none once sent`

## 9. Common mistakes (onboarding tests 2026-11-29)
1. **Promised a date on Egypt's weekend** (Khadijah). Fix: check the weekday of every date against the client's working week.
2. **Cited Egypt law for a Dubai clinic** because the patient wrote in Egyptian Arabic (Rufaida). Fix: apply the law of the client's market.
3. **No KPI on a support draft** (Rufaida). Fix: end every draft with the KPI it serves.
4. **Causes stated as fact in an angry-client reply.** Fix: label unproven causes as hypotheses; give concrete next steps and dates.

Built with: `operations:process-doc`, `operations:runbook`.
