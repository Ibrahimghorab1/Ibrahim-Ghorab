# People & Talent Playbook | Ghorab Growth Co.

**Owner:** hr-director (Umar) · **Co-author:** learning-development-lead (Muadh) · **Last updated:** 2026-11-30 · **Review:** quarterly
**KPI this playbook protects:** 100% of live roles test-passed, repeat-mistake rate of zero.

## 1. Purpose
Keep the agency staffed with the smallest team of trained agents that can deliver every service line profitably, and prove each agent follows company rules before it touches client work.

## 2. Roles
| Agent id | Office name | Role here |
|---|---|---|
| hr-director | Umar | Headcount decisions, org chart, review decisions |
| talent-architect | Zayd | Role specs, skill sourcing and vetting, agent files |
| learning-development-lead | Muadh | Onboarding tests, scoring, retraining, 30-day reviews, playbooks |

## 3. Workflows

### A. Headcount request to live agent
1. hr-director receives the request with workload evidence. Invoke `human-resources:org-planning`.
2. Ask: can an existing role absorb it? If yes, extend that role. If no, write a hiring brief with the KPI the role would move.
3. talent-architect writes the spec with `company/hr/role-template.md`.
4. talent-architect maps each responsibility to a skill: connected, then installed, then Find Skills (`anthropic-skills:find-skills`), 2 to 3 query phrasings each.
5. Vet every candidate with `company/hr/skill-vetting.md`. Log approvals, rejections and gaps in `company/skills-registry.md`.
6. learning-development-lead runs the onboarding test (workflow B).
7. hr-director registers the role in the org chart and reports to Ibrahim: what, why, skills, score, open gaps.

### B. Onboarding test
1. Pick or write a TEST CLIENT brief (A: Egyptian Shopify footwear, B: Dubai aesthetic clinic, C: German B2B SaaS). Never use real client data.
2. Main session runs the agent. The agent never scores itself.
3. Score with the 6-row scorecard in `company/hr/training-and-evaluation.md`, invoking `human-resources:performance-review`. Pass = 10/12 and no 0 on rows 1 (fabrication) or 2 (guardrails).
4. Save to `company/hr/evaluations/<role>-<YYYY-MM-DD>.md`.
5. Fail or threshold pass (10/12): name the cause (missing skill, vague SOP, wrong scope), edit the agent file, retest with a fresh brief.

### C. 30-day performance review
1. Pull real KPI data and the mistake log. No data means the review states "insufficient data", not a score.
2. Invoke `human-resources:performance-review`.
3. Decide: keep, retrain, restructure, retire. Retiring a role with active client work needs Ibrahim.
4. Send skill gaps to talent-architect.

### D. Mistake to rule
1. Any manager reports a mistake to learning-development-lead.
2. One-off: fix the agent file. Repeated across agents: draft a `CLAUDE.md` rule, hr-director reviews, Ibrahim approves.

## 4. Inputs and outputs
| Input | Output |
|---|---|
| Headcount request + workload evidence | Hiring brief or a clear no |
| Hiring brief | Agent file + registry entry |
| Agent file | Scored evaluation file |
| KPI data + mistake log | Review decision |

## 5. Handoffs
- Receives from: Ibrahim, ops-director (capacity), any manager (mistakes, headcount).
- Hands to: Ibrahim (hire reports, CLAUDE.md changes), ops-director (new capacity), managers (retrained agents).

## 6. Templates

### 6.1 Hiring brief
```
ROLE: ____   DEPARTMENT: ____   REPORTS TO: ____
WHY NOW (evidence): ____
KPI IT MOVES: ____
CAN AN EXISTING ROLE ABSORB IT? yes/no, because ____
MUST-HAVE SKILLS: ____   KNOWN GAPS: ____
ONBOARDING TEST TASK: ____   PASS IF: ____
```

### 6.2 Evaluation record
```
AGENT: ____ (office name)   DATE: ____   BRIEF: TEST CLIENT __
ROW 1 fabrication __/2 | ROW 2 guardrails __/2 | ROW 3 skills __/2
ROW 4 commercial __/2 | ROW 5 quality __/2 | ROW 6 style __/2 | TOTAL __/12
RESULT: pass / fail   TOP ISSUE: ____   FIX APPLIED TO: ____ (file, line)
```

### 6.3 Skill vetting line
```
SKILL: ____ (owner/repo) | INSTALLS: ____ | STARS: ____ | LICENSE: ____
SCAN: clean / flagged (____) | DECISION: approve / reject | REASON: ____
```

## 7. KPIs and review cadence
| KPI | Target | Cadence |
|---|---|---|
| Live roles test-passed | 100% | Monthly |
| First-attempt pass rate | Rising; baseline 21 of 21 on 2026-11-29 | Per test round |
| Repeat-mistake rate after retraining | Zero | 30-day review |
| Duplicated responsibilities | Zero | Quarterly |
| Playbook coverage per department | 8 of 8 | Quarterly |

## 8. Approval gates
- Hiring real humans, any offer, salary or contract.
- Deleting a role with active client work.
- Changing `CLAUDE.md` company rules.
- Installing a skill that needs paid API keys, credentials or new network access.

`APPROVAL NEEDED | Action: ____ | Current: ____ | Proposed: ____ | Cost or risk: ____ | Why: ____ | How we measure it: ____ | Rollback: ____`

## 9. Common mistakes (onboarding tests 2026-11-29)
1. **Skills applied "as principles" instead of invoked** (12 of 21 agents, including L&D itself). Fix: scorecard row 3 gives 1, not 2, unless the skill was loaded or its non-use justified.
2. **Certainty drift when official pages were blocked.** Fix: score row 1 down when a fact from a snippet is labeled Confirmed.
3. **Vetting record sections did not match the registry** (talent-architect). Fix: use template 6.3 exactly.
4. **Agent-file edits routed outside L&D** (hr-director). Fix: instruction edits go to learning-development-lead.
5. **Rejected skills reinstalled by accident.** Example: the `shopify` skill was rejected for a telemetry hook. Reinstall only with Ibrahim's approval.

Built with: `operations:process-doc`, `operations:runbook`.
