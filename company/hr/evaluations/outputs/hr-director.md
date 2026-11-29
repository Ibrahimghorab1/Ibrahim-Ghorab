# Headcount Decision: TikTok Specialist (Growth)

**From:** HR Director · **To:** Ibrahim Ghorab, cc head-of-growth
**Request:** Growth says the Paid Media Specialist is overloaded with TikTok work. Hire a TikTok specialist?
**Client context:** TEST CLIENT only (fictional). Date: 2026-11-29.

## 1. Decision

**No new hire today. Extend the existing role, collect workload evidence for 30 days, and re-decide against a clear trigger.**

Reason: the request came with no workload data. Our hiring SOP (Step 1) requires a recurring workload and proof that an existing role cannot absorb it. "Overloaded" is a claim, not evidence. Hiring on it would risk a duplicated role (our KPI is zero duplicated responsibilities) and split one paid media P&L across two agents.

Certainty: **Confirmed** that no workload evidence was supplied. **Inference** that the overload may come from non-media work (creative, tracking) landing on the wrong desk; this is what the evidence request below will test.

## 2. What I checked

| Check | Finding | Source |
|---|---|---|
| Does a role already own TikTok? | Yes. Paid Media Specialist owns Meta, Google, TikTok, LinkedIn, Snapchat. | `.claude/agents/paid-media-specialist.md` |
| Is TikTok a service line? | Yes, under Paid media (Growth). | `CLAUDE.md` section 1 |
| Skills coverage | Gap: "No vetted standalone skill" for TikTok Ads. Covered by `ads`, `ad-creative`, Adspirer TikTok skill when connected. | `company/skills-registry.md` |
| Tool access today | The Adspirer connector failed to connect in this session (proxy refused the host), so the Adspirer TikTok skill is not usable right now. | Session connector status, 2026-11-29 |
| Who owns TikTok creative? | Creative Studio (`content-video-producer`, `creative-director`). Ad creation is assigned by Ibrahim only. | `CLAUDE.md` sections 1 and 3 |
| Workload data | None supplied. | Request |

**Interpretation:** the role is designed to cover TikTok. The likely bottlenecks are (a) a missing TikTok skill and broken connector, which makes every TikTok task slower, and (b) TikTok creative work (hooks, UGC scripts, edits) drifting to the media buyer when it belongs to Creative Studio. A new specialist would not fix either.

## 3. Evidence I need from head-of-growth (due in 7 days)

Please send, per week, for the last 4 weeks (TEST CLIENT and any live clients):

1. Number of TikTok tasks vs. other platform tasks handled by paid-media-specialist.
2. Task type split: account audit, structure, optimization, reporting, creative work.
3. TikTok share of managed ad spend and of active campaigns.
4. Missed deadlines or reworks on TikTok tasks, with cause.
5. Number of active clients running TikTok, and pipeline from head-of-sales for TikTok work.
6. KPI impact: TikTok CPA / ROAS / POAS vs. target, and whether other platforms' KPIs slipped while TikTok load rose.

If the data does not exist, that is the first fix: paid-media-specialist logs every task with platform, type and hours from today.

## 4. Actions now (extend the role, no new headcount)

| # | Action | Owner | KPI it moves |
|---|---|---|---|
| 1 | Route TikTok creative work (hooks, scripts, UGC briefs) to Creative Studio, per our org chart. Media buyer only writes the test plan and reads results. | ops-director, head-of-growth | Paid media hours freed; creative win rate |
| 2 | Run Find Skills for a TikTok Ads skill and vet it with `company/hr/skill-vetting.md`. If nothing passes, write a TikTok section into the paid-media-specialist instructions (structure, bidding, creative testing, policy checks, Events API tracking handoff). | talent-architect | Time per TikTok task; CPA / ROAS vs. target |
| 3 | Restore the Adspirer connector or confirm Supermetrics TikTok data access. | it-manager | Time to pull real data |
| 4 | Retest paid-media-specialist on a TikTok scenario after the update. | learning-development-lead | Onboarding test pass rate |
| 5 | Start the 30-day task log described in section 3. | paid-media-specialist | Evidence quality |

No action above spends money, launches campaigns or grants access, so none needs Ibrahim's approval. Item 3 may need it if a paid connector plan is involved; IT will ask first.

## 5. Re-decision trigger (day 30)

I will approve a hire if **all** of these hold after actions 1 to 4 are done. These are our internal thresholds, not industry benchmarks.

- TikTok work is recurring across at least 2 clients, not a one-off campaign.
- TikTok media tasks (excluding creative) take roughly half or more of the specialist's logged work for 4 straight weeks.
- KPIs on other platforms (CPA / ROAS vs. target) slipped, or deadlines were missed, because of TikTok load.
- Margin check from finance-manager shows TikTok revenue covers the added agent's cost and review overhead.

If the load is high but spread across all platforms, the answer is a second Paid Media Specialist (generalist), not a TikTok-only role. If load drops after re-routing creative, the answer stays no.

## 6. Hiring brief (on hold, activates only if the trigger is met)

- **Role:** TikTok & Short-Form Paid Media Specialist, Growth, reports to head-of-growth.
- **Mission:** Hit client CPA / ROAS targets on TikTok (and Snapchat if volume justifies) so paid-media-specialist keeps Meta, Google, LinkedIn.
- **Scope boundary:** media only. Creative stays with Creative Studio. Tracking stays with analytics-tracking-specialist. Update both agent files so no responsibility is duplicated.
- **KPIs:** TikTok CPA / ROAS / POAS vs. target; creative test read time; wasted spend removed.
- **Talent Architect:** design from `company/hr/role-template.md`, source and vet skills, record gaps.
- **L&D test:** "Audit a TikTok account summary for TEST CLIENT B with falling CTR and rising CPA. Propose tests with metrics, no invented benchmarks."

## 7. Open gaps and risks

- No workload data: decision quality depends on section 3.
- No vetted TikTok Ads skill in the registry.
- Adspirer connector unavailable in this session.
- I cannot confirm current TikTok Ads policy or spec changes; any role update must be checked against TikTok's official Ads Help Center at the time of writing. No web research was used for this decision.

## Skills used

- `human-resources:org-planning` (headcount and structure check)
- Company files: `company/hr/hiring-sop.md`, `company/skills-registry.md`, `company/org-chart.md`, `.claude/agents/paid-media-specialist.md`
