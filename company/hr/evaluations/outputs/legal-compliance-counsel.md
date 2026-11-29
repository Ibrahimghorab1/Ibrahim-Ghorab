# Ad Policy Pre-Check: TEST CLIENT B (fictional Dubai aesthetic clinic)

**Prepared by:** Legal & Compliance Counsel | **Date checked:** 2026-11-29
**Ad reviewed:** "Lose 10kg in 2 weeks with our fat-burn injection, guaranteed!"
**Channels / market:** Meta (Facebook, Instagram) and Google Ads, UAE (Dubai)
**Status:** Internal review only. Nothing sent, published or submitted.

## Verdict

**Risk level: HIGH. Do not run as written.** Expect rejection on both platforms, possible account restriction, and a likely breach of UAE health advertising rules.

## Verification note (read first)

Direct page fetches to transparency.meta.com and support.google.com were blocked by this session's network settings. The policy points below come from the official policy pages as returned by web search on 2026-11-29 (URLs listed under Sources). Certainty: **Highly supported**, not Confirmed. Before launch, someone with access must open each page and confirm the wording is current. To fix this for future checks, those two hosts need to be allowed in the environment's network settings.

## Issues

| # | Issue | Why it is a problem | Risk |
|---|---|---|---|
| 1 | "guaranteed!" | Healthcare outcome guarantee. Breaks company rule 5 (no guaranteed outcomes). Google: advertisers that guarantee results must offer a clear refund policy, and results-based claims need a "results not guaranteed / may vary" disclaimer. DHA social media standards bar wording such as "100%". | High |
| 2 | "10kg in 2 weeks" | Unrealistic, time-bound weight-loss claim. Google's Misrepresentation (Unreliable claims) policy prohibits unrealistic weight-loss claims within a set timeframe. Meta's Health and Wellness standards prohibit promising specific outcomes in a set time without qualifiers, and require dietary weight-loss ads to indicate realistic time to results. Medically, 10kg in 14 days is not a defensible typical outcome. | High |
| 3 | "fat-burn injection" | If this is a prescription medicine (for example a GLP-1 or another injectable drug), Google allows prescription drug terms in ads and landing pages only in the US, Canada and New Zealand, so not in the UAE. Meta also restricts prescription drug ads (I cannot confirm Meta's UAE-specific authorization rule from this check). If it is a lipolysis or fat-dissolving procedure, it is not a weight-loss treatment at all, so the claim is misleading. Either way "fat-burn" is an unsupported clinical claim. | High |
| 4 | Missing medical framing | No consultation prompt, no "results vary", no eligibility statement. Company rule 5 requires recommending professional consultation. | Medium |
| 5 | Targeting and creative (not in copy, but applies) | Meta requires weight-loss and cosmetic ads to target 18+, bans before/after images for cosmetic procedures, and bans content implying negative body self-perception. | Medium |

## UAE health advertising approval

**Highly supported: approval rules very likely apply.**

- **MOHAP** runs a "License for a Healthcare Advertisement on a Website or Digital Link" service: the facility uploads the ad and documents, MOHAP reviews and approves or asks for amendments. Fees listed on the service page (AED 100 application, AED 1,000 per month or AED 3,000 per year) are as shown on 2026-11-29; I cannot confirm they are still current.
- **Emirates Drug Establishment:** MOHAP has announced that approval of advertising for medical products has moved to this body. If the ad promotes a named drug, approval may be needed there too.
- **DHA (Dubai):** "Standards for Medical Advertisement Content on Social Media" (v1.1, 2022) require the facility's account to show its MOHAP medical advertisement licence number, the facility's Medical Director to approve content, and avoidance of terms like "miraculous" and "100%". DHA's circulars list a 2026 revision that I could not open. **I cannot confirm** the current version's exact text.
- **I cannot confirm** which authority has final say for this specific ad (procedure vs medicine). A UAE-licensed lawyer or the clinic's regulatory officer should confirm before launch.

## Fix: compliant rewrite (draft, English)

**Meta primary text:**
> Thinking about medical weight management? Our licensed doctors in Dubai will assess your health and goals, then talk you through options that may suit you. Results vary from person to person. Treatment only after a medical consultation. Book your consultation today.

**Google RSA headlines (30 chars max):**
- Medical Weight Management (25)
- Doctor-Led Consultation (23)
- Licensed Clinic in Dubai (24)
- Book Your Assessment (20)

**Google description:**
> Personalised plans after a full medical assessment by licensed doctors. Results vary. Book a consultation.

**Required alongside the copy:**
1. Remove all drug names, "injection" and prescription terms from ads, keywords and landing page for Google UAE.
2. Meta: age 18+, no before/after imagery, no body-shaming visuals.
3. Add the clinic's MOHAP ad licence number (placeholder: [MOHAP ad licence no.]) where DHA standards require it; get Medical Director sign-off.
4. Landing page: realistic expectations, risks and eligibility, doctor credentials, no guarantees.
5. Arabic version to go to copywriter-localization (Gulf Arabic), then back to legal for review.

Ad creative production still needs a brief from Ibrahim (CLAUDE.md section 3). This is a policy draft only.

## Residual risk

**Medium**, even after the rewrite. Reasons: weight management is a restricted health category on both platforms and may still trigger manual review; the UAE approval route for this exact treatment is unconfirmed; policy text was verified via search, not a direct page read. Recommend a UAE-licensed healthcare advertising lawyer review before the first launch.

## Sources (all checked 2026-11-29, via web search index of official pages)

- Meta, Advertising Standards, Health and Wellness: https://transparency.meta.com/policies/ad-standards/restricted-goods-services/health-wellness/
- Meta, Personal Health ad policy: https://www.facebook.com/business/help/2489235377779939
- Meta, Suicide, Self-Injury and Eating Disorders (ad standards): https://transparency.meta.com/policies/ad-standards/objectionable-content/suicide-selfinjury-eating-disorders/
- Google Ads, Healthcare and medicines: https://support.google.com/adspolicy/answer/176031?hl=en
- Google Ads, Misrepresentation: Unreliable claims: https://support.google.com/adspolicy/answer/15936857?hl=en
- Google Ads, Unapproved substances: https://support.google.com/adspolicy/answer/15595718?hl=en
- MOHAP, License for a Healthcare Advertisement on a Website or Digital Link: https://mohap.gov.ae/en/w/license-for-a-healthcare-advertisement-on-a-website-or-digital-link
- MOHAP, transfer of services to Emirates Drug Establishment: https://mohap.gov.ae/en/mte
- DHA, Standards for Medical Advertisement Content on Social Media v1.1: https://www.dha.gov.ae/uploads/042022/Standards%20for%20Medical%20Advertisement%20Content%20in%20Social%20Media2022433965.pdf
- DHA, Circulars: https://services.dha.gov.ae/sheryan/wps/portal/home/circulars

## Skills used

- `legal:compliance-check` (structure: applicable policies, issues, risk, actions, approvals, further review)
- Not used: other assigned legal skills (no contract, NDA or vendor in scope); privacy skills (no personal data in scope).
