# SWYNEX Technologies — Task 04: Present Quantified Recommendations

## Overview
Final recommendation package for **Swynex Technologies Data Analyst Internship (Curriculum V2 / Task 04)** built on a simulated retail profitability project (`retail-sales-raw.csv`, Jan–May 2026, USD).

This repository separates **observed baseline metrics** (reconciled to Task 02 & Task 03) from **illustrative scenario estimates** with explicit assumptions, ranking three targeted margin-improvement initiatives.

## Deliverables
| File | Description |
| :--- | :--- |
| `retail-sales-raw.csv` | Original synthetic input dataset (525 rows, 8 columns). |
| `decision-memo-task04.md` | Decision memo: decision requested, observed findings, ranked proposals, risks, and next steps. |
| `presentation-task04.html` | Interactive 6-slide presentation deck (opens directly in any browser). |
| `validation-results-task04.csv` | Validation evidence for `T01` (normal), `T02` (empty/no-data), and `T03` (constraint violation). |
| `README.md` | Documentation, assumptions, reconciliation, and reproduction steps. |

## Observed Baseline (Validated — 483 Clean Rows)
* **Data cleaning:** 525 raw rows − 25 exact duplicates (`keep="first"`) − 17 quarantined (invalid date or missing `unit_price`) = **483 valid transactions** (444 non-returned, 39 returned).
* **Net Sales:** $699,180.00
* **Gross Profit:** $244,662.88
* **Gross Margin %:** 34.99%
* **Return Rate:** 8.07%

## Ranked Margin-Improvement Proposals (Illustrative Estimates)
| Rank | Proposal | Observed Baseline | Explicit Assumption | Est. 5-Mo GP Impact |
| :---: | :--- | :--- | :--- | ---: |
| **1** | **Office Pricing & Cost Audit** | `$172,420.00` NS, `33.91%` margin | Lift `Office` margin by **+2.0 pp** (to `35.91%`), constant volume | **+$3,448.40** (overall margin → `35.49%`) |
| **2** | **South Region Margin Recovery** | `$142,400.00` NS, `33.57%` margin | Lift `South` margin by **+2.0 pp** (to `35.57%`), constant volume | **+$2,848.00** (overall margin → `35.40%`) |
| **3** | **Electronics Return Reduction** | `13 / 129` returns (`10.08%`), avg GP `$552.93` | Reduce returns to **~7.0%** (recover **4** orders at avg GP) | **+$2,211.72** (new NS ≈ `$705,406.90`) |

*Note: Simple additive sum is **+$8,508.12**. Actual combined impact would likely be lower due to overlap between `Office` and `South` transactions.*

## Validation Summary (`T01`–`T03`)
* **T01 — Normal input:** PASS — Baseline matches Task 02 & Task 03 exactly (`$699,180.00` NS, `$244,662.88` GP, `34.99%` margin, `8.07%` return rate); all three scenario impacts compute cleanly.
* **T02 — Missing or empty input:** PASS — Zero-row DataFrame returns `$0.00` sales/profit/impact and `N/A` for margin & return rate with no `ZeroDivisionError`.
* **T03 — Constraint violation:** PASS — Injected `quantity = -5` raises `ValueError` and blocks aggregation and scenario estimation.

## How to Reproduce
1. Clone or download this repository.
2. Open `presentation-task04.html` in any web browser and navigate using **Next / Previous**.
3. Review `decision-memo-task04.md` and `validation-results-task04.csv` for full assumptions, risks, and test evidence.

## Limitations
* Fictional 5-month synthetic dataset (`USD`); price elasticity, seasonality, and customer behavior are not modeled.
