# TEST CLIENT B: First 2 Weeks Plan (Dubai aesthetic clinic)

Scope: Meta ads, WhatsApp lead handling, Arabic content. Fictional client. Day 1 = first working day after signing.

## 1. Objective and KPI (restated)
The literal ask is "leads". The real objective is **booked, attended consultations at a sustainable cost**. Lead volume alone is a vanity metric for clinics (many WhatsApp leads only ask about price).
- North-star KPI: cost per booked consultation (target set once baseline exists).
- Supporting KPIs: cost per lead (CPL), lead-to-booking rate, WhatsApp first-response time, show-up rate.
- No numeric targets yet: **baseline needed** (historic bookings, average treatment value, current response times). I will not invent benchmarks.

## 2. Two-week timeline
| Days | Milestone |
|---|---|
| 1-2 | Kickoff call, discovery checklist, access requests, legal pre-check starts |
| 3-5 | Tracking plan, offer and treatment list agreed, Arabic message angles, WhatsApp flow draft. Kickoff complete by Day 5 (KPI) |
| 6-8 | Campaign build in draft, creative and copy produced, legal review of every ad |
| 9 | Launch pack to Ibrahim: budget, ads, permits. **Nothing goes live without his approval** |
| 10 | Launch (if approved), daily checks, week-2 status report |

## 3. Task briefs

```
TASK: Meta lead-gen campaign plan and build (draft only)
OWNER: paid-media-specialist    MANAGER: head-of-growth
CLIENT: TEST CLIENT B           DEADLINE: Day 8
OBJECTIVE: Generate booked consultations for 2-3 priority treatments in Dubai.
KPI: Cost per booked consultation (baseline needed); CPL tracked as secondary.
INPUTS: Treatment list, prices, clinic hours, Business Manager access, tracking plan (IT brief), approved creative.
DEFINITION OF DONE: Account structure, audiences (18+ only), click-to-WhatsApp and/or lead form
  campaigns built in DRAFT, naming convention, test plan with one hypothesis per ad set,
  budget proposal with rationale. Head of Growth signs off.
APPROVAL GATES: Ad budget and campaign launch need Ibrahim. No spend before approval.
```

```
TASK: WhatsApp lead flow and follow-up sequence
OWNER: lifecycle-crm-specialist  MANAGER: head-of-growth
CLIENT: TEST CLIENT B            DEADLINE: Day 7
OBJECTIVE: Turn inbound WhatsApp chats into booked consultations fast.
KPI: Lead-to-booking rate; first response under an agreed time (baseline needed).
INPUTS: Clinic booking process, staff availability, FAQ, opt-in wording from Legal.
DEFINITION OF DONE: Greeting and qualification script (Gulf Arabic + English), FAQ replies,
  booking handoff, opt-in and opt-out wording, follow-up templates for non-responders.
APPROVAL GATES: Any bulk or broadcast message needs Ibrahim. No sending in setup phase.
```

```
TASK: Arabic and English ad content pack
OWNER: copywriter-localization + content-video-producer   MANAGER: creative-director
CLIENT: TEST CLIENT B   DEADLINE: Day 7
OBJECTIVE: Ads that earn qualified clicks without breaking health ad rules.
KPI: CTR and CPL per angle in first test (baseline needed).
INPUTS: Brand assets, doctor credentials, approved claims list from Legal, ad specs.
DEFINITION OF DONE: 3 angles x 2 formats, native Gulf Arabic (not translated) plus English,
  no outcome guarantees, no before/after images, no negative self-image language,
  "consult a licensed practitioner" line. Legal cleared.
APPROVAL GATES: Ad creative production starts only after Ibrahim issues the creative brief (CLAUDE.md s.3).
```

