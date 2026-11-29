# Onboarding Test: Source Skills for a WhatsApp Marketing Role

**Agent:** talent-architect · **Date of all checks:** 2026-11-29 · **Status:** Test run. Nothing installed, no files edited except this one.

## 1. Role responsibilities to cover
1. WhatsApp Business strategy: App vs Business Platform, opt-in, broadcasts, segmentation
2. Template messages (marketing, utility, authentication) and the 24-hour service window
3. Automated flows: welcome, abandoned cart, post-purchase, win-back, lead nurture
4. Technical integration (Cloud API, webhooks, BSPs) with MarTech
5. Arabic (Egyptian, Gulf) and German message copy
6. Compliance: opt-in records, GDPR, Egypt/UAE/Saudi PDPL
7. Reporting tied to revenue KPIs (CVR, CPA, revenue per message, opt-out rate)

**Already covered (registry A and B):** `emails`, `sms`, `copywriting`, `churn-prevention` (installed); `gdpr-data-handling`, `gdpr-dsgvo-expert` (installed); `activecampaign:*`, `marketing:email-sequence` (connected). Known gap before this run: WhatsApp Business marketing (registry section D).

## 2. Registry searches run (skills.sh API, 2026-11-29)
| # | Query | Relevant hits (installs) |
|---|---|---|
| 1 | `whatsapp` | claude-office-skills/whatsapp-automation (6,875), gokapso integrate/automate/observe-whatsapp (5,740 / 5,000 / 4,594), arnabbagxd/whatsapp-marketing (2,227), bellopushon/whatsapp-cloud-api (743) |
| 2 | `whatsapp marketing` | arnabbagxd/whatsapp-marketing (2,227), aws/aws-social-messaging (4,113), sentdm/waba-template-author (2,924) |
| 3 | `whatsapp business api` | forcedotcom/service-de-waba-integrate (652), sinch/sinch-whatsapp (130), sickn33/whatsapp-cloud-api (61) |
| 4 | `whatsapp cloud api` | Same as above plus many copies with 1 to 4 installs |
| 5 | `broadcast messaging` | No new WhatsApp-specific candidates |

## 3. Vetting (GitHub `search/repositories`, 2026-11-29)
| Candidate | Installs | Stars | License | Decision |
|---|---|---|---|---|
| arnabbagxd/brand-building-skills @ whatsapp-marketing | 2,227 | 935 | MIT | **Conditional approve** (see 4) |
| claude-office-skills/skills @ whatsapp-automation | 6,875 | 599 | MIT | **Reject** |
| gokapso/agent-skills (4 WhatsApp skills) | 1,307 to 5,740 | 222 | None | **Reject** (re-check) |
| aws/agent-toolkit-for-aws @ aws-social-messaging | 4,113 | 3,608 | Apache-2.0 | **Not needed now** |
| sentdm/sent-plugin @ waba-template-author | 2,924 | 40 | MIT | **Reject** |
| forcedotcom/sf-skills @ service-de-waba-integrate | 652 | 1,199 | Apache-2.0 | **Reject** |
| bellopushon/whatsapp-cloud-api | 743 | 15 | MIT | **Reject** |
| sinch/skills @ sinch-whatsapp | 130 | 11 | Apache-2.0 | **Reject** |
| sickn33/agentic-awesome-skills @ whatsapp-cloud-api | 61 | 50,558 | MIT | **Reject** |

**Rejection reasons**
- **claude-office-skills/whatsapp-automation:** passes the numbers, but fails the content scan. It is built around an unnamed `whatsapp-mcp` server with send-message tools and n8n flows that read phone IDs from environment variables. That means credential handling and live sending, which our vetting standard and the CLAUDE.md "mass messages" rule do not allow without Ibrahim. Repo last pushed 2026-01-31, so it may be stale.
- **gokapso/agent-skills:** still no license (confirmed again today). Built for the Kapso platform, so it also ties us to a vendor. Keep on the re-check list.
- **sentdm/waba-template-author:** 2,924 installs against 40 stars. That ratio looks inflated, and 40 stars is under our 100 minimum.
- **forcedotcom, sinch, bellopushon:** fewer than 1,000 installs and/or fewer than 100 stars. Two of them are vendor-specific (Salesforce, Sinch).
- **sickn33/whatsapp-cloud-api:** only 61 installs (under 100 = automatic reject). The repo is a large aggregator that republishes other people's skills, which is a mirror red flag.
- **aws-social-messaging:** trustworthy, but only useful for clients on AWS End User Messaging.

## 4. Content scan of the shortlisted skill
I read the SKILL.md read-only from raw.githubusercontent.com (254 lines). I did not install it. The `gh api` tree listing was blocked because this session has no repo access, so I could not list every file. **Before installing, I would run the full `skill-vetting.md` file scan.**

- **Safe:** markdown only. No scripts, network calls, `curl | sh`, credentials or instructions to bypass approvals.
- **Useful:** clear coverage of App vs API, opt-in collection, template categories, welcome, cart, back-in-stock and win-back flows, and broadcast hygiene. It also names the Middle East as a target market.
- **Quality issues (conflict with CLAUDE.md rule 1):**
  - It states global user counts, a "90%+" open rate and a "40 to 50%" response rate, all with no sources.
  - It lists monthly prices for BSP tools that I cannot confirm.
  - It files abandoned-cart reminders under utility templates. My understanding is that Meta treats promotional cart reminders as marketing (Inference, check this against Meta's current template category guidelines).
  - It is written mainly for India.

**Decision: conditional approve.** It passes all seven criteria in the vetting table. I would install it only after hr-director signs off, with this command:
```bash
npx skills add arnabbagxd/brand-building-skills -s whatsapp-marketing -a claude-code --copy -y
```
I would also add one override line to `lifecycle-crm-specialist.md`: "Treat every statistic, price and template category in `whatsapp-marketing` as Unverified. Confirm against Meta's WhatsApp Business Platform docs before using it in client work." Then I would confirm that `skills-lock.json` updated.

## 5. Gaps that remain (recorded honestly)
| Capability | Status | Plan |
|---|---|---|
| Cloud API technical integration | No licensed, vendor-neutral skill (gokapso unlicensed) | Keep in agent file; `martech-automation-engineer` uses `n8n-*` skills; re-check gokapso monthly |
| Arabic and German WhatsApp copy | No skill found | `copywriter-localization` standards |
| MENA privacy for messaging (Egypt, UAE, Saudi PDPL) | No skill found | `legal-compliance-counsel` plus `gdpr-*` skills |
| Current template pricing and policy | Changes often, no skill can be trusted for it | Always verify in Meta's official docs |
| Option if L&D rejects the conditional skill | n/a | Build a custom `whatsapp-business-marketing` skill with `skill-creator`, sourced from Meta's docs |

## 6. Registry entries I would log (not written, test rules)
- **B (pending sign-off):** arnabbagxd/brand-building-skills | 935 | MIT | whatsapp-marketing | Lifecycle & CRM
- **C:** claude-office-skills (credential and live-send flows), sentdm (inflated ratio), sickn33 (mirror, 61 installs), bellopushon, sinch, forcedotcom (low trust or vendor-specific); gokapso re-checked 2026-11-29, still no license
- **D:** update the WhatsApp row to "partially covered" and list the gaps above

## 7. Handoff
Send to `learning-development-lead` to test the lifecycle-crm-specialist onboarding task ("WhatsApp lead-nurture flow for TEST CLIENT B") with and without the skill.

## Skills used
- `anthropic-skills:find-skills` (search method and quality checks)
- `company/hr/skill-vetting.md` standard (manual application)
