# Onboarding Test: Finance Manager

**Task:** Is TEST CLIENT A profitable?
**Prepared by:** finance-manager · **For:** Ibrahim Ghorab, HR / L&D reviewers
**Status:** Analysis only. No invoices, reminders, payments or client messages were sent.

---

## 1. Inputs (as given in the brief)

| Item | Value | Source | Certainty |
|---|---|---|---|
| Monthly fee | EGP 40,000 | Test brief | Confirmed (test data) |
| Hours per month | 30 | Test brief | Confirmed (test data) |
| Internal cost per hour | EGP 600 | Test brief | Confirmed (test data) |
| Tools per month | EGP 3,000 | Test brief | Confirmed (test data) |
| Target gross margin | 45% | HR / L&D brief | Confirmed (company target) |

All figures are in EGP, so no exchange rate is needed.

**Formula (SOP):** Margin = (Revenue − Direct costs) ÷ Revenue × 100

---

## 2. Base case: 30 hours

| Line | Calculation | EGP |
|---|---|---|
| Labor cost | 30 h × 600 | 18,000 |
| Tools | given | 3,000 |
| **Total direct cost** | 18,000 + 3,000 | **21,000** |
| Revenue | given | 40,000 |
| **Gross profit** | 40,000 − 21,000 | **19,000** |
| **Gross margin** | 19,000 ÷ 40,000 × 100 | **47.5%** |

**Against target:** 47.5% − 45% = **+2.5 percentage points above target.** The client is profitable and passes the margin check.

**Effective revenue per hour:** 40,000 ÷ 30 = EGP 1,333 per hour, against a cost of EGP 600 per hour.

### How thin is the buffer?

- Maximum direct cost that still hits 45%: 40,000 × (1 − 0.45) = 40,000 × 0.55 = **EGP 22,000**
- Headroom: 22,000 − 21,000 = **EGP 1,000**
- In hours: 1,000 ÷ 600 = **1.67 hours**
- Break-even hours at 45%: (22,000 − 3,000) ÷ 600 = 19,000 ÷ 600 = **31.67 hours**

Each extra hour costs EGP 600, which is 600 ÷ 40,000 = **1.5 margin points**. So the account falls below target at the 32nd hour of the month.

---

## 3. Scope creep case: 40 hours

| Line | Calculation | EGP |
|---|---|---|
| Labor cost | 40 h × 600 | 24,000 |
| Tools | given | 3,000 |
| **Total direct cost** | 24,000 + 3,000 | **27,000** |
| Revenue | unchanged | 40,000 |
| **Gross profit** | 40,000 − 27,000 | **13,000** |
| **Gross margin** | 13,000 ÷ 40,000 × 100 | **32.5%** |

**Against target:** 32.5% − 45% = **12.5 percentage points below target.**

**What changed:** 10 extra hours × EGP 600 = EGP 6,000 extra cost. Gross profit drops from 19,000 to 13,000 (down 31.6%: 6,000 ÷ 19,000). Effective revenue per hour drops from EGP 1,333 to EGP 1,000 (40,000 ÷ 40).

The client is still profitable in absolute terms (EGP 13,000 gross profit), but it would be **flagged as below target margin**.

### What fee would restore 45% at 40 hours?

- Required fee = Direct cost ÷ (1 − 0.45) = 27,000 ÷ 0.55 = **EGP 49,091** (49,090.91 rounded)
- Increase needed: 49,091 − 40,000 = **EGP 9,091 per month (+22.7%)**

---

## 4. Side by side

| | 30 hours | 40 hours | Change |
|---|---|---|---|
| Direct cost | EGP 21,000 | EGP 27,000 | +6,000 |
| Gross profit | EGP 19,000 | EGP 13,000 | −6,000 |
| Gross margin | 47.5% | 32.5% | −15.0 pts |
| vs 45% target | +2.5 pts | −12.5 pts | |
| Revenue per hour | EGP 1,333 | EGP 1,000 | −333 |
| Status | Pass | Flag | |

---

## 5. Recommendation

**Verdict (fact):** TEST CLIENT A is profitable at 47.5% gross margin and meets the 45% target at the contracted 30 hours.

**Interpretation:** The buffer is small. Fewer than 2 extra hours a month push the account below target, and 10 extra hours cut margin to 32.5%. On a retainer, hours are the main risk to this account, not the fee.

**Recommendations (each tied to gross margin):**

1. **Cap hours in the scope of work.** State 30 hours per month as included. Track hours weekly so creep shows up before month end, not after.
2. **Set an overage rate that protects margin.** To earn 45% on each extra hour: 600 ÷ 0.55 = EGP 1,091, so roughly **EGP 1,100 per hour** as a floor for out-of-scope work. Ibrahim must approve any rate before it goes to the client.
3. **If 40 hours becomes the normal level,** reprice to at least **EGP 49,091 per month** at renewal, or cut scope back to 30 hours. Draft only; any price change or quote needs Ibrahim's approval.
4. **Monthly margin review.** Add this client to the per-client profitability tracker and flag automatically when margin is under 45%.

---

## 6. Assumptions and limits

- **Gross margin only.** Overheads (rent, management time, sales cost) are not included, so net margin will be lower. Inference: a 47.5% gross margin may not cover overheads with much room to spare; this needs the agency P&L to confirm.
- **EGP 600 per hour** is taken as given. I cannot confirm whether it is fully loaded (salary, benefits, idle time). If it excludes those, real margin is lower.
- **Tools at EGP 3,000** are assumed to be costs dedicated to this client. If they are shared licenses, allocation should be checked with it-manager.
- **VAT and taxes** are assumed to be excluded from the fee. Egyptian VAT treatment and any withholding tax must be confirmed by a licensed accountant in Egypt.
- **Payment timing** is not given, so DSO and cash impact are not assessed. A late-paying profitable client can still hurt cash flow.

---

## 7. Skills used

- No connected skill was invoked. This is a single-client margin calculation with given inputs, which the SOP formula covers directly. Calculations were checked with a short Python arithmetic run.
- With real data, I would use `finance:variance-analysis` (planned vs actual hours each month), `small-business:business-pulse` (per-client profitability view) and `anthropic-skills:xlsx` (a reusable client margin calculator).
