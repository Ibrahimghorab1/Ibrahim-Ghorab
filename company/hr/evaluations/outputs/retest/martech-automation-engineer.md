# Retest: Abandoned checkout to WhatsApp to HubSpot (n8n spec, TEST CLIENT A)

Owner: martech-automation-engineer. Reviewer: it-manager. Date: 2026-11-29. Spec only, nothing built.
KPI it protects: checkout recovery rate (orders from messaged checkouts / messaged checkouts) and a duplicate send rate of zero. No target is set until we have real data.

## 1. Challenge to the brief: utility is not an option
Meta's template categorization page (developers.facebook.com, updated Nov 26, 2026, read 2026-11-29) lists "You left {{items}} in your cart! ... Checkout now" as a **marketing** example and says these are marketing "even if requested by users". **Confirmed.** So this flow uses a MARKETING template only, and only for contacts with WhatsApp marketing opt-in. A utility submission would be miscategorized.

Opt-in (Meta "Get opt-in for WhatsApp", updated Jun 16, 2026, read 2026-11-29): opt-in is required before messaging, must clearly name the business, Meta recommends category-specific opt-in and honoring opt-outs. **Confirmed.**
Egypt PDPL (Law 151/2020) consent for electronic marketing: not checked this session. **Unverified.** Route to legal-compliance-counsel before go-live.

## 2. Workflow: "Send abandoned checkout WhatsApp reminder (TEST CLIENT A)"
Groups: Fetch, Gate, Claim and send, Log.

| # | Node name | Type | What it does |
|---|---|---|---|
| 1 | Poll every 15 min | Schedule Trigger | Starts the run. |
| 2 | Fetch abandoned checkouts | Shopify Admin GraphQL (HTTP Request, Shopify credential) | Checkouts updated in the last 24 h. shopify.dev was blocked this session: query and field names **Unverified**. |
| 3 | Build dedupe key | Code | `key = shop_id + ":" + checkout_id`. Drops rows with no phone. |
| 4 | Age gate (the wait) | If | Passes only checkouts idle 60 min or more. This is the wait: avoids hundreds of parked Wait executions. 60 min is a setting, not a benchmark. |
| 5 | Re-check checkout still open | HTTP Request | Fresh read right before send. If `completedAt` is set or an order exists, exit and log `skipped_converted`. |
| 6 | Look up HubSpot contact | HubSpot node | Search by E.164 phone, then email. |
| 7 | Consent gate | If | Pass only if `whatsapp_marketing_opt_in = true`, `opt_in_timestamp` present, `opt_in_source` present and `whatsapp_opt_out` not true. Fail branch logs `skipped_no_consent`, sends nothing. |
| 8 | Claim send slot | Postgres: `INSERT ... ON CONFLICT (dedupe_key) DO NOTHING RETURNING id` | **The idempotency node.** Table `wa_send_log` has a UNIQUE constraint on `dedupe_key`. No row returned means another run already claimed it, so the item stops. Claim precedes send, so overlapping runs cannot both send. |
| 9 | Send WhatsApp marketing template | HTTP Request to WhatsApp Cloud API, Bearer credential | Approved Egyptian Arabic marketing template, variables: first name, checkout link. Retry ON only for HTTP 429 and 5xx, 3 tries, 30 s apart. |
| 10 | Mark sent | Postgres UPDATE | Stores `wamid`, `status=sent`, timestamp. |
| 11 | Log to HubSpot | HubSpot node | Updates contact properties `last_abandoned_checkout_id`, `last_wa_template`, `last_wa_sent_at` (overwrite, so repeats are harmless) and creates one note only if `hubspot_logged=false` in `wa_send_log`, then sets it true. **Enforced by node 8's row plus the `hubspot_logged` flag read in this node.** |

Opt-out handling (companion workflow "Record WhatsApp opt-outs"): WhatsApp webhook, If the reply is STOP or the user taps the opt-out button, HubSpot sets `whatsapp_opt_out=true`. Node 7 then blocks future sends.

### Error branch and retries
- Nodes 2, 5, 6, 9, 11: `onError: continueErrorOutput`, wired to "Mark failed" (Postgres `status=failed`, error code).
- Node 9 timeout: **no automatic retry.** Cloud API idempotency keys not verified (**Unverified**), so a retry could double-send. Row set `status=unknown` for manual review.
- Workflow Error Trigger workflow posts to Slack #martech-alerts: workflow name, execution ID, dedupe key. No phone, name or cart contents in alerts.
- Rows `pending` over 2 h trigger a Slack alert.

### Credentials (per n8n-credentials-and-security skill)
Native n8n credentials only, bound by ID after `list_credentials`, created by the client in the n8n UI: Shopify custom app token (read-only checkouts, orders, customers; scope names **Unverified**), WhatsApp `httpBearerAuth` with a System User token, HubSpot private app (contacts, notes), Postgres user limited to `wa_send_log`. No tokens in Set nodes, headers, `$vars` or chat.

### Privacy
Phone numbers stay in Shopify, HubSpot and `wa_send_log` (minimum fields, retention set by legal). Nothing else leaves the systems of record.

## 3. Test plan (staging, TEST CLIENT A dev store, Meta test number)
1. Opted-in, checkout idle 60 min: one send, one note. 2. Same checkout next poll: node 8 returns no row, no send. 3. Two executions started together: one row, one send. 4. No consent, opt-out or missing timestamp: no send. 5. Checkout completed between polls: node 5 exits. 6. Pinned 429 then 200: one send; pinned timeout: `status=unknown`, alert, no retry. 7. HubSpot 500: note retried next run via `hubspot_logged=false`. 8. Template paused by Meta: error branch, alert.
Pass: zero duplicates, every failure visible in Slack.

## 4. Go-live gate
APPROVAL NEEDED | Action: Activate workflow on TEST CLIENT A live Shopify store and WhatsApp number, sending a marketing template | Current: inactive, staging only | Proposed: active, polling every 15 min, opted-in contacts only | Cost or risk: WhatsApp marketing messages are charged per delivered message, EGP rate not checked today (Unverified); messages sent cannot be recalled; wrong consent data risks blocks and PDPL exposure | Why: staging tests 1 to 8 pass, legal confirms PDPL consent basis, template approved as MARKETING | How we measure it: recovery rate, duplicate send rate (target zero), block and opt-out rate, reviewed 14 days after launch | Rollback: deactivate workflow in n8n (instant), `wa_send_log` keeps audit trail

Data still needed from client: opt-in wording and where consent lives, approved template text, WABA ID, n8n hosting type.

## Certainty summary
Confirmed (read 2026-11-29): Meta template categorization, Meta opt-in rules. Unverified: Shopify API names and scopes, Cloud API idempotency, Egypt PDPL marketing consent article, message pricing.

## Skills
- Invoked: `n8n-workflow-lifecycle-official` (naming, groups, test before publish), `n8n-credentials-and-security-official` (credential types, bind by ID), `shopify-admin` (returned only a deprecation notice; flag to talent-architect to replace with `shopify`).
- Not invoked: `conversion-tracking` (no tracking change in this flow), `security-and-hardening` (credential skill covered the scope for a spec), `engineering:testing-strategy` (test plan written directly, small scope), `zapier:zapier-explore` (platform is n8n).
