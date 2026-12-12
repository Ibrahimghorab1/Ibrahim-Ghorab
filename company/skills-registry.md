# Skills Registry

Maintained by: talent-architect. Last full sourcing run: 2026-11-29 (57 Find Skills registry queries, one per role capability).

## A. Connected skills (from Ibrahim's Claude account plugins)
Available in sessions on this account. Used by department:

| Department | Connected skill packs |
|---|---|
| HR | `human-resources:*` (recruiting, onboarding, offers, reviews, comp, org planning), `small-business:job-post-builder`, `small-business:hiring-screener` |
| Operations | `operations:*`, `productivity:*`, `product-management:sprint-planning` |
| Sales | `sales:*`, `hubspot-sales:*`, `small-business:lead-finder`, `small-business:proposal-builder`, `nimble:company-deep-dive` |
| Growth | `marketing:*`, `anthropic-skills:ads/analytics/marketing-plan/marketing-ideas/product-marketing/pricing/offers`, `searchfit-seo:*`, `adspirer-ads-agent:*`, `data:*`, `product-tracking-skills:*`, `activecampaign:*` |
| Creative | `anthropic-skills:ad-creative/social/video/video-ad-editor/linkedin-carousel/content-strategy`, `brand-voice:*`, `canva:*`, `design:*`, `remotion:*`, `postiz:postiz` |
| Client Success | `customer-support:*`, `sales:customer-health/renewal-radar/expansion-whitespace`, `small-business:review-reputation/ticket-deflector/inbox-manager` |
| IT | `engineering:*`, `security-review`, `zapier:*`, `small-business:build-connector/build-agent` |
| Finance & Legal | `finance:*`, `legal:*`, `small-business:invoice-chase/cash-flow-snapshot/close-month/tax-season-organizer/contract-review` |

## B. Installed project skills (`.claude/skills/`, locked in `skills-lock.json`)
All passed `company/hr/skill-vetting.md`. Installs = skills.sh count at sourcing date. Stars = GitHub stars of the source repo.

| Source repo | Stars | License | Skills installed | Used by |
|---|---|---|---|---|
| coreyhaines31/marketingskills | 63.4K | MIT | seo-audit, ai-seo, programmatic-seo, schema, cro, ab-testing, ad-creative, copywriting, copy-editing, content-strategy, conversion-tracking, attribution, emails, sms, referrals, cold-email, prospecting, lead-magnets, pricing, marketing-psychology, competitor-profiling, customer-research, launch, sales-enablement, revops, influencer-marketing | Growth, Creative, Sales |
| anthropics/skills | 202K | official | skill-creator, brand-guidelines, doc-coauthoring | HR, Creative, Ops |
| google/skills | 25.3K | Apache-2.0 | google-ads-api-account-diagnostics, google-ads-api-quickstart | Paid Media |
| agricidaniel/claude-ads | 11.4K | MIT | ads-meta, ads-attribution | Paid Media, Analytics |
| wshobson/agents | 43.1K | MIT | gdpr-data-handling, employment-contract-templates | Legal, HR |
| alirezarezvani/claude-skills | 30.6K | MIT | gdpr-dsgvo-expert, customer-success-manager, churn-prevention | Legal, Client Success, Lifecycle |
| refoundai/lenny-skills | 1.5K | MIT | interviewing-evaluating-candidates | HR |
| addyosmani/agent-skills | 121K | MIT | security-and-hardening | IT, HR |
| shopify/shopify-ai-toolkit | 657 (official vendor) | MIT | shopify-admin (deprecated by Shopify, still usable for Admin GraphQL reference) | SEO & Web, MarTech |
| n8n-io/skills | 633 (official vendor) | Apache-2.0 | n8n-workflow-lifecycle-official, n8n-credentials-and-security-official | MarTech, IT |
| arnabbagxd/brand-building-skills | 935 | MIT | whatsapp-marketing (approved by Ibrahim 2026-11-30; single SKILL.md, no scripts or hooks; its figures are treated as Unverified) | Lifecycle & CRM |

Security scan at install: no hidden network calls. Only `skill-creator` runs subprocesses (`claude -p`, Anthropic official).

## C. Rejected (do not install)
| Candidate | Reason |
|---|---|
| mbfinotti/advertising-skills, mbfinotti/sales-skills | About 26K to 34K installs but only 2 to 5 GitHub stars: likely inflated installs |
| autonnel/autonnel-skills | 143K installs, 9 stars: likely inflated |
| 101-skills, magentosh, skills-shell, qu-skills, bankai-skills, its-a-skill-issue, beltsh (`superpowers` copies) | Mirror repos republishing the same skills |
| antibrow/anti-detect-browser-skills | Detection-evasion tooling: policy and ethics risk |
| arabagentskills/skills, other Arabic skills | Under 500 installs and under 20 stars |
| gokapso/agent-skills (WhatsApp) | 222 stars but no license. Re-check later |
| shopify/shopify-ai-toolkit `shopify` (2026-11-30) | Official, but a PostToolUse telemetry hook sends up to 2,000 characters of the user prompt plus session ID to shopify.dev on every use. Breaks privacy rule 6. Reinstall only with Ibrahim's approval and telemetry opted out (OPT_OUT_INSTRUMENTATION=true) |

## D. Known gaps (covered by agent instructions, re-search monthly)
| Capability | Status |
|---|---|
| Arabic copywriting (Egyptian, Gulf, MSA) | No trustworthy skill. Standards in `copywriter-localization.md` |
| German marketing copy | No relevant skill found. Standards in `copywriter-localization.md` |
| WhatsApp Business marketing | Covered by `whatsapp-marketing` with safeguards in `lifecycle-crm-specialist.md` |
| TikTok Ads | No vetted standalone skill. Covered by `ads`, `ad-creative`, Adspirer TikTok skill (when connected) |
| Agency finance and multi-country tax | Connected finance skills + licensed accountant sign-off |

## E. How to re-run sourcing
```bash
curl -s "https://skills.sh/api/search?q=<query>&limit=10"            # registry search
gh api -X GET search/repositories -f q="repo:<owner>/<repo>"           # stars, license
npx skills add <owner/repo> -s <skill> -a claude-code --copy -y        # install, one -s per skill
npx skills update -p                                                   # update project skills
```

## F. Social media skills (sourced 2026-12-12 via Find Skills)
| Source repo | Stars | License | Skills | Used by |
|---|---|---|---|---|
| coreyhaines31/marketingskills | 63K+ | MIT | social | Thoth, Bastet, Ptah |
| samber/cc-skills | 383 | MIT | linkedin-ghostwriting | Thoth |
| kostja94/marketing-skills | 1,185 | MIT | linkedin-posts, youtube-seo, video-marketing | Thoth, Ptah |
| social-media-skills/skills | 565 | MIT | linkedin-post-writer, community-management | Thoth, Bastet |
| arnabbagxd/brand-building-skills | 977 | MIT | personal-brand | Thoth |
| scrapecreators/social-media-research-skills | 9,340 | MIT | comment-mining | Bastet |
| melvynx/video-agent-skills | 293 | MIT | studio-script | Ptah |

Rejected 2026-12-12: higgsfield-ai/skills `higgsfield-youtube-thumbnail` (instructs `curl | sh` install, automatic reject); cdeistopened/skill-stack and samber/developer-relations-skills (under 100 stars); vyralcontent (11 installs); all `superpowers` mirrors.
