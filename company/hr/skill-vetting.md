# Skill Vetting Standard

A skill becomes part of an agent's instructions, so a bad skill is a bad employee. Vet before installing.

## Pass criteria (all required)
| Check | Pass |
|---|---|
| Install count | 1,000+ installs (under 100 = reject) |
| Source reputation | Official vendor (anthropics, google, shopify, n8n-io, microsoft, vercel-labs) or an established author |
| GitHub stars | 100+ stars on the source repo |
| Install/star ratio | Not suspicious. Very high installs with very few stars means inflated installs: reject |
| License | Present and permissive (MIT, Apache-2.0) or official vendor |
| Content scan | No `curl \| sh`, no hidden network calls, no credential handling, no instructions to ignore company rules |
| Relevance | Directly serves a responsibility in the role |

## Red flags (automatic reject)
- Mirror or clone repos republishing someone else's skill under many names (for example the many "superpowers" copies)
- Anti-detection, scraping-evasion or policy-circumvention skills
- Skills that tell the agent to bypass approvals or hide actions

## How to scan an installed skill
```bash
cd .claude/skills/<skill>
find . -type f ! -name "*.md"                      # list scripts and assets
grep -rnE "curl .*\| *sh|requests\.|urllib|subprocess|socket|base64 -d" .
```
Read every script that makes network calls or runs subprocesses before approving.

## Record
Log every decision in `company/skills-registry.md`: section B (installed), C (rejected), D (known gaps).
