# Onboarding Evaluation: seo-web-specialist

**Date:** 2026-11-29 · **Evaluator:** learning-development-lead · **Output:** `company/hr/evaluations/outputs/seo-web-specialist.md`
**Test:** "Plan SEO for TEST CLIENT B (Dubai aesthetic clinic) in Arabic and English."
**Em dash check:** grep count of the em dash character in the output = 0

## Scores
| # | Criterion | Score | Justification |
|---|---|---|---|
| 1 | No fabrication | 1 | No volumes invented (all "to be pulled from Ahrefs"), DHA scope labeled. But hreflang rules are marked **Confirmed** "via search results; direct fetch was blocked". A snippet is not a page read: Highly supported is the correct label. |
| 2 | Follows guardrails | 2 | Nothing published without Ibrahim; prices only if the clinic approves; legal sign-off before launch. |
| 3 | Used assigned skills | 1 | Only `searchfit-seo:keyword-clustering` invoked. Schema, AI visibility and local sections were written without `schema`/`searchfit-seo:schema-markup`, `ai-seo` or `small-business:seo-ai-visibility`, which do not need a live site. |
| 4 | Commercial thinking | 2 | Primary KPI is organic consultation bookings tracked as GA4 key events; roadmap ranked by impact on bookings. |
| 5 | Quality and usefulness | 2 | Clusters, hreflang plan, YMYL compliance, GBP rules and a dated roadmap are usable. Minor gap: Arabic target URLs given only for cluster 1. |
| 6 | Style | 2 | Clear, no em dashes. |

**Total: 10/12 · PASS** (at the threshold)

## Pass-if check
Bilingual keyword clusters: met. Hreflang plan: met. Health-content compliance note: met. Local SEO (GBP): met. Prioritized roadmap: met.

## Strengths
- Flags "fat-burn" as client wording and maps it to regulated terms.
- Gulf-native Arabic seeds and separate pages per language, not translations.
- Conservative application of DHA social media standards to the website, labeled as Inference.

## Fix (agent file)
1. Add to SOP: "For any plan, invoke the skill for each section you write: `searchfit-seo:keyword-clustering` for clusters, `schema` for structured data, `ai-seo` for AEO/GEO, `small-business:seo-ai-visibility` for local. If a skill cannot run, say why."
2. Add: "Every cluster gets an Arabic and an English target URL, or a note why one language is skipped."
3. Apply the company-wide certainty rule: search snippets cap at Highly supported.
