---
layout: default
title: OM 620 Project - Inventory Exploration & Safety Stock Analysis
---

# OM 620 Project: Inventory Exploration & Safety Stock Analysis

## Project Overview
In OM 620, we combined **Assignment 1** and **Assignment 2** into one notebook (`Inventory_Management_and_Safety_Stock.ipynb`) focused on Safety Stock Calculation across 486 Make-to-Stock (MTS) SKUs. Starting from 799,857 transaction rows (2023–2025) and 9 metadata descriptions, we organized the assignment questions into clear steps to clean the data, explore inventory metrics, and calculate safety stock using both normal-distribution z-scores and a non-parametric quantile approach.

* **GitHub Repository:** [OM620_Projects](https://github.com/farhaanpathan/OM620_Projects)

## Safety Stock Steps (Turning Assignment Questions into Tasks)

* **Step 1 — Aligning Columns and Cleaning Transaction Data (Assignment 1):**
  * Matched the transaction columns (`sku_number`, `inventory_type`, `stocking_type`, `lead_time`, `unit_price`, `manufacturing_site`, `division_code`, `transaction_date`, and `order_quantity`) to `meta_data.csv`.
  * Flagged and removed 10 extreme `lead_time` rows (2100 and 2800 days compared to the standard 14–20 day range) and dropped missing-value rows to arrive at 572,753 rows across 599 unique SKUs, 18 manufacturing sites, 54 divisions, and 4 countries (PL, JP, US, and CA).
  * Extracted country prefixes from `manufacturing_site`, calculated `total_sales_value` (`unit_price * order_quantity`), and pulled the top and bottom 10 transactions for both `order_quantity` and `total_sales_value`.

* **Step 2 — Preparing MTS SKUs and Calculating Parametric Safety Stock (Assignment 2):**
  * Divided `lead_time` values over 28 by 100, took `.abs()` on negative `order_quantity` and `unit_price` entries, filled missing categorical entries with "unknown", mapped full country codes (Poland, Japan, United States, and Canada), and filtered to known SKUs with `stocking_type == 'MTS'` (486 SKUs).
  * Computed safety stock at 75%, 90%, and 95% service levels using z-scores (0.6745, 1.2816, and 1.6449) and `std_quantity * np.sqrt(avg_lead_time)`.
  * At the 95% service level (`ss_95`), SKU `E46FE532` had the highest safety stock (361.25 units), SKU `5971081E` had the lowest (32.10 units), and the average across all 486 SKUs was 119.85 units.

* **Step 3 — Running a Non-Parametric Safety Stock Check:**
  * Because normal-distribution safety stock does not fit every SKU's demand shape, we also computed 95th-percentile safety stock (`np_ss_95`) using mquantiles from scipy.stats.mstats and `(q_95 - avg_quantity) * np.sqrt(avg_lead_time)`.
  * That produced a slightly lower average (112.82 units) and a different lowest SKU (444D5288 at 30.27 units), while keeping `E46FE532` at the top (391.34 units).

## Repository Contents
* `Data/` — `transaction_data.csv` and `meta_data.csv`
* `Notebooks/` — Combined Jupyter notebook (`Inventory_Management_and_Safety_Stock.ipynb`) covering Assignments 1 and 2
* `README.md` — Project summary, folder layout, key findings, and references

## References
1. Databricks. (2020, April 22). *"How a Fresh Approach to Safety Stock Analysis Can Optimize Inventory."* Retrieved November 20, 2026, from [https://www.databricks.com/blog/2020/04/22/how-a-fresh-approach-to-safety-stock-analysis-can-optimize-inventory.html](https://www.databricks.com/blog/2020/04/22/how-a-fresh-approach-to-safety-stock-analysis-can-optimize-inventory.html)
2. SciPy. (n.d.). *"scipy.stats.mquantiles."* Retrieved November 20, 2026, from [https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mstats.mquantiles.html](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mstats.mquantiles.html)
3. pandas development team. (n.d.). *"pandas.Series.str.startswith"* [Documentation]. Retrieved from [https://pandas.pydata.org/docs/reference/api/pandas.Series.str.startswith.html](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.startswith.html)
4. pandas development team. (n.d.). *"pandas.DataFrame.sort_values"* [Documentation]. Retrieved from [https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html)