```
TASK: Client onboarding and lead-handling SOP with clinic staff
OWNER: client-success-manager (support: customer-support-specialist)
MANAGER: ops-director   CLIENT: TEST CLIENT B   DEADLINE: Day 5
OBJECTIVE: Clear ownership of every lead from first message to attended visit.
KPI: Kickoff done within 5 working days; show-up rate (baseline needed).
INPUTS: Kickoff notes, clinic contacts, booking system details.
DEFINITION OF DONE: Kickoff call held, discovery checklist complete, RACI agreed
  (who answers WhatsApp: clinic or us), escalation rules for medical questions
  (always to a licensed clinician), weekly report format and meeting slot agreed.
APPROVAL GATES: Any commitment on scope, refunds or contract terms goes to Ibrahim.
```

```
TASK: Health ad compliance review (Meta + UAE)
OWNER: legal-compliance-counsel   MANAGER: finance-manager
CLIENT: TEST CLIENT B             DEADLINE: Day 4 (pre-check), Day 8 (ad sign-off)
OBJECTIVE: Zero rejected ads and zero regulatory exposure for the clinic or us.
KPI: Ad rejection rate; 100% of live ads with any required permits.
INPUTS: Treatment list, draft ads, clinic DHA licence details.
DEFINITION OF DONE: Written checklist covering Meta Health and Wellness rules, UAE health ad
  approval (who applies, lead time), UAE PDPL and WhatsApp opt-in; every ad marked pass/fail.
APPROVAL GATES: None internal, but any permit fee is spend and needs Ibrahim.
```

```
TASK: Tracking and measurement setup
OWNER: analytics-tracking-specialist (support: martech-automation-engineer)
MANAGER: it-manager   CLIENT: TEST CLIENT B   DEADLINE: Day 6
OBJECTIVE: Measure cost per booked consultation, not just clicks.
KPI: Booking events match clinic records within an agreed tolerance.
INPUTS: Website, Pixel and Business Manager access, booking system, WhatsApp Business account.
DEFINITION OF DONE: Tracking plan, Pixel + Conversions API events (Lead, booking) tested,
  UTM convention, offline/booking upload method defined, no health data in event parameters.
APPROVAL GATES: Granting or sharing access credentials needs Ibrahim. No paid tools.
```

## 4. Approval gates for Ibrahim (summary)
1. **Ad spend: total budget, daily caps and launch date. Hard gate, Day 9.**
2. Any permit or tool fees.
3. Creative brief to start ad production.
4. Access grants to client accounts.
5. Any bulk WhatsApp messages.

## 5. Compliance facts (checked 2026-11-29)
- Meta: cosmetic procedure ads must target 18+, must not imply negative self-perception, and before/after imagery for cosmetic procedures is restricted. **Confirmed** ([Meta Health and Wellness](https://transparency.meta.com/policies/ad-standards/restricted-goods-services/health-wellness), [Meta cosmetic procedures](https://transparency.meta.com/policies/ad-standards/content-specific-restrictions/cosmetic-procedures-and-wellness)).
- WhatsApp: opt-in required before business-initiated messages outside the 24-hour window, with clear opt-out. **Confirmed** ([Meta: Get opt-in for WhatsApp](https://developers.facebook.com/docs/whatsapp/overview/getting-opt-in)).
- UAE: healthcare ads need prior approval from the relevant health authority; the Media Council has pursued unapproved medical ads. **Highly supported** ([Gulf News](https://gulfnews.com/living-in-uae/telephone-internet/advertiser-permit-uae-who-needs-it-and-how-to-apply-online-1.500278441), [The National, Sept 2025](https://www.thenationalnews.com/news/uae/2025/09/11/uae-launches-legal-action-after-misleading-medical-claims-on-social-media-account)). The exact DHA procedure, fees and lead time: **I cannot confirm this.** Legal must verify with DHA directly. This lead time may push launch past Day 10.

## 6. Risks
- Permit lead time unknown: highest schedule risk.
- Clinic slow to answer WhatsApp: kills booking rate regardless of ad quality.
- Capacity: Growth carries three of six briefs; I will monitor and flag to hr-director if other clients overlap.

## Skills used
None of the connected skills were invoked as tools in this run. I applied their structure manually: the agent-file task brief template, plus the logic of `operations:risk-assessment` (section 6) and `operations:capacity-plan` (load check). Facts were verified with web search.
