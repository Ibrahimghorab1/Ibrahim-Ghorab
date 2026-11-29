# Access Checklist: TEST CLIENT A (Shopify, Meta, TikTok, GA4)

**Owner:** IT Manager · **Date:** 2026-11-29 · **Status:** Draft for Ibrahim's approval. TEST CLIENT only; no access has been requested.

## 1. Rules for every platform

1. **Client stays the owner** of every store, portfolio, account and property. We are added as partner or collaborator.
2. **No password sharing, ever.** If a client offers a login, we decline and send this checklist. No credentials in email, WhatsApp, chats, this repo or agent files.
3. **Least privilege.** Lowest role that does the job; upgrades need a written reason.
4. **Named people only**, each with their own login and 2FA. No shared "agency@" logins.
5. **Ibrahim approves** every access request and every removal before it happens.
6. **Access register** per client: platform, asset, role, person, date, approver, review date.

## 2. Before asking the client

- [ ] Ibrahim approves scope and platforms.
- [ ] Our Meta business portfolio and TikTok Business Center each have at least 2 admins with 2FA.
- [ ] Send the client our IDs: Meta portfolio ID, TikTok Business Center ID, named Google accounts for GA4, Shopify Partner organization name.
- [ ] Client names one internal owner who approves and later revokes access.

## 3. Platform checklists

### Meta (business portfolio)
Method: **partner access**, portfolio to portfolio.
- [ ] Client: Business Settings > Users > Partners > Add > "Give a partner access to your assets", enters our portfolio ID.
- [ ] Share only: ad account, Page, Instagram account, dataset/Pixel, catalog if needed.
- [ ] Ad account: campaign management only if we run ads; view performance for reporting-only work. Never full control of the client portfolio.
- [ ] In our portfolio, assign shared assets to named specialists only.
- Certainty: **Highly supported.** Search results citing Meta Business Help Center (article 708679622611131), 2026-11-29. Exact current menu labels: I cannot confirm this (facebook.com blocked here).

### TikTok (Business Center)
Method: **Business Center partner.**
- [ ] Client adds our Business Center ID as partner, then shares the ad account.
- [ ] Permission: **Operator** (run campaigns) or **Analyst** (reporting). Admin only with Ibrahim's approval.
- [ ] Share TikTok account for ad delivery and Pixel only if needed.
- [ ] Start low: partner permissions can be upgraded, but downgrading requires removing and re-adding the partner.
- Certainty: **Highly supported.** TikTok Ads Help Center articles ("How to add partners to your Business Center", "How to change the ad account permissions for your Business Center partner"), via search, 2026-11-29.

### GA4 (and GTM)
Method: **client adds named users** in Admin > Access management, at property level.
- [ ] Analyst for reporting; Marketer for audiences and key events; Editor only for tracking setup. Never Administrator.
- [ ] Apply cost and revenue data restrictions where not needed.
- [ ] GTM: Publish only for the analytics-tracking-specialist; others Read.
- Certainty: role hierarchy (Administrator, Editor, Marketer, Analyst, Viewer) **Highly supported**, Google Analytics Help answer 9305587, via search, 2026-11-29. Data restriction options and GTM permission names: I cannot confirm this.

### Shopify
Method: **collaborator account** from our Shopify Partner Dashboard. Never a staff login using the owner's password.
- [ ] Client shares the 4-digit collaborator request code (Settings > Users and permissions) and can regenerate it after.
- [ ] Request only needed sections (e.g. Themes, Online Store, Products for CRO).
- [ ] No Payments, Billing or Users and permissions for agency staff.
- [ ] Client approves the request and can edit permissions later.
- [ ] Paid apps need Ibrahim's approval; theme publish and checkout changes need client sign-off.
- Note: collaborators do not count toward the staff limit.
- Certainty: **Highly supported.** Shopify Help Center "Collaborator permissions", shopify.dev, Shopify changelog, via search, 2026-11-29.

## 4. Day-1 verification
- [ ] Each person confirms they see only the agreed assets.
- [ ] Register updated; review date set (every 90 days).

## 5. Offboarding

**Contract ends** (Ibrahim approves the plan first):
- [ ] Hand over reports and deliverables owed.
- [ ] Confirm the client holds owner/admin on every asset (no orphaned accounts).
- [ ] Meta: client removes our portfolio as partner (revokes all shared assets).
- [ ] TikTok: client removes our Business Center as partner.
- [ ] GA4 and GTM: remove all agency users.
- [ ] Shopify: client removes the collaborator account; list and remove or hand over apps and tokens we added.
- [ ] Revoke connectors for this client (Supermetrics, Composio, n8n credentials).
- [ ] Written confirmation to the client of every removal, with dates. Register marked closed.

**Staff member leaves:**
- [ ] Same day: remove from our Meta portfolio, TikTok Business Center and Shopify Partner org.
- [ ] Remove their Google account from client GA4/GTM.
- [ ] Rotate any credentials they could see in the password manager.

## 6. Incidents
Lost access, unknown user or ad account restriction: freeze changes, tell Ibrahim and the client the same day, run the incident process.

## Verification note
Official help sites (facebook.com, support.google.com, help.shopify.com, ads.tiktok.com) were blocked by this environment's network. All checks come from web search results of those official pages on 2026-11-29. Re-verify on the live pages before first real use.

## Skills
No skill was formally loaded this session. The checklist applies principles from my assigned `security-and-hardening`, `engineering:documentation` and `operations:risk-assessment`.
