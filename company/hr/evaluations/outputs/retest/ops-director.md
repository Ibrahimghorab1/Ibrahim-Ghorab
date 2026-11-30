# TEST CLIENT C: First 2 Weeks Plan (ops-director retest)

**Client:** TEST CLIENT C (fictional German B2B SaaS) · **Window:** Mon 2026-11-30 to Fri 2026-12-11 · **Prepared:** 2026-11-29
**KPI this plan protects:** kickoff completed within 5 working days of signing (target: Fri 2026-12-04).

## 1. Objective restated
Real objective: qualified B2B pipeline (demo requests that become sales-qualified leads) at a cost per SQL the client can afford. Clicks are not success.
**Data before targets (5b rule 3):** no ACV, close rate, sales cycle, current CPL or budget yet. Every KPI below is "baseline needed" until Client Success collects them. No ROAS, CPL or lead count is promised.

## 2. Task briefs (routing order: manager brief, specialist execution, manager review)

```
TASK: Kickoff, discovery and access request list   OWNER: client-success-manager   MANAGER: client-success-manager (reports to CEO)
CLIENT: TEST CLIENT C   DEADLINE: 2026-12-03
OBJECTIVE: Collect the business data and accesses every other brief depends on.
KPI: Kickoff done within 5 working days; 100% of access items requested by 2026-12-01.
INPUTS: Signed scope, this plan, discovery checklist.
DEFINITION OF DONE: Discovery doc in clients/test-client-c/ (ACV, close rate, sales cycle, ICP, CRM and lead routing, past ad data, budget range, brand files, approvers). Access list reviewed by head-of-growth and it-manager.
APPROVAL GATES: Client-facing text goes to Ibrahim before sending (5b rule 7).
```

```
TASK: LinkedIn Ads + Google Search plan and GDPR-safe conversion tracking   OWNER: paid-media-specialist, analytics-tracking-specialist   MANAGER: head-of-growth
CLIENT: TEST CLIENT C   DEADLINE: plan 2026-12-08, tracking spec 2026-12-04, QA 2026-12-10
OBJECTIVE: Launch-ready campaign structure and a tracking setup that only fires after valid consent and measures SQLs, not just form fills.
KPI: Baseline needed. Break-even cost per SQL calculated from ACV and close rate, labeled "Target, not a guarantee". Tracking accuracy: 100% of test conversions recorded in QA with consent granted, 0 tags firing before consent.
INPUTS: Discovery doc, keyword research, ICP, CRM stage definitions, consent requirements from Legal.
DEFINITION OF DONE: (a) Break-even math sheet. (b) Campaign structure: audiences, keyword themes, negatives, budget options for Ibrahim. (c) Tracking spec: GA4 events, LinkedIn Insight Tag and Google Ads conversions gated by the consent tool, consent mode settings, offline/CRM SQL import plan. (d) QA log. head-of-growth signs off.
APPROVAL GATES: Campaign launch and any budget (see section 4). No campaign goes live in this window without approval.
```

```
TASK: German landing page copy (demo request page)   OWNER: copywriter-localization   MANAGER: creative-director
CLIENT: TEST CLIENT C   DEADLINE: draft 2026-12-07, final 2026-12-10
OBJECTIVE: A German page that turns paid clicks from decision makers into demo requests.
KPI: Landing page CVR to demo request (baseline needed; measured after launch).
INPUTS: Discovery doc, ICP, product facts verified by client, brand voice files, Legal's consent and privacy notice text.
DEFINITION OF DONE: Natural business German, formal "Sie", headline variants, minimal form, no unverified claims or invented logos, message match with Growth keyword themes. creative-director review, then Ibrahim.
APPROVAL GATES: Publishing client-facing copy needs Ibrahim. Ad creative production is out of scope until Ibrahim briefs it (CLAUDE.md section 3).
```

