# SEO Plan: TEST CLIENT B (Dubai aesthetic clinic, Arabic + English)

**Owner:** seo-web-specialist · **For:** head-of-growth · **Date:** 2026-11-29
**Data status:** No website, GSC or Ahrefs data exists for this client. Every volume and difficulty below is **to be pulled from Ahrefs** (location: UAE, languages EN + AR). Nothing here is a measured number.

## 1. Goal and KPIs
- Primary KPI: consultation bookings from organic (form + WhatsApp + calls), tracked as GA4 key events.
- Secondary: GBP calls and direction requests, top-10 visibility for the priority clusters below.
- Not a success metric: raw sessions or rankings on informational terms that never book.

## 2. Bilingual keyword clusters (one cluster = one page)
Arabic is written for Gulf searchers, not translated. Each language gets its own page with its own research; terms below are seed hypotheses to validate in Ahrefs.

| # | Cluster / intent | EN seed terms | AR seed terms (Gulf) | Target page |
|---|---|---|---|---|
| 1 | Hair transplant Dubai (transactional) | hair transplant dubai, hair transplant clinic dubai, hair transplant cost dubai | زراعة الشعر في دبي, افضل مركز زراعة شعر دبي, سعر زراعة الشعر في دبي | /en/hair-transplant-dubai/ + /ar/زراعة-الشعر-دبي/ |
| 2 | FUE (commercial) | fue hair transplant dubai, fue recovery, fue grafts | زراعة الشعر بتقنية FUE, اقتطاف البصيلات | /en/fue-hair-transplant/ |
| 3 | DHI (commercial) | dhi hair transplant dubai, dhi choi pen | زراعة الشعر بتقنية DHI, قلم تشوي | /en/dhi-hair-transplant/ |
| 4 | FUE vs DHI (comparison, own page) | fue vs dhi, which is better fue or dhi | الفرق بين FUE و DHI | /en/fue-vs-dhi/ |
| 5 | Fat-dissolving injections (transactional) | fat dissolving injections dubai, lipolysis injections, chin fat injection | ابر اذابة الدهون دبي, ابر تكسير الدهون, ابر الدهون تحت الذقن | /en/fat-dissolving-injections-dubai/ |
| 6 | Endolift (transactional) | endolift dubai, endolift jawline, endolift cost | اندوليفت دبي, شد الوجه بالليزر بدون جراحة, نحت الفك بالليزر | /en/endolift-dubai/ |
| 7 | Pre-booking questions (informational, feeds 1 to 6) | does fue hurt, how long fat injections last, endolift downtime | هل زراعة الشعر مؤلمة, متى تظهر نتائج ابر اذابة الدهون | FAQ blocks on service pages + 3 to 5 guides |
| 8 | Brand + local (navigational) | [clinic name], [clinic name] reviews, aesthetic clinic jumeirah | [اسم العيادة], عيادة تجميل في [المنطقة] | Home, contact, GBP |

Notes:
- "Fat-burn injections" is the client's wording. Searchers and regulators use "fat dissolving" or "lipolysis"; verify which term the clinic's licensed product supports before naming the page.
- Price terms ("cost", "سعر") are high intent. Publish price ranges only if the clinic approves them; do not invent prices.
- Orphans to research: "hair transplant for women", "beard transplant", "medical tourism UAE hair".

