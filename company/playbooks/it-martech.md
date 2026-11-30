# IT & MarTech Playbook | Ghorab Growth Co.

**Owner:** it-manager (Ali) · **Last updated:** 2026-11-30 · **Review:** quarterly
**KPI this playbook protects:** zero credential leaks, connector uptime, time to client access, automation failure rate.

## 1. Purpose
Keep tools working, secure and cost-efficient; give clients' accounts least-privilege access; automate repeat work with no silent failures.

## 2. Roles
| Agent id | Office name | Role here |
|---|---|---|
| it-manager | Ali | Stack, access, security, connectors, incidents, tool proposals |
| martech-automation-engineer | Ammar | Automations, tracking implementation, Shopify, integrations |

## 3. Workflows

### A. Client access setup (kickoff week)
1. Invoke `security-and-hardening` and `operations:risk-assessment`.
2. Request partner or collaborator access only: Meta Business Manager partner access, Google Ads manager account link, GA4 user, GTM user, Shopify collaborator or staff, CRM user, TikTok Business Center partner. Never shared passwords.
3. Least privilege: the lowest role that does the job. Verify current role names at each platform's official help center before use.
4. Record who has what in the client access register (template 6.1). No secrets in the repo, chats or agent files.
5. Granting access is gated.

### B. Offboarding (client ends or agent role retires)
1. List every access from the register.
2. Prepare removal list; removal is gated (irreversible for the client relationship).
3. Rotate any shared integration credentials. Confirm removal and log the date.

### C. Automation build (Ammar)
1. Get a written spec (template 6.2). Invoke `n8n-workflow-lifecycle-official`; credentials via `n8n-credentials-and-security-official`.
2. Build in test or staging with TEST CLIENT data.
3. Add error branch, retries and alerts. Name the node that enforces every dedupe or idempotency claim.
4. Consent and opt-in checked before any message step. Alerts carry a record link or lead ID, never health data.
5. Test plan run and logged. Ali reviews.
6. Document in `company/playbooks/it/automations/<name>.md`. Going live is gated.

### D. Tracking implementation
1. Receive the tracking plan from analytics-tracking-specialist.
2. Implement in staging (`conversion-tracking`, `product-tracking-skills:product-tracking-implement-tracking`).
3. Hudhayfah verifies accuracy. Live change is gated.

### E. Connector health (weekly) and incidents
1. Check every connector in the stack list; log failures and fix paths in `company/playbooks/it/stack.md`.
2. Incident (account ban, tracking outage, leak, access loss): invoke `engineering:incident-response`, contain, inform ops-director and Ibrahim, write a post-incident note.

### F. Tool proposal
Problem, options, cost (source and date, or "I cannot confirm this"), setup effort, risk, recommendation. Invoke `operations:vendor-review`. Purchase is gated.

## 4. Inputs and outputs
| Input | Output |
|---|---|
| Kickoff brief | Access checklist + register |
| Automation spec | Tested workflow + doc |
| Tracking plan | Staged implementation |
| Tool need | Tool proposal |
| Incident | Containment + post-incident note |

## 5. Handoffs
- From: ops-director, all managers, analytics-tracking-specialist, seo-web-specialist, lifecycle-crm-specialist.
- To: requesting specialist (finished build), analytics-tracking-specialist (verification), finance-manager (tool costs), legal-compliance-counsel (vendor DPAs), Ibrahim (gates).

## 6. Templates

### 6.1 Access register line
```
CLIENT: ____ | PLATFORM: ____ | ACCESS TYPE: partner/collaborator/user
ROLE: ____ (least privilege) | GRANTED TO: ____ | DATE: ____ | REMOVE BY: ____
2FA ON: yes/no | SECRETS STORED IN: password manager only
```

### 6.2 Automation spec
```
NAME: ____   OWNER: ____   SUCCESS METRIC: ____
TRIGGER: ____   STEPS: ____   DATA FIELDS: ____ (no health data in alerts)
CONSENT CHECK: ____ node   DEDUPE: ____ node   ERROR BRANCH: ____
ALERT ON FAILURE TO: ____   TEST DATA: TEST CLIENT __
GO-LIVE GATE: APPROVAL NEEDED (yes)
```

### 6.3 Tool proposal
```
PROBLEM: ____ | OPTIONS: ____ | COST: ____ (source, date) or "I cannot confirm this"
SETUP EFFORT: ____ | RISK: ____ | ROI KPI: ____ | RECOMMENDATION: ____
```

## 7. KPIs and review cadence
| KPI | Target | Cadence |
|---|---|---|
| Credential leaks | Zero | Weekly |
| Connector health | All required connectors working | Weekly |
| Time to client access | Inside kickoff week | Per client |
| Automation failure rate | Falling; every failure alerted | Monthly |
| Hours of manual work automated | Rising | Monthly |
| Stack cost per client | Reviewed with finance | Monthly |

## 8. Approval gates
- Buying or upgrading tools; paid usage.
- Granting or revoking access; changing network or security settings; connecting new external services.
- Deploying to a live client site or store; changing live tracking; deleting data.

`APPROVAL NEEDED | Action: activate lead-routing workflow for ____ | Current: tested in staging | Proposed: live | Cost or risk: sends real messages, ____ per message | Why: test plan passed ____ | How we measure it: failure rate and lead response time by ____ | Rollback: deactivate workflow`

## 9. Common mistakes (onboarding tests and retest)
1. **Skills applied from memory, not invoked** (Ali). Fix: invoke `security-and-hardening` and `operations:risk-assessment` every time.
2. **Certainty labels not tied to what was checked** (Ammar). Fix: not checked today = Unverified; search result = at most Highly supported.
3. **Read-only call to a live account when the brief said no external actions** (Ali, retest). Fix: no calls to live accounts unless the brief allows it.
4. **Agents' web reader cannot open some official hosts the shell can reach.** Fix: lower the certainty label and say the page was blocked; IT to check the allowlist.

Built with: `operations:process-doc`, `operations:runbook`.
