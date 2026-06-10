# Data Quality Report — D2C Customer Churn Capstone

**Prepared by:** [Anmoldeep Singh]  
**Date:** [25th May 2026]  
**Snapshot Date:** `2025-09-30`  
**Dataset Package Version:** v1.0

---

## 1. Dataset Overview

| File | Expected Rows | Actual Rows | Status |
|---|---|---|---|
| `customers.csv` | 2,400 | [2,400] |  ✅ |
| `orders.csv` | ~10,009 | [10,009] |  ✅ |
| `support_tickets.csv` | ~1,921 | [1,921] | ⚠️ |
| `web_events_snapshot.csv` | 2,400 | [2,400] | ⚠️ |
| `churn_labels.csv` | 2,400 | [2,400] | ⚠️ |
| `rfm_modeling_snapshot.csv` | 2,400 | [2,400] | ⚠️ |
| `intervention_history.csv` | 2,400 | [2,400] ⚠️ |

---

## 2. Missing Values

### 2.1 `customers.csv`

| Column | Missing Count | Missing % | Recommended Treatment |
|---|---|---|---|
| `loyalty_tier` | ~1,386 | ~57.8% | Encode as a separate category `"Not Enrolled"` — missingness is meaningful |
| `skin_type` | ~401 | ~16.7% | Impute with mode or encode as `"Not Provided"` category |

**Finding:** Missing `loyalty_tier` is not random — it indicates the customer is not enrolled in the programme. This should be treated as an informative category rather than imputed.

### 2.2 `orders.csv`

| Column | Missing Count | Missing % | Recommended Treatment |
|---|---|---|---|
| `rating` | ~80 | ~0.8% | Exclude from order-level rating averages; do not impute with global mean |

### 2.3 Other Files

| File | Missing Columns | Count | Recommended Treatment |
|---|---|---|---|
| `rfm_modeling_snapshot.csv` | `avg_rating_180d` | [fill after run] | Expected — customers with no ratings in window |
| All others | None | 0 | No action needed |

---

## 3. Duplicate Records

### 3.1 `orders.csv` — `_DUP` Suffix Records

| Metric | Value |
|---|---|
| Total `_DUP` records found | [12]
| Unique customer IDs affected | [12] |
| Date range of duplicates | [25-11-2025 09:30:16 to 25-11-2025 09:34:22] |

**Recommended Treatment:** Remove all records where `order_id` ends in `_DUP` before computing RFM features or any order-level aggregation. These simulate real-world deduplication scenarios.

### 3.2 Exact Duplicate Rows

| File | Exact Duplicates Found |
|---|---|
| `customers.csv` | [8] |
| `orders.csv` | [18] |
| All others | [0] |

**Recommended Treatment:** Drop exact duplicate rows if found.

---

## 4. Outliers

### 4.1 `orders.csv` — `gross_amount`

| Statistic | Value (INR) |
|---|---|
| Min | 149.00 |
| Median | [2,249.00] |
| 95th Percentile | [5,695.00] |
| 99th Percentile | [9,478.00] |
| Max | 24,789.38 |
| Records above 99th pct | [100] |

**Finding:** A small number of orders have values significantly above the typical range. These appear to be intentional outliers per the data dictionary.

**Recommended Treatment:**  
- For feature engineering: cap `gross_amount` at the 99th percentile (Winsorization) before computing `monetary_180d`-style aggregates  
- Flag and investigate whether these belong to a specific category or customer segment  
- Do **not** delete — verify first

### 4.2 `support_tickets.csv` — `resolution_hours`

| Statistic | Value |
|---|---|
| Max | 74.6 hours |
| Median | [0.7611] |
| Records > 48h | [40] |

**Recommended Treatment:** Investigate extremely long resolution times — they may be legitimate escalation cases rather than outliers.

---

## 5. Invalid Values

### 5.1 Post-Snapshot Orders (Data Leakage Risk)

| Metric | Value |
|---|---|
| Orders with `order_date > 2025-09-30` | [398] |
| % of total orders | [4%] |
| Customer IDs affected | [314] |

**⚠️ CRITICAL:** These rows exist **only** to explain how churn labels were constructed. They **must not** be used as model features. Filter with `order_date <= 2025-09-30` before any feature engineering.

### 5.2 `discount_pct` Range Check

| Issue | Count |
|---|---|
| `discount_pct` < 0 | [0] |
| `discount_pct` > 1 | [0] |

**Recommended Treatment:** Flag any values outside [0, 1]. If found, investigate source.

---

## 6. Join Integrity

| Join | Orphans (not in `customers.csv`) | Action |
|---|---|---|
| `orders` → `customers` | [0] | Investigate; exclude from analysis if not matching |
| `support_tickets` → `customers` | [0] | Investigate |
| `web_events` → `customers` | [0] | Should be 0 — 1-to-1 |
| `churn_labels` → `customers` | [0] | Should be 0 — 1-to-1 |
| `rfm_snapshot` → `customers` | [0] | Should be 0 — 1-to-1 |
| `interventions` → `customers` | [0] | Should be 0 — 1-to-1 |

**Customers with no orders (pre-snapshot):** [167]  
**Customers with no support tickets:** [843] ← Expected, not an error

---

## 7. Summary of Recommended Actions

| Priority | Issue | File | Action |
|---|---|---|---|
| 🔴 Critical | Post-snapshot orders in features | `orders.csv` | Filter `order_date <= 2025-09-30` strictly |
| 🔴 Critical | `_DUP` order records | `orders.csv` | Remove before aggregation |
| 🟡 Medium | Missing `loyalty_tier` | `customers.csv` | Encode as `"Not Enrolled"` |
| 🟡 Medium | Missing `skin_type` | `customers.csv` | Encode as `"Not Provided"` |
| 🟡 Medium | Outlier `gross_amount` | `orders.csv` | Winsorize at 99th percentile |
| 🟢 Low | Missing `rating` | `orders.csv` | Exclude from rating averages |
| 🟢 Low | Long `resolution_hours` | `support_tickets.csv` | Investigate; treat as valid unless confirmed error |

---

## 8. Exploratory Data Analysis Charts

Below are the visualizations supporting our findings:

![Customer Churn Distribution](charts/chart_03_churn_distribution.png)
![Churn Rate by City Tier](charts/chart_04_churn_by_customer_attrs.png)
![Order Count Distribution](charts/chart_05_order_behavior.png)
![Average Ticket Sentiment](charts/chart_06_support_analysis.png)
![Web Sessions by Churn Status](charts/chart_07_web_activity_by_churn.png)
![Recency vs Churn](charts/chart_08_hypotheses.png)
![Return Behavior](charts/chart_05b_return_behavior.png)
![Intervention Analysis](charts/chart_07b_intervention_analysis.png)

---


