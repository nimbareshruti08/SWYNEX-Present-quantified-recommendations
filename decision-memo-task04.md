# DECISION MEMO — Task 04: Quantified Margin Improvement Recommendations

**To:** Retail Leadership (Simulated Practice Case)  
**From:** Shruti Nimbare, Data Analyst Intern — SWYNEX Technologies  
**Date:** December 28, 2026  
**Subject:** Three Ranked Margin-Improvement Proposals (Jan–May 2026 Retail Dataset)

---

## 1. Decision Requested
Approve a pilot test of **three ranked profitability initiatives** targeting the **Office** category, the **South** region, and **Electronics** returns. These illustrative scenarios are based on **483 validated transactions** (USD) from January–May 2026 and are estimates under stated assumptions, not guaranteed outcomes.

## 2. Key Observed Findings (Validated Baseline)
From `retail-sales-raw.csv` (525 raw rows − 25 exact duplicates − 17 quarantined records = **483 clean valid transactions**, 444 non-returned and 39 returned):
* **Overall baseline:** **$699,180.00** Net Sales | **$244,662.88** Gross Profit | **34.99%** Gross Margin | **8.07%** Return Rate.
* **Finding 1 — Office margin lag:** `Office` generated **$172,420.00** in Net Sales (24.7% of total) but posted the lowest category margin at **33.91%** (`$58,465.05` GP), trailing `Home` (**36.02%**) by 2.11 percentage points.
* **Finding 2 — South region underperformance:** `South` recorded the lowest Net Sales (**$142,400.00**), lowest Gross Margin (**33.57%**, `$47,809.49` GP), and highest regional return rate (**9.73%**), trailing `North`'s **36.17%** margin by 2.60 percentage points.
* **Finding 3 — Electronics return volume:** `Electronics` had the highest return rate among categories at **10.08%** (13 of 129 valid transactions), with an average non-returned order generating **$1,556.72** Net Sales and **$552.93** Gross Profit.

## 3. Ranked Proposals & Illustrative Scenario Estimates
| Rank | Proposal & Business Decision | Observed Baseline | Explicit Assumption (Illustrative) | Estimated 5-Month GP Impact |
| :---: | :--- | :--- | :--- | ---: |
| **1** | **Office Pricing & Cost Audit:** Review supplier costs, discounting, and SKU mix in `Office`. | `$172,420.00` NS, `33.91%` margin | Lift `Office` margin by **+2.0 pp** (to `35.91%`) with constant volume. | **+$3,448.40** (Overall margin → `35.49%`) |
| **2** | **South Region Margin Recovery:** Audit shipping/discounting policies and replicate `North` sales practices. | `$142,400.00` NS, `33.57%` margin | Lift `South` margin by **+2.0 pp** (to `35.57%`) with constant volume. | **+$2,848.00** (Overall margin → `35.40%`) |
| **3** | **Electronics Return Reduction:** Improve product specs, QA checks, and pre-purchase guidance. | `13 / 129` returns (`10.08%`), avg GP `$552.93` | Reduce returns from `10.08%` to **~7.0%** (recover **4** orders at avg GP). | **+$2,211.72** (New NS ≈ `$705,406.90`) |

*Note: Simple additive sum across the three illustrative scenarios is **+$8,508.12** over 5 months. Actual combined impact would likely be smaller because `Office` and `South` overlap (discounting/cost effects cannot be double-counted).*

## 4. Risks, Limitations & Next Steps
* **Synthetic data limitation:** Values represent a fictional 5-month practice dataset (`USD`), so real-world elasticity, seasonality, and customer behavior may differ.
* **Volume sensitivity risk:** Raising prices to lift `Office` or `South` margins could reduce order volume if demand is price-elastic.
* **Next steps:**
  1. Run a 30-day pilot for Rank 1 (`Office` SKU/cost audit) and track realized gross margin weekly.
  2. Inspect the 13 returned `Electronics` orders for root causes (defects, sizing, expectation mismatch).
  3. Re-evaluate the `South` region margin gap after controlling for product mix and return rates.
