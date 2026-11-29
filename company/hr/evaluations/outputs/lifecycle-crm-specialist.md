# WhatsApp Lead-Nurture Flow: TEST CLIENT B (Dubai aesthetic clinic)

**Owner:** lifecycle-crm-specialist · **Status:** Draft for head-of-growth review · **Date:** 2026-11-29
**Goal:** move Meta leads from ad to a booked, attended consultation.

## 1. Platform rules checked (2026-11-29)

I could not open developers.facebook.com directly from this session (the host is blocked by network settings). The points below come from Meta's official doc pages as returned by a search restricted to Meta domains. Re-check the live pages before build.

| Rule | Status | Source |
|---|---|---|
| Opt-in must be collected before sending templates and must name the business and what messages to expect | Highly supported | [Template fundamentals](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/overview.md) |
| Free-form (service) messages only inside a 24-hour customer service window. The window opens or resets each time the user messages. Outside it, only approved templates | Highly supported | [Service messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages) |
| Template categories: marketing, utility, authentication. Utility must have no promotional intent | Highly supported | [Template categorization](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-categorization) |
| Per-message pricing replaced conversation pricing on 1 July 2025 | Highly supported | [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) |
| A click-to-WhatsApp ad lead opens a free entry point window (72 hours per most pages, one page says up to 7 days) if we reply within 24 hours on mobile | Unverified: sources conflict | [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing), [Platform pricing](https://business.whatsapp.com/products/platform-pricing) |
| Service message charges from 1 October 2026 | Unverified: I cannot confirm this | [Pricing updates](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages) |
| Current UAE rate card per category | I cannot confirm this | Not retrieved |

## 2. Entry points and consent

**A. Click-to-WhatsApp (CTWA) ad.** The user sends the first message, so a 24-hour window opens. We may reply free-form. Consent for later templates is still needed: the first reply asks for it (button "Yes, keep me updated" / "No thanks").

**B. Meta lead ad (Instant Form).** No window is open. The form must carry an unticked optional checkbox: "I agree to receive messages from [Clinic] on WhatsApp about my enquiry and appointments. Reply STOP anytime." Plus a link to the privacy notice. Without the tick, the lead goes to phone or email only.

**Store in CRM:** `wa_opt_in` (yes/no), `opt_in_source`, `opt_in_timestamp`, `opt_in_text_version`, `wa_opt_out_timestamp`.
**Privacy:** treatment interest is health-related data under UAE PDPL. Collect only name, phone, treatment of interest and preferred time. No medical history over WhatsApp. Legal & Compliance Counsel to confirm (including DHA advertising rules) before launch.

## 3. The flow

| Step | Trigger / timing | Type | Message intent (copywriter-localization writes final EN + Gulf Arabic) |
|---|---|---|---|
| 1 | CTWA: within 5 min of first message | Free-form (window open) | Greet, confirm treatment interest, offer 3 consultation slots or "talk to the team". Ask for opt-in for follow-ups |
| 1b | Lead form with opt-in: within 5 min | **Utility** template | "Thanks for your enquiry about [treatment] at [Clinic]. Reply to pick a consultation time or ask a question." Buttons: Book / Ask a question |
| 2 | User replies (window opens) | Free-form | Qualify: treatment, preferred branch, day and time. Send booking link or slots |
| 3 | No reply after 24 h | **Marketing** template (opt-in required) | Soft reminder, what happens in a consultation, no prices unless clinic-approved |
| 4 | No reply after 72 h | Marketing template | Educational: "Questions people ask before a consultation" plus "talk to a coordinator" button |
| 5 | No reply after 7 days | Marketing template, last touch | "Should we keep your enquiry open?" Yes / No. No reply: stop WhatsApp, move to email nurture if consented |
| 6 | Booking confirmed | Utility template | Date, time, branch map, reschedule button |
| 7 | 24 h and 2 h before | Utility templates | Reminder, reschedule or cancel |
| 8 | No-show | Utility template, then human call | Offer a new slot once |

Utility templates contain no offers, discounts or persuasion. Anything promotional is a marketing template.

## 4. Human handoff (mandatory)

Route to a clinic coordinator, inside business hours within 15 minutes, when:
- The user taps "talk to the team" or types a free question the bot cannot answer.
- Any medical question (suitability, side effects, results, medication, pregnancy, conditions).
- Price negotiation, complaints, or any upset tone.
- Lead score reaches "hot" (treatment + time preference given).
Outside hours: auto-reply with opening times and "a coordinator will reply first thing". The coordinator replies inside the 24-hour window, or uses a utility template if it has closed.

## 5. Healthcare guardrails

- No guaranteed results, no "pain-free", "permanent" or "best in Dubai" claims, no before/after promises.
- No diagnosis or treatment suitability in chat. Standard line: "Your doctor will assess this during your consultation."
- No price or discount unless the clinic confirms it in writing.
- Check Meta health and wellness ad policies for the ads feeding this flow (paid-media-specialist).

## 6. Exit and stop rules

- STOP, "unsubscribe" or "No thanks" at any step: confirm once, set `wa_opt_out`, end all WhatsApp automation.
- Exit nurture when booked (move to steps 6 to 8), when a human takes the chat, or after step 5.
- Max 4 marketing templates per lead per enquiry. Suppress anyone who blocked or reported us.

## 7. KPIs

**Primary:** booked consultation rate = bookings ÷ WhatsApp-opted-in leads (by source: CTWA vs lead form).
**Secondary:** consultation show rate, cost per booked consultation (ad spend + WhatsApp message cost ÷ bookings), consultation-to-treatment rate, median first-response time (target under 5 minutes), handoff resolution time.
**Health:** opt-out rate per template, block/report signals, template quality rating, messaging cost per booking.
No benchmarks given: I have no verified clinic data. Set targets after 4 weeks of baseline.

## 8. CRM structure

Lifecycle stages: New lead → Opted in → Engaged → Qualified (hot) → Booked → Attended → Treated / Lost.
Lead score: treatment chosen +20, preferred time given +20, replied within 1 h +15, clicked booking link +25, no reply 7 days −30.

## 9. Gated actions (need Ibrahim's approval)

Activating the live automation, any broadcast to the lead list, importing leads into the CRM, and any spend on templates or ads. Next steps: copywriter-localization writes EN and Gulf Arabic templates. Legal reviews consent text. martech-automation-engineer wires the lead form to WhatsApp to CRM integration. Templates go to Meta for approval only after those reviews.

**Skills used:** none invoked. WhatsApp is a listed gap in the skills registry, so I used the built-in WhatsApp rules in my agent file and Meta's docs.
