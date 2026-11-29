# Access Checklist: TEST CLIENT A (Shopify, Meta, TikTok, GA4)

**Owner:** IT Manager · **Version:** 1.0 · **Date:** 2026-11-29 · **Status:** Draft for Ibrahim's approval
**Scope:** Onboarding and offboarding of agency access. TEST CLIENT only. No access has been requested or granted.

## 1. Rules that apply to every platform

1. **The client stays the owner.** The client creates and owns every account, store, portfolio and property. We are added as a partner or collaborator. We never take over ownership.
2. **No password sharing, ever.** If a client offers a login, we decline and send this checklist instead. No credentials in email, WhatsApp, chats, this repo or agent files.
3. **Least privilege.** Start at the lowest role that lets the assigned specialist do the job. Upgrade only with a written reason.
4. **Named people only.** Each person uses their own company login with 2FA on. No shared "agency@" logins.
5. **Ibrahim approves** every access request before it is sent, and every removal (CLAUDE.md section 4).
6. **Log everything** in the client access register (platform, asset, role, person, date granted, approved by, review date).

## 2. Before we ask the client for anything

- [ ] Ibrahim approves the scope of work and which platforms we need.
- [ ] Our agency Meta business portfolio and TikTok Business Center exist, each with at least 2 admins with 2FA (no single point of failure).
- [ ] We send the client our IDs (Meta portfolio ID, TikTok Business Center ID, agency Google account email for GA4, Shopify Partner organization name).
- [ ] Client names one internal owner who will approve and later revoke access.

## 3. Platform checklists

### Meta (Business portfolio / Business Manager)
Method: **Partner access** (portfolio-to-portfolio). The client adds our business portfolio as a partner and shares only the assets we need.
- [ ] Client: Business Settings > Users > Partners > Add > "Give a partner access to your assets", enters our portfolio ID.
- [ ] Assets to share: ad account, Facebook Page, Instagram account, dataset/Pixel, catalog (only if running catalog ads).
- [ ] Permissions: ad account "manage campaigns" level only if we run ads; "view performance" for reporting-only work. No full control of the client portfolio.
- [ ] Inside our portfolio, assign the shared assets to named staff only (paid-media-specialist, analytics-tracking-specialist).
- [ ] Do not accept being added as a person/admin on the client's portfolio.
- Certainty: **Highly supported.** Steps come from search summaries citing Meta Business Help Center (article 708679622611131) and agency guides, checked 2026-11-29. Direct fetch of facebook.com was blocked by our network, so I cannot confirm the exact current menu labels.

### TikTok (Business Center)
Method: **Partner in Business Center.** The client adds our Business Center as a partner, then shares assets.
- [ ] Client adds partner by our Business Center ID (Partners > Add partner).
- [ ] Client shares the ad account with permission **Operator** (to run campaigns) or **Analyst** (reporting only). Admin only if Ibrahim approves a documented need.
- [ ] Share the TikTok account for ad delivery and Pixel/Events only if needed.
- [ ] Note: TikTok lets admins upgrade partner permissions but not downgrade them; to downgrade, the partner must be removed and re-added. So start low.
- Certainty: **Confirmed via TikTok Ads Help Center search results** (articles "How to add partners to your Business Center", "How to change the ad account permissions for your Business Center partner", "About Business Center roles and permissions"), checked 2026-11-29. Direct page fetch was blocked.

### GA4 (and GTM)
Method: **User added by the client** in Admin > Access management, at property level (not account level) where possible.
- [ ] Default role: **Analyst** for reporting, **Marketer** if we manage audiences, key events or attribution settings, **Editor** only for tracking setup work. **Administrator: no** (client keeps user management).
- [ ] Apply data restrictions (no cost metrics, no revenue metrics) when the person does not need them.
- [ ] Add named agency Google accounts, not a shared one.
- [ ] Link GA4 to the client's ad accounts from the client side; we do not need Admin for this if the client does it.
- [ ] GTM: container-level "Publish" only for the analytics-tracking-specialist; others "Read".
- Certainty: **Highly supported.** Role hierarchy (Administrator, Editor, Marketer, Analyst, Viewer) from Google Analytics Help "[GA4] Access and data-restriction management" (answer 9305587), via search, 2026-11-29. Exact data-restriction options: I cannot confirm this from a live fetch. GTM permission names: I cannot confirm this (not checked this session).

### Shopify
Method: **Collaborator account** requested from our Shopify Partner Dashboard. Never a staff login using the owner's password.
- [ ] Client sends us the 4-digit **collaborator request code** (Settings > Users and permissions). They can regenerate it afterwards.
- [ ] We request only the sections needed (for example Themes, Online Store, Products, Apps for CRO work; Orders read only if tracking QA requires it).
- [ ] Client reviews and approves the request and can edit permissions later.
- [ ] No access to Payments, Payouts, Billing or Users and permissions for agency staff.
- [ ] App installs, theme publishing and checkout changes need client sign-off; any paid app needs Ibrahim's approval.
- Note: collaborator accounts do not count toward the store's staff limit.
- Certainty: **Confirmed via Shopify Help Center and shopify.dev search results** ("Collaborator permissions", changelog "collaborator request code now required"), checked 2026-11-29. Direct fetch of help.shopify.com was blocked.

## 4. Verification on day 1
- [ ] Each person logs in with their own account and confirms they see only the agreed assets.
- [ ] Screenshot of roles saved to `clients/test-client-a/access/` (no credentials in screenshots).
- [ ] Access register updated with review date (every 90 days).

## 5. Offboarding (end of contract, or a staff member leaves)

**Client ends with us** (Ibrahim approves the removal plan first):
- [ ] Export our reports and deliverables the client is owed before access ends.
- [ ] Confirm the client holds owner/admin access on every asset (no orphaned accounts).
- [ ] Meta: client removes our portfolio as partner (this revokes access to all shared assets), or we remove ourselves from the shared assets.
- [ ] TikTok: client removes our Business Center as partner.
- [ ] GA4 and GTM: remove all agency users.
- [ ] Shopify: client removes the collaborator account; any API tokens or apps we installed are listed and handed over or removed.
- [ ] Revoke any third-party connectors we linked (Supermetrics, Composio, n8n credentials) for this client.
- [ ] Written confirmation to the client listing every access removed, with date.
- [ ] Access register marked "closed".

**Staff member leaves the agency:**
- [ ] Remove them from our Meta portfolio and TikTok Business Center the same day (client access drops automatically).
- [ ] Remove their personal Google account from client GA4/GTM; remove their Shopify Partner staff access.
- [ ] Rotate any shared tool credentials they could see in the password manager.

## 6. Incident triggers
Lost access, suspicious login, ad account restriction or an unknown user on a client asset: freeze changes, notify Ibrahim and the client the same day, follow the incident response runbook.

## Skills used
No skill was formally loaded in this session. The checklist applies the principles of my assigned `security-and-hardening` (least privilege, no shared credentials), `engineering:documentation` (checklist format) and `operations:risk-assessment` (single-admin and orphaned-account risks). Recommendation: load these skills formally in the next revision.

## Verification note
Official help pages (facebook.com, support.google.com, help.shopify.com, ads.tiktok.com) were blocked by this environment's network, so all checks above come from web search results of those official pages on 2026-11-29. Re-verify against the live pages before first real client use.
