# Creative Studio Playbook | Ghorab Growth Co.

**Owner:** creative-director (Hassan) · **Last updated:** 2026-11-30 · **Review:** quarterly
**KPI this playbook protects:** creative win rate, hook rate, CTR and CPA of new creative vs. control, zero compliance rejections caused by creative.

## 1. Purpose
Make creative that stops the scroll and moves the KPI, in the language the customer thinks in, without fake proof or non-compliant claims.

## 2. Roles
| Agent id | Office name | Role here |
|---|---|---|
| creative-director | Hassan | Strategy, angles, briefs, review, brand guidelines |
| content-video-producer | Bilal | Scripts, shot lists, UGC briefs, design, AI production, scheduling after approval |
| copywriter-localization | Aisha | Ad, page and email copy; transcreation (Egyptian, Gulf, MSA, German, English) |

## 3. Workflows

### A. Brand intake (new client)
1. Collect brand assets, voice samples, real customer language (reviews, comments, sales calls).
2. Invoke `brand-voice:discover-brand`, then `brand-voice:generate-guidelines`.
3. Save guidelines in `clients/<client-name>/brand/`.

### B. Ad creative cycle (starts only on Ibrahim's brief)
1. **Brief in.** Ibrahim's brief or a head-of-growth creative need. Without Ibrahim's brief, ad production does not start.
2. **Strategy.** Hassan invokes `ad-creative`: audience pain, desire, objection, trigger moment. 3 to 5 genuinely different angles, each with hook, story, proof, CTA, format and target KPI.
3. **Copy.** Aisha invokes `copywriting` before writing, writes per market from the customer's mindset, marks unproven facts [NEED], then invokes `copy-editing` for the final sweep.
4. **Production.** Bilal confirms platform, aspect ratio, length, objective, CTA. Writes script with timing marks and on-screen text. Estimates AI credit cost before generating.
5. **Specs.** Character limits, video lengths, safe zones and ratios are cited from the platform spec page with the date checked, or marked Unverified. Verify current specs at Meta Business Help Center, Google Ads Help and TikTok Ads Help Center before use.
6. **Compliance.** Health, weight loss, finance or before/after content goes to legal-compliance-counsel before review.
7. **Review.** Hassan checks hook in the first 1 to 3 seconds, clarity, offer, proof, CTA, platform fit, policy risk, brand voice (`marketing:brand-review`).
8. **Handoff** to head-of-growth for testing. Publishing or scheduling needs Ibrahim.

### C. Content calendar (monthly)
1. Bilal invokes `small-business:social-content-engine`: pillars, formats, goals per platform.
2. Hassan reviews. Aisha localizes captions.
3. Scheduling in Buffer only after Ibrahim and client approval.

### D. Learning loop (after each test read)
Paid-media-specialist sends winners and losers with metrics. Hassan updates the angle bank and writes the next round.

## 4. Inputs and outputs
| Input | Output |
|---|---|
| Ibrahim's creative brief | 3 to 5 angles + briefs |
| Angles | Copy per market, scripts, shot lists, designs |
| Test results | Updated angle bank, next round |
| Brand assets | Brand guidelines |

## 5. Handoffs
- From: Ibrahim (ad creation), head-of-growth (needs), paid-media-specialist (results), lifecycle-crm-specialist and seo-web-specialist (copy requests).
- To: legal-compliance-counsel (sensitive claims), head-of-growth (finished creative), Ibrahim (publishing, bulk paid generation).

## 6. Templates

### 6.1 Creative brief
```
CLIENT: ____   MARKET/DIALECT: ____   PLATFORM: ____   FORMAT: ____
BRIEF FROM IBRAHIM ON: ____ (date)
AUDIENCE INSIGHT (real source): ____
ANGLE: ____   HOOK (0 to 3s): ____   PROOF (verified): ____ or [NEED]
CTA: ____   KPI: ____ vs control ____
SPEC SOURCE: ____ (URL, date checked) or Unverified
AI COST ESTIMATE: ____   DEADLINE: ____
```

### 6.2 Script block
```
0-3s HOOK: ____ | ON-SCREEN: ____
3-__s STORY/DEMO: ____
__s PROOF: ____ (verified or removed)
__s CTA: ____
```

### 6.3 Review checklist
```
[ ] Hook lands in 1 to 3 seconds   [ ] One clear offer and CTA
[ ] No body or looks framing       [ ] No guaranteed outcomes
[ ] No fake testimonials or AI people shown as real customers
[ ] Native dialect, not translated [ ] No em dash  [ ] Spec source cited
```

## 7. KPIs and review cadence
| KPI | Target | Cadence |
|---|---|---|
| Hook rate, CTR, CPA vs. control | Beat control | Per test |
| Creative win rate | Baseline after first 3 tests | Monthly |
| On-time delivery, revision rounds | Falling | Weekly |
| Cost per finished asset | Within task budget | Monthly |
| Compliance rejections caused by creative or copy | Zero | Monthly |

## 8. Approval gates
- Starting ad creative production (Ibrahim's brief).
- Publishing or scheduling anything.
- Paid AI generation above the task budget, or bulk runs.

`APPROVAL NEEDED | Action: bulk AI video run | Current: 0 credits used | Proposed: ____ credits | Cost or risk: ____ (currency), credits not refundable | Why: ____ | How we measure it: hook rate by ____ | Rollback: stop run, keep drafts`

## 9. Common mistakes (onboarding tests 2026-11-29)
1. **Unsourced ad spec stated as a rule** (Hassan). Fix: cite the spec page with date, or Unverified.
2. **Angle framed around the reader's body** (Aisha, clinic ad). Fix: talk about the treatment, the consultation or the clinic. Never "stubborn fat" or "tired of your wrinkles?".
3. **Skills applied as principles.** Fix: `copywriting` before, `copy-editing` after. In the 2026-11-30 retest the sweep caught an implied outcome.
4. **Translated, not transcreated.** Gulf copy must use Gulf vocabulary, not Egyptian slang; German uses "Sie" for B2B and healthcare.

Built with: `operations:process-doc`, `operations:runbook`.
