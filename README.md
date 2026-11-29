# Ghorab Growth Co.

A global digital marketing and growth agency run by an AI team of 21 trained agents, led by founder and CEO Ibrahim Ghorab.

**Services:** paid media, SEO and web, email/WhatsApp/CRM, analytics and tracking, content, video and creative, copy in English, Arabic and German.
**Markets:** Egypt, GCC, Germany/DACH, global.

## How to use the team
Open this repo in Claude Code and ask for what you need. Claude routes it through the chain of command in `CLAUDE.md`:

```
You → ops-director (plan + task briefs) → department manager → specialist → manager review → you
```

Examples:
- "Ops director: plan onboarding for a new Dubai clinic client."
- "Head of growth: build a 90-day growth plan for StoreKuya."
- "HR director: we need a TikTok Shop specialist. Hire one."
- "L&D lead: run the onboarding test for the paid media specialist."

## Structure
| Path | What it is |
|---|---|
| `CLAUDE.md` | Company operating system: rules, guardrails, chain of command |
| `.claude/agents/` | The 21 agents (one file per employee) |
| `.claude/skills/` | 43 vetted skills from the Find Skills registry (`skills-lock.json`) |
| `company/org-chart.md` | Roles, reporting lines, KPIs |
| `company/skills-registry.md` | Skills per role, approved, rejected, gaps |
| `company/hr/` | Hiring SOP, role template, skill vetting, training and evaluation |
| `company/office/ghorab-hq.html` | Virtual HQ floor plan (published as a private artifact) |

## Guardrails
Agents act autonomously on tasks their manager assigns, except: spending money, irreversible actions, contracts, and access or credentials. Those always need Ibrahim's approval. Ibrahim assigns ad creation tasks personally.