## 3. Site architecture and hreflang plan
- Subfolders on one domain: `/en/` and `/ar/`. Arabic pages fully RTL (`dir="rtl"`, Arabic URL slugs or transliterated slugs, consistent choice), localized meta titles, Arabic CTAs, WhatsApp-first.
- Tags (Confirmed per Google Search Central, "Tell Google about localized versions of your page", checked 2026-11-29 via search results; direct fetch was blocked by this session's network):
  - Every page lists itself and its alternate, and the alternate links back (identical set on both versions).
  - Use `hreflang="en"` and `hreflang="ar"` (language only). Reason (Inference): the same pages serve UAE residents and GCC visitors, so region codes add no value until there are country-specific pages.
  - `hreflang="x-default"` points to the English page (or a language selector), per Google's x-default guidance (Search Central blog, May 2023).
  - Self-referencing canonical on each language version. Never canonical Arabic to English.
  - Add hreflang via HTML `<head>` or XML sitemap, not both inconsistently.
- Schema: `MedicalClinic` (address, geo, hours, phone, `availableLanguage`), `Physician` per doctor with DHA licence reference, `MedicalProcedure` per service, `BreadcrumbList`. Markup must match visible content.

## 4. Health-content compliance note (read before any copy is written)
Source: DHA "Standards for Medical Advertisement Content in Social Media" (dha.gov.ae PDF, 2022) and 2026 press coverage of updated DHA rules (Gulf News, Khaleej Times, The National, 3 Sep 2026). Checked 2026-11-29. The standards are written for social media; applying them to the website is our conservative **Inference**. Scope for websites and any ad-permit need: **I cannot confirm this**, so route to legal-compliance-counsel before launch.
- No outcome guarantees: no "permanent", "100%", "best", "no side effects", "painless" (reported banned wording).
- Before/after images only with written patient consent stating purpose and period, same person and lens, unedited, plus a "results vary between individuals" disclaimer. (Highly supported, press summaries; confirm in the current DHA text.)
- Medical director approval for content naming the facility.
- Every service page: who it is not suitable for, risks and recovery, named reviewing doctor with credentials, "book a consultation with a licensed doctor" CTA.
- No patient data in external tools (UAE PDPL). Reviews and testimonials must be real and consented.
- E-E-A-T (Inference): this is YMYL content, so doctor bylines, last-reviewed dates and clear authorship are ranking and trust requirements, not extras.

## 5. Local SEO (Google Business Profile)
Per Google's "Guidelines for representing your business on Google" (seen via search results 2026-11-29; direct fetch blocked):
- Business name exactly as on signage. No keywords such as "Hair Transplant Dubai" in the name or address lines.
- Primary category fitting the clinic (for example a cosmetic or medical clinic category); secondary categories per service. Final choice from GBP's live list.
- Individual doctor profiles only if each doctor is public-facing; avoid them competing with the clinic profile.
- Services listed in EN and AR, booking link with UTM, WhatsApp, photos of the real clinic (no edited result photos).
- Review programme: ask every consenting patient, reply in their language, never incentivise or gate reviews.
- NAP consistency across website, Apple Maps, Bing Places and UAE directories.

## 6. AI search visibility (AEO/GEO)
- Answer-first FAQ sections in both languages, short factual answers reviewed by a doctor.
- Consistent clinic facts (name, licence, doctors, location) across site, GBP and directories so AI answers cite one version.
- Later: test prompts such as "best place for FUE in Dubai" in ChatGPT, Perplexity and AI Overviews and log citations (Ahrefs Brand Radar, if on plan).

## 7. Prioritized roadmap (impact on bookings x effort)
| Priority | Weeks | Action | Owner | KPI |
|---|---|---|---|---|
| P1 | 1 to 2 | Ahrefs pull for all clusters, confirm terms, GA4 + call/WhatsApp tracking | seo-web-specialist, analytics-tracking-specialist | Data baseline |
| P1 | 1 to 2 | Compliance sign-off on claim rules and before/after policy | legal-compliance-counsel | Approved checklist |
| P1 | 2 to 3 | GBP setup/cleanup, categories, services, review process | seo-web-specialist | GBP calls, directions |
| P1 | 3 to 6 | Build EN + AR hair transplant, FUE, DHI pages with hreflang + schema | copywriter-localization, martech-automation-engineer | Bookings from organic |
| P2 | 5 to 8 | Fat-dissolving and Endolift pages, FUE vs DHI comparison | copywriter-localization | Bookings, top-10 terms |
| P2 | 6 to 10 | FAQ and guide content, internal links to service pages | seo-web-specialist | Assisted conversions |
| P3 | 10+ | Local citations, PR/backlinks, AI visibility tracking, CRO tests on booking form | seo-web-specialist | Form completion rate |

Nothing is published without Ibrahim's approval.

## Sources (checked 2026-11-29)
- Google Search Central, localized versions: https://developers.google.com/search/docs/specialty/international/localized-versions
- Google Search Central blog, x-default (2023): https://developers.google.com/search/blog/2023/05/x-default
- Google Business Profile guidelines: https://support.google.com/business/answer/3038177
- DHA social media advertising standards (2022): https://www.dha.gov.ae/uploads/042022/Standards%20for%20Medical%20Advertisement%20Content%20in%20Social%20Media2022433965.pdf
- The National (3 Sep 2026): https://www.thenationalnews.com/news/uae/2026/09/03/dubai-aesthetic-clinics-to-face-disciplinary-action-over-edited-social-media-images/
- Khaleej Times on banned wording: https://www.khaleejtimes.com/uae/dubai-health-authority-claims-words-cannot-be-used-in-doctor-clinic-social-media-ads

## Skills used
`searchfit-seo:keyword-clustering` (cluster structure, one cluster per page). Not run, no site to audit: `seo-audit`, `schema`, `ai-seo`, Ahrefs tools.
