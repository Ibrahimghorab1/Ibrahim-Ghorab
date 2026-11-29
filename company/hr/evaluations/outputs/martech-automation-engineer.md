# Onboarding Test: Meta Lead to HubSpot to WhatsApp to Slack (n8n design)

**Agent:** martech-automation-engineer · **Client:** TEST CLIENT B (fictional Dubai aesthetic clinic) · **Status:** Design only. Nothing built, connected or sent.

## 1. Spec
- **Workflow name:** `Route Meta clinic leads to HubSpot and sales` (tags: `leads`, `test-client-b`, `whatsapp`)
- **Trigger:** new Meta Instant Form submission. **Owner:** martech-automation-engineer, reviewed by it-manager.
- **Success metric:** speed to lead (submission to Slack alert under 2 min, target 95% of leads), failure rate under 1%, zero WhatsApp messages sent without recorded opt-in.
- **Fields:** leadgen_id, form_id, ad_id, campaign_id, created_time, full_name, phone, email, treatment_interest, preferred_language (EN/AR), consent_whatsapp, consent_privacy.

## 2. Nodes (main path)
| # | Node name | Type | Purpose |
|---|---|---|---|
| 1 | Receive Meta lead | Facebook Lead Ads Trigger | Fires on new lead for the TEST CLIENT B page and form |
| 2 | Normalize lead fields | Edit Fields (Set) | Map form answers to clean keys, phone to E.164, trim text, add `source=meta_lead_ad` |
| 3 | Validate required fields | If | Phone or email present, consent_privacy true. False branch goes to node 12 |
| 4 | Check duplicate lead | HubSpot: Search contacts | By email, then phone. Stops a re-submission creating a second contact |
| 5 | Upsert HubSpot contact | HubSpot: Create or Update contact | Writes contact, lifecycle stage `lead`, lead source, campaign IDs, consent fields with timestamp and form ID as proof |
| 6 | Check WhatsApp opt-in | If | `consent_whatsapp === true` AND phone valid. False branch skips to node 9 |
| 7 | Send WhatsApp template | WhatsApp Business Cloud: Send template | Pre-approved utility template in EN or AR by preferred_language. No treatment details, prices or outcomes in the message |
| 8 | Log WhatsApp result to HubSpot | HubSpot: Update contact | Stores message ID, status, sent_at |
| 9 | Alert sales in Slack | Slack: Send message | Private `#test-client-b-leads`: first name, treatment interest, WhatsApp sent yes/no, HubSpot record link. No phone or email in Slack |
| 10 | Done | No-op | End of happy path |

**Consent rules (built into nodes 3 and 6):**
- WhatsApp only if the lead ticked a separate, unticked-by-default WhatsApp opt-in on the form. Privacy consent alone does not count as WhatsApp opt-in.
- Consent evidence (form ID, question text version, timestamp) is stored on the HubSpot contact.
- Template carries an opt-out line ("Reply STOP to stop messages"). A separate inbound workflow sets `whatsapp_opt_out=true` in HubSpot, and node 6 also checks that flag on returning contacts.
- Healthcare: template copy says the clinic will contact them to book a consultation. No guaranteed results, no diagnosis, no before/after claims (CLAUDE.md rule 5).

## 3. Error handling and retry
- **Retry on fail** on nodes 4, 5, 7, 8, 9: 3 tries, 5 s wait.
- **Error outputs:** nodes 5 and 7 set `onError: continueErrorOutput`. A HubSpot failure stops the WhatsApp send (no message to a lead we cannot track) and routes to node 11. A WhatsApp failure still lets Slack fire, with "WhatsApp FAILED, call manually".
- **11. Write to dead-letter table** (n8n Data Table `failed_leads`): leadgen_id, failing node, error message, timestamp. Lets ops replay the lead. No silent drops.
- **12. Alert ops on invalid lead** (Slack `#automation-alerts`): leadgen_id and reason only.
- **Error workflow** `Alert on lead workflow failure` (Error Trigger + Slack to `#automation-alerts`) is set as the workflow's error workflow, catching anything the branches miss.
- **Idempotency:** leadgen_id stored on the contact, so a replay does not double-message.
- **Node groups** (more than 7 boxes): `Ingest and validate` (2-3), `Sync CRM` (4-5), `Message lead` (6-8), `Notify` (9), `Handle failures` (11-12).

## 4. Credential storage
- All secrets live in the n8n credential system, encrypted at rest. None in Set nodes, expressions, `$vars` or SDK code (n8n-credentials-and-security skill, non-negotiable 1).
- Credentials needed (created by a human in the n8n UI, not by me): Facebook Lead Ads OAuth2, HubSpot App Token (private app, scopes limited to contacts read/write), WhatsApp API (system user token, not a personal token), Slack OAuth2 bot.
- Separate TEST and LIVE credentials, labeled `TEST CLIENT B - <service> - TEST`. Bind each node by credential ID after `list_credentials`, then open every node and confirm the right one is selected.
- Least privilege, documented token owner, rotation every 90 days. A secret pasted in chat is treated as leaked.

## 5. Test plan (staging only)
1. **Validate:** `validate_workflow`, then `get_workflow_details` to confirm every connection, including error outputs.
2. **Pinned data** via `prepare_workflow_pin_data`, cases:
   - A: full lead, both consents, EN. Expect contact, WhatsApp EN, Slack.
   - B: AR lead. Expect AR template.
   - C: WhatsApp opt-in false. Expect contact and Slack, no WhatsApp.
   - D: missing phone and email. Expect ops alert, nothing else.
   - E: duplicate of A. Expect update, no second message.
   - F: HubSpot 500 (mocked). Expect retry x3, dead-letter row, no WhatsApp.
   - G: WhatsApp template error (mocked). Expect Slack "call manually".
   - H: returning contact with whatsapp_opt_out true. Expect no message.
3. **Side effects:** Data Table write (node 11) runs for real in `test_workflow`, so it points to a test table. Ask before running.
4. **End to end:** Meta Lead Ads Testing Tool, HubSpot sandbox, WhatsApp test number, Slack test channel.
5. **Pass:** all 8 cases match, zero unconsented sends, alert received within 2 min.
6. **Go live:** gated. Needs Ibrahim's approval (live client system, message sending, possible paid WhatsApp conversations).

## 6. Platform requirements relied on
I could not re-check sources today (2026-11-29) because external actions were not allowed in this test. Status: Highly supported, not re-verified.
- WhatsApp: business-initiated messages outside the 24-hour customer service window need an approved template, and opt-in is required before messaging (Meta WhatsApp Business Messaging Policy). Current pricing per message: **I cannot confirm this.**
- Meta Lead Ads: retrieving lead data needs the `leads_retrieval` permission and a Page token. Custom consent checkboxes are available on Instant Forms. **I cannot confirm this is current.**
- Exact current n8n node versions and operation names: **I cannot confirm.**
- UAE PDPL (Federal Decree-Law 45/2021) treats health data as sensitive. Applicability to a Dubai clinic (including DHCC free zone rules) needs legal-compliance-counsel review: **I cannot confirm this.**

**Recommendation:** legal-compliance-counsel signs off the EN and AR consent wording before build.

## Skills used
`n8n-workflow-lifecycle-official`, `n8n-credentials-and-security-official`. Applied company SOP and CLAUDE.md rules.
