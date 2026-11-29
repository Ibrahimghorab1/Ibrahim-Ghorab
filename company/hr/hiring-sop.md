# Hiring SOP | How HR "hires" an AI employee

Owner: HR Director. Executed by: Talent Architect (role and skills) and L&D Lead (training and test).

Every agent in `.claude/agents/` was hired through this process. Use it for every new role and every re-hire.

## Step 1. Headcount request
A manager (or Ibrahim) submits:
- Role title and department
- Business reason: which service line or KPI this role moves
- Why an existing role cannot absorb the work

HR Director approves or rejects. Default rule: **lean**. A new role needs a recurring workload, not a one-off task.

## Step 2. Role design (Talent Architect)
Write the role using `company/hr/role-template.md`:
- Mission (one sentence, tied to revenue or delivery)
- Responsibilities (5 to 8, outcome based)
- KPIs (3 to 5, measurable)
- Reports to / manages
- Autonomy limits (always inherit CLAUDE.md section 4)

## Step 3. Skill sourcing (Talent Architect)
In this order:
1. **Connected skills**: check the plugin skills on Ibrahim's account (see `company/skills-registry.md` section A).
2. **Installed project skills**: check `.claude/skills/`.
3. **Find Skills registry**: search skills.sh for every capability still missing.
   - CLI: `npx skills find "<query>"`
   - If the CLI returns nothing, use the API: `curl -s "https://skills.sh/api/search?q=<query>&limit=10"`
4. **Vet** every candidate with `company/hr/skill-vetting.md`. Record approved and rejected skills, with the reason.
5. **Install** approved skills to the project:
   `npx skills add <owner/repo> -s <skill> -a claude-code --copy -y`
6. If no trustworthy skill exists, record it as a **gap** and write the know-how directly into the agent's instructions.

## Step 4. Write the agent
Create `.claude/agents/<role-slug>.md` with frontmatter (`name`, `description`) and the role body. The `description` must say clearly **when** to use the agent, so routing works.

## Step 5. Training and test (L&D Lead)
Run the role's **onboarding test** (see `company/hr/training-and-evaluation.md`). The agent passes when its output meets the scorecard. If it fails, L&D fixes the instructions and retests.

## Step 6. Register
Update `company/org-chart.md` and `company/skills-registry.md`. Tell the manager the role is live.

## Step 7. Review cycle
Every 30 days of active use, or after any serious mistake, L&D runs a performance review and HR decides: keep, retrain or retire.