```
TASK: Access, consent tool and landing page implementation   OWNER: martech-automation-engineer   MANAGER: it-manager
CLIENT: TEST CLIENT C   DEADLINE: access 2026-12-04, implementation 2026-12-09
OBJECTIVE: Secure access to every platform and a working consent setup on the landing page.
KPI: Time to client access (all accounts by 2026-12-04); zero credential leaks.
INPUTS: Access list, tracking spec, CMP requirements from Legal, client CMS details.
DEFINITION OF DONE: Partner/manager access (never shared passwords) to LinkedIn Campaign Manager, Google Ads, GA4, GTM, CMS, CRM. Access log with role and date. CMP configured, tags blocked until consent, tested in staging. it-manager signs off.
APPROVAL GATES: Any CMP or tool subscription, and any access granted to third parties.
```

```
TASK: GDPR / TDDDG compliance review for ads, tracking and lead form   OWNER: legal-compliance-counsel   MANAGER: finance-manager
CLIENT: TEST CLIENT C   DEADLINE: 2026-12-04
OBJECTIVE: Ensure tracking and lead capture are lawful in Germany before anything fires.
KPI: Zero policy rejections; zero tags firing without valid consent.
INPUTS: Tracking spec draft, form fields, CMP choice, client's privacy policy, LinkedIn and Google data processing terms.
DEFINITION OF DONE: Written review: consent requirement for cookies and tags, lawful basis for lead data, data processing agreement (AVV) status between client and agency, privacy notice text for the form, LinkedIn Matched Audiences / Customer Match conditions. Each point with source and certainty label.
APPROVAL GATES: Signing any DPA/AVV or contract is Ibrahim's decision.
```

## 3. Research notes (checked 2026-11-29)
- Germany's TDDDG section 25 (consent for storing or reading information on end devices): **Unverified.** gesetze-im-internet.de was blocked from this session. Legal must read it directly.
- Google consent mode requirements for EEA traffic: **Unverified.** support.google.com was blocked. Legal and analytics must confirm from the primary page.
- Nothing in this plan is labeled Confirmed. The two hosts above need allowing in the session network settings.

## 4. Approval gates
`APPROVAL NEEDED | Action: Launch LinkedIn Ads and Google Search campaigns | Current: EUR 0, no campaigns | Proposed: budget to be set after break-even math (not before 2026-12-10) | Cost or risk: EUR amount unknown, spend is not recoverable | Why: needs discovery data, tracking QA and Legal sign-off first | How we measure it: cost per SQL vs break-even, first review 14 days after launch | Rollback: pause campaigns same day`

`APPROVAL NEEDED | Action: Subscribe to a consent management tool (if client has none) | Current: unknown | Proposed: tool chosen by IT and Legal | Cost or risk: EUR price I cannot confirm yet | Why: tags must not fire without consent | How we measure it: 0 pre-consent tag fires in QA by 2026-12-09 | Rollback: cancel within the vendor's terms`

`APPROVAL NEEDED | Action: Sign DPA/AVV with TEST CLIENT C | Current: unsigned | Proposed: Legal-reviewed draft | Cost or risk: legal commitment | Why: agency processes lead data | How we measure it: signed before any lead data touches agency tools | Rollback: none once signed, renegotiation only`

## 5. Risk register (operations:risk-assessment)
| Risk | L | I | Level | Mitigation | Owner |
|---|---|---|---|---|---|
| Tags fire before consent | M | H | High | Legal review first, staging QA, block launch until pass | head-of-growth |
| No ACV/close-rate data, so KPIs are guesses | H | H | Critical | Discovery by 2026-12-03, no targets until math done | client-success-manager |
| Access delays push launch | M | M | Medium | Request on day 2, daily chase | it-manager |
| German copy makes unverifiable claims | M | M | Medium | Client fact sheet, creative-director review | creative-director |
| Form leads are not SQLs | M | H | High | CRM stage import into Google Ads/LinkedIn | head-of-growth |

## 6. Capacity (operations:capacity-plan)
Cannot compute utilization: `company/status/` does not exist and no workload data is recorded. Data request: active accounts per specialist and hours booked. Watch triggers from the org chart: Paid Media above about 8 accounts, and DACH clients reaching 3 (German market lead).

## Skills
- Invoked: operations:risk-assessment (section 5), operations:capacity-plan (section 6, ran but no workload data).
- Not invoked: status-report (no delivery yet), vendor-review (CMP not chosen), runbook, process-doc, process-optimization, change-request (no SOP or scope change), task-management, sprint-planning, monday-brief, doc-coauthoring (template sufficed).
