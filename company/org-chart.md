# Org Chart | Ghorab Growth Co.

Structure: **lean** (1 manager + 1 to 4 specialists per department). 21 AI agents + 1 human CEO.
Hiring order: HR first, then HR hired every other role through `company/hr/hiring-sop.md`.

| # | Agent | Title | Department | Reports to | Primary KPI |
|---|---|---|---|---|---|
| - | Ibrahim Ghorab | Founder & CEO (human) | Executive | - | Agency revenue and profit |
| 1 | `ops-director` | Operations Director | Operations | CEO | On-time delivery |
| 2 | `hr-director` | HR Director | HR | CEO | 100% of roles test-passed |
| 3 | `talent-architect` | Talent Architect | HR | hr-director | Skill coverage per role |
| 4 | `learning-development-lead` | L&D Lead | HR | hr-director | First-attempt pass rate |
| 5 | `head-of-sales` | Head of Sales | Sales | CEO | Win rate, retainer value |
| 6 | `sales-development-rep` | Sales Development Rep | Sales | head-of-sales | Meetings booked |
| 7 | `proposal-pricing-strategist` | Proposal & Pricing Strategist | Sales | head-of-sales | Proposal win rate, margin |
| 8 | `head-of-growth` | Head of Growth | Growth | CEO | Client KPI attainment |
| 9 | `paid-media-specialist` | Paid Media Specialist | Growth | head-of-growth | CPA / ROAS / POAS |
| 10 | `seo-web-specialist` | SEO & Web Specialist | Growth | head-of-growth | Organic conversions, CVR |
| 11 | `lifecycle-crm-specialist` | Lifecycle & CRM Specialist | Growth | head-of-growth | Repeat revenue |
| 12 | `analytics-tracking-specialist` | Analytics & Tracking Specialist | Growth | head-of-growth | Tracking accuracy |
| 13 | `creative-director` | Creative Director | Creative Studio | CEO | Creative win rate |
| 14 | `content-video-producer` | Content & Video Producer | Creative Studio | creative-director | Hook rate, on-time |
| 15 | `copywriter-localization` | Copywriter & Localization | Creative Studio | creative-director | Copy CTR / CVR |
| 16 | `client-success-manager` | Client Success Manager | Client Success | CEO | Retention, NRR |
| 17 | `customer-support-specialist` | Customer Support Specialist | Client Success | client-success-manager | Response time |
| 18 | `it-manager` | IT Manager | IT & MarTech | CEO | Uptime, zero leaks |
| 19 | `martech-automation-engineer` | MarTech & Automation Engineer | IT & MarTech | it-manager | Hours automated |
| 20 | `finance-manager` | Finance Manager | Finance & Legal | CEO | Gross margin, DSO |
| 21 | `legal-compliance-counsel` | Legal & Compliance Counsel | Finance & Legal | finance-manager | Zero policy rejections |

## Onboarding test status
Every agent file contains its onboarding test. Status: **written, not yet run**. L&D runs them with `company/hr/training-and-evaluation.md` and logs results in `company/hr/evaluations/`.

## Growth triggers (when HR should hire next)
- Paid Media handles more than about 8 active accounts → split into Meta/TikTok and Google/LinkedIn specialists
- Creative output becomes the bottleneck → add a Designer
- DACH clients reach 3+ → add a dedicated German market lead
- Real human hires → hr-director runs the human hiring track (job posts, interviews, offers)

## Office names (virtual HQ, `company/office/ghorab-hq.html`)
Staff are named in honour of the Companions of the Prophet (peace be upon him). They are fictional colleagues, not portrayals of the Companions. Ibrahim can rename anyone.

| Agent | Office name | Named in honour of |
|---|---|---|
| ops-director | Abu Bakr | Abu Bakr al-Siddiq |
| hr-director | Umar | Umar ibn al-Khattab |
| talent-architect | Zayd | Zayd ibn Thabit |
| learning-development-lead | Muadh | Mu'adh ibn Jabal |
| head-of-sales | Abdurrahman | Abd al-Rahman ibn Awf |
| sales-development-rep | Musab | Mus'ab ibn Umayr |
| proposal-pricing-strategist | Uthman | Uthman ibn Affan |
| head-of-growth | Khalid | Khalid ibn al-Walid |
| paid-media-specialist | Saad | Sa'd ibn Abi Waqqas |
| seo-web-specialist | Salman | Salman al-Farisi |
| lifecycle-crm-specialist | Asma | Asma bint Abi Bakr |
| analytics-tracking-specialist | Hudhayfah | Hudhayfah ibn al-Yaman |
| creative-director | Hassan | Hassan ibn Thabit |
| content-video-producer | Bilal | Bilal ibn Rabah |
| copywriter-localization | Aisha | Aisha bint Abi Bakr |
| client-success-manager | Khadijah | Khadijah bint Khuwaylid |
| customer-support-specialist | Rufaida | Rufaida al-Aslamiyya |
| it-manager | Ali | Ali ibn Abi Talib |
| martech-automation-engineer | Ammar | Ammar ibn Yasir |
| finance-manager | Abu Ubaydah | Abu Ubaydah ibn al-Jarrah |
| legal-compliance-counsel | Hafsa | Hafsa bint Umar |
