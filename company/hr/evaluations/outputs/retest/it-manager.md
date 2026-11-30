# Tool proposal: social scheduling for client posting

**Owner:** IT Manager | **Requested by:** Creative | **Date:** 2026-11-29 | **Status:** Recommendation, purchase gated
**KPI this protects:** zero credential leaks and time to client access (days from signed client to first scheduled post), with stack cost per client as the cost guardrail.

## 1. Problem

Creative needs to schedule client posts with review before publishing. Can Buffer, already connected, do this?

What I checked (read-only, 2026-11-29, Buffer connector `get_account`):
- The connected Buffer organization has limits of **3 channels, 0 extra members, 10 scheduled posts**. Confirmed (live account data).
- This matches a free-tier profile. Inference: I could not open Buffer's pricing page to confirm the plan name.
- The account is registered to a **personal Gmail address**, not an agency-domain address, with 1 member. Confirmed.

Today Buffer cannot cover more than one small client. The gap is limits and ownership, not proven missing features.

## 2. Data still needed before choosing

1. Clients and channels per client, next 6 months. 2. Whether clients must approve inside the tool. 3. Platforms required. 4. Seats needed. Without item 1, any cost comparison is a guess.

## 3. Options

| Option | What it is | Cost | Setup effort |
|---|---|---|---|
| A. Keep Buffer as is | Current limits | No added cost (current limits Confirmed) | None |
| B. Upgrade Buffer | Paid plan, agency-owned account | I cannot confirm this (buffer.com blocked by this environment's network on 2026-11-29) | Low: connector already works |
| C. Hootsuite | Dedicated tool | I cannot confirm this (hootsuite.com blocked, 2026-11-29) | Medium: new vendor, untested connector |
| D. Sprout Social | Dedicated tool | I cannot confirm this (sproutsocial.com blocked, 2026-11-29) | Medium to high: new vendor, no tested connector |
| E. Native schedulers (Meta Business Suite, TikTok, LinkedIn) | Free platform tools | No licence cost (Inference) | Low, but no shared calendar or approvals |

Feature claims about C and D (approval workflows, client portals) are Unverified: I could not read the vendor pages today.

## 4. Security and access risk

Threat model (`security-and-hardening`): the tool holds OAuth tokens that publish to client pages. Assets: publishing rights, brand reputation, comments or DMs it pulls in.

Rules that apply to any option:
- The tool account is owned by an agency-domain admin address with 2FA, never a personal address.
- Channels connect by OAuth through the client's own Business Manager or partner access. No client passwords are shared or stored.
- Per-user seats with least privilege: Creative drafts, an approver publishes. No shared logins.
- Offboarding: on client exit, disconnect channels in the tool and remove the agency partner in the client's Business Manager the same day. On staff exit, remove the seat and review its scheduled queue.
- Comments and DMs pulled into the tool may contain personal or health data (clinic clients). Check the vendor's DPA and data location before connecting EU or clinic accounts (GDPR, UAE PDPL, Egypt PDPL).

### Risk register (`operations:risk-assessment`)

| Risk | Likelihood | Impact | Level | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|
| Buffer account on a personal Gmail: lost access or ex-staff keeps client tokens | Medium | High | High | Move ownership to an agency admin address with 2FA before connecting any client channel | IT Manager | Open |
| Post published to wrong client page | Medium | High | High | Separate workspaces or tags per client, approval step before publish | Creative Director | Open |
| Shared login or password used to connect a channel | Medium | High | High | OAuth via partner access only; written in onboarding checklist | IT Manager | Open |
| Client PII or health data stored with vendor without DPA | Low | High | Medium | DPA review by Legal before connecting clinic or EU clients | Legal & Compliance Counsel | Open |
| Plan cost rises with channel count | Medium | Medium | Medium | Price per client tracked in `stack.md`; review quarterly | IT Manager | Open |
| New vendor without a working Claude connector slows automation | Medium | Medium | Medium | Prefer a tool already connected; test any Composio path before buying | MarTech & Automation Engineer | Open |

## 5. Recommendation

1. **Do not buy a new dedicated tool yet.** Buffer is connected and working, so setup effort and new-vendor risk are lowest; its limits and ownership are fixable.
2. **Now (no cost):** move the Buffer account to an agency-owned admin address with 2FA, then collect the data in section 2.
3. **Then:** compare cost per client channel from each vendor's own pricing page.
4. Choose C or D only for a confirmed need Buffer cannot meet.

APPROVAL NEEDED | Action: Upgrade Buffer to a paid plan under an agency-owned account | Current: free-tier limits (3 channels, 0 extra members, 10 scheduled posts) on a personal Gmail account | Proposed: paid Buffer plan sized to confirmed client channel count | Cost or risk: I cannot confirm this (price unverified, buffer.com blocked 2026-11-29); recurring subscription, reversible by downgrade | Why: current limits cannot cover one multi-channel client; Buffer is the only option already connected | How we measure it: time to client access under 3 working days and zero credential leaks, reviewed 30 days after upgrade | Rollback: downgrade or cancel at end of billing period, reconnect channels natively

APPROVAL NEEDED | Action: Change Buffer account ownership to an agency admin address | Current: personal Gmail owner, 1 member | Proposed: agency-domain admin owner with 2FA | Cost or risk: no cost; brief risk of disconnecting channels during the move | Why: personal ownership is a High access risk | How we measure it: ownership verified in Buffer settings by 2026-12-06 | Rollback: none needed; old owner kept as member until checked

Note: buffer.com, hootsuite.com and sproutsocial.com must be allowed in this cloud environment's network settings (a gated change) for me to verify prices here.

## Skills used

- **Invoked:** `security-and-hardening` (threat model, least privilege, secrets rules), `operations:risk-assessment` (risk register).
- **Not invoked:** `operations:vendor-review` (not required by brief; no verified pricing or vendor terms to review yet). Buffer connector used read-only (`get_account`) for current limits; no posts, channels or settings changed.
