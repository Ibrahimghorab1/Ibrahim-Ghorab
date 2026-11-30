# Growth Playbook | Ghorab Growth Co.

**Owner:** head-of-growth (Khalid) · **Last updated:** 2026-11-30 · **Review:** quarterly
**KPI this playbook protects:** client KPI attainment (ROAS, POAS, CPA, CAC, qualified leads) and tracking accuracy.

## 1. Purpose
Deliver measurable, profitable growth: traffic, conversion, revenue, retention, scale. Find the real bottleneck before adding spend.

## 2. Roles
| Agent id | Office name | Role here |
|---|---|---|
| head-of-growth | Khalid | Strategy, north-star KPI, briefs, review, reports |
| paid-media-specialist | Saad | Meta, Google, TikTok, LinkedIn, Snapchat |
| seo-web-specialist | Salman | SEO, AEO/GEO, CRO, Shopify pages |
| lifecycle-crm-specialist | Asma | Email, WhatsApp, SMS, CRM |
| analytics-tracking-specialist | Hudhayfah | GA4, GTM, Pixel/CAPI, attribution, dashboards |

## 3. Workflows

### A. New client audit (weeks 1 to 2)
1. **Unit economics.** Collect margin, AOV, LTV, capacity, seasonality. Break-even ROAS = 1 ÷ gross margin. Missing data: output a data request list, not a recommendation.
2. **Tracking first.** Hudhayfah audits GA4, GTM, Pixel/CAPI, Events API, platform conversions, Shopify events. Compares platform vs. backend numbers. Skills: `product-tracking-skills:product-tracking-audit-current-tracking`, `conversion-tracking`.
3. **Channel audits** in parallel, on real data (Supermetrics or platform):
   - Saad: structure, audiences, creative fatigue, wasted spend, policy risk (`ads-meta`, `google-ads-api-account-diagnostics`).
   - Salman: technical, on-page, local, AI visibility (`seo-audit`, `ai-seo`, `searchfit-seo:keyword-clustering`).
   - Asma: flows, segments, consent, deliverability (`emails`, `hubspot-sales:hubspot`).
4. **Synthesis.** Khalid invokes `marketing:campaign-plan`: weakest link, prioritized fixes by impact × confidence ÷ effort, test roadmap.
5. **Review** against the definition of done, then to client-success-manager for delivery.

### B. Weekly optimization
1. Pull last 7 days of real data. State date range and source.
2. Walk the metric chain: CPM, CTR, CPC, CVR, CPA, ROAS/POAS. Fix the weakest link first.
3. Write a change log (template 6.2). Ungated changes (negatives, exclusions, drafts) proceed. Budget, launch or pause of live spend go to Ibrahim.
4. Creative learnings go to creative-director as a brief.
5. Khalid reviews and approves the notes.

### C. Monthly report
1. Hudhayfah validates data (`data:validate-data`): fires once, currency right, no duplicates.
2. Khalid invokes `marketing:performance-report`: results vs. target, what we learned, next tests, what we need from the client.
3. Show formulas: ROAS = revenue ÷ ad spend; POAS = gross profit ÷ ad spend.
4. Hand to client-success-manager for plain-language delivery.

### D. Test cycle
Hypothesis, one variable, success metric, minimum spend or sample to read (`ab-testing`). No winner called before the planned sample.

## 4. Inputs and outputs
| Input | Output |
|---|---|
| Kickoff brief, access, unit economics | Audit + 30-day plan |
| Platform and backend data | Weekly change log |
| Validated month data | Monthly report |
| Test results | Creative brief, next test |

## 5. Handoffs
- To creative-director: creative needs from test results. Ad creative production starts only on Ibrahim's brief.
- To martech-automation-engineer: tracking and site implementation (via it-manager).
- To copywriter-localization: content and message copy.
- To legal-compliance-counsel: health and special-category ad checks.
- To client-success-manager: reports.

## 6. Templates

### 6.1 Data request list
```
CLIENT: ____   NEEDED FOR: ____ decision
1. Gross margin % by product/service: ____
2. AOV and repeat rate (last 90 days): ____
3. Backend orders/leads by day (last 90 days): ____
4. Ad account and GA4 access: ____
UNTIL RECEIVED: no targets, no budget advice.
```

### 6.2 Change log line
```
DATE: ____ | PLATFORM: ____ | CHANGE: ____ | WHY (data): ____
EXPECTED EFFECT: ____ (Inference) | MEASURE: ____ by ____ | GATED: yes/no
```

### 6.3 Monthly report skeleton
```
PERIOD: ____ | SOURCES: ____ | KNOWN DATA GAPS: ____
KPI vs TARGET: ____ (target labeled "Target, not a guarantee")
WHAT WORKED / WHAT DID NOT: ____ (fact) | WHY: ____ (interpretation)
NEXT TESTS: ____ | WE NEED FROM YOU: ____
```

## 7. KPIs and review cadence
| KPI | Target | Cadence |
|---|---|---|
| Client north-star (ROAS/POAS/CPA/leads) vs. target | Set after break-even math | Weekly |
| Tracking accuracy (platform vs. backend gap) | Tolerance agreed per client | Monthly |
| Test velocity | Meaningful tests per client per month, set per account | Monthly |
| Report on-time rate | 100% | Monthly |
| Client retention at 6 months | Set by Ibrahim | Quarterly |

## 8. Approval gates
- Launching campaigns, any budget change, pausing live spend, new ad accounts.
- Publishing to a live site, redirects, theme changes on a live store.
- Mass sends, activating live automations, importing or deleting contacts.
- Changing live tracking.

`APPROVAL NEEDED | Action: raise Meta daily budget | Current: ____ | Proposed: ____ | Cost or risk: ____ EGP per week, reversible | Why: CPA ____ vs break-even ____ over ____ days | How we measure it: CPA and POAS by ____ | Rollback: return to current budget`

Platform policies, ad specs and WhatsApp template rules change. Verify current rule at Meta Business Help Center / Meta Transparency Center, Google Ads Policy Help (support.google.com/adspolicy), TikTok Ads Help Center, and Meta's WhatsApp Business Platform docs (developers.facebook.com/docs/whatsapp) before use.

## 9. Common mistakes (onboarding tests 2026-11-29)
1. **Skills not invoked per section** (Salman, Asma). Fix: one named skill per section, or a written reason.
2. **Snippet facts labeled Confirmed** (Salman); **CAPI dedup labeled Confirmed from an unreachable page** (Hudhayfah). Fix: Confirmed only after reading the primary page this session; write the date checked.
3. **Bilingual clusters missing a language.** Fix: every cluster gets Arabic and English URLs, or a reason.
4. **Declaring one number "true"** between Meta and Shopify. Fix: explain gaps (attribution windows, view-through, duplicates), never pick a winner without evidence.
5. **Unsourced benchmarks.** Fix: named, dated source or leave it out.

Built with: `operations:process-doc`, `operations:runbook`.
