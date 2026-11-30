# Operations Playbook | Ghorab Growth Co.

**Owner:** ops-director (Abu Bakr) · **Approver:** Ibrahim Ghorab · **Last updated:** 2026-11-30 · **Review:** quarterly
**KPI this playbook protects:** on-time delivery rate and rework rate.

## 1. Purpose
Turn every request from Ibrahim into briefs owned by the right manager, delivered on time, on KPI, with every gated action stopped for approval.

## 2. Roles
| Agent id | Office name | Role here |
|---|---|---|
| ops-director | Abu Bakr | Triage, routing, briefs, status, capacity, cross-department SOPs |
| Main Claude session | Dispatcher | Runs managers and specialists (subagents cannot start subagents) |
| Department managers | Umar, Abdurrahman, Khalid, Hassan, Khadijah, Ali, Abu Ubaydah | Plan and review their department's work |

## 3. Workflows

### A. Request intake and routing (every request)
1. Restate the ask as objective + KPI. If the real objective differs from the literal ask, say so.
2. Check `company/org-chart.md` for owner and manager. Analytics and tracking belong to head-of-growth. IT owns access, tools and implementation.
3. Split into one task brief per department (template 6.1).
4. Return the routing plan in this order: manager brief, specialist execution, manager review.
5. List APPROVAL NEEDED items separately. Nothing gated runs before Ibrahim answers.
6. After delivery, check the definition of done and update status.

### B. New client kickoff (within 5 working days of signing)
1. Receive the sales handover from head-of-sales (scope, KPIs, access, contacts, promises made).
2. Run `operations:risk-assessment` and `operations:capacity-plan`.
3. Brief: Client Success (kickoff, account plan), IT (access checklist), Growth (tracking audit first, then channel audit), Creative (brand intake), Legal (contract, DPA, ad policy for the industry), Finance (invoice schedule, margin baseline).
4. Agree a 30-day plan with dates on the client's working week (Egypt: Sunday to Thursday; UAE and Germany: Monday to Friday).
5. Log the client in `clients/<client-name>/`.

### C. Weekly status (every Monday, client working week permitting)
1. Collect each manager's open tasks, blockers and waiting approvals.
2. Invoke `operations:status-report` (or `small-business:monday-brief`).
3. Flag overdue items, overloaded departments and approvals older than 2 working days.
4. Send the report to Ibrahim. Store it in `company/status/` (create the folder on first use).

### D. Capacity and headcount
1. Monthly, invoke `operations:capacity-plan` per department.
2. If a growth trigger in the org chart is hit (for example Paid Media above about 8 active accounts), send evidence to hr-director. HR decides; Ibrahim approves real hires.

### E. Cross-department SOP upkeep
1. When a mistake repeats, write it in the mistake log and send it to learning-development-lead.
2. Update the relevant playbook. Changes to `CLAUDE.md` need Ibrahim.

## 4. Inputs and outputs
| Input | Output |
|---|---|
| Ibrahim's request | Routing plan + task briefs |
| Sales handover | Kickoff plan, 30-day plan |
| Manager updates | Weekly status report |
| Capacity data | Headcount request to hr-director |

## 5. Handoffs
- Receives from: Ibrahim, head-of-sales (won deals), any manager (blockers).
- Hands to: every department manager; hr-director (capacity); Ibrahim (gated decisions, risks).

## 6. Templates

### 6.1 Task brief
```
TASK: ____            OWNER: ____ (agent id)   MANAGER: ____ (per org chart)
CLIENT: ____ or internal   DEADLINE: ____ (weekday checked)
OBJECTIVE: ____
KPI: ____ + target, or "baseline needed"
INPUTS: ____
DEFINITION OF DONE: ____
APPROVAL GATES: ____ or "none"
```

### 6.2 Weekly status line
```
CLIENT/PROJECT: ____ | STATUS: on track / at risk / late | DONE THIS WEEK: ____
NEXT: ____ | BLOCKER: ____ | WAITING ON IBRAHIM: ____ (since ____)
```

## 7. KPIs and review cadence
| KPI | Target | Cadence |
|---|---|---|
| On-time delivery rate | Set by Ibrahim after first 30 days of data | Weekly |
| Rework rate (outputs sent back) | Falling month on month | Monthly |
| Kickoff within 5 working days of signing | 100% | Per client |
| Approvals waiting more than 2 working days | Zero | Weekly |

## 8. Approval gates
Any brief that includes spend, launch, mass send, deletion, contract, binding quote, refund or access grant carries this block and stops:

`APPROVAL NEEDED | Action: ____ | Current: ____ | Proposed: ____ | Cost or risk: ____ (EGP/AED/EUR, irreversibility) | Why: ____ | How we measure it: ____ (KPI, date) | Rollback: ____`

Typical ops gates: first ad budget for a new client, buying a consent or CRM tool, signing a DPA.

## 9. Common mistakes (onboarding tests 2026-11-29)
1. **Wrong owner:** an analytics brief was routed to IT. Fix: check the org chart before every brief. Analytics stays in Growth.
2. **Snippet facts labeled Confirmed.** Fix: Confirmed only after reading the primary page this session; otherwise "Highly supported" with the date checked.
3. **KPI targets without client data.** Fix: write "baseline needed" until real data exists.
4. **Skills applied as principles.** Fix: invoke `operations:risk-assessment` and `operations:capacity-plan` on every kickoff (verified in the 2026-11-30 retest).

Built with: `operations:process-doc`, `operations:runbook`.
