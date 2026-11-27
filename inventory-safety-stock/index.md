---
layout: default
title: OM 620 Project — Inventory Exploration & Safety Stock Analysis
---

# OM 620 Project: Inventory Exploration & Safety Stock Analysis

## Project Overview

In **OM 620**, we brought together our work from **Assignment 1** and **Assignment 2** into one combined notebook (`Inventory_Management_and_Safety_Stock...ipynb`). Starting with `799,037` rows of transaction data (`2023`–`2025`) and `9` metadata descriptions, we cleaned and explored the dataset, checked key inventory metrics, and calculated SKU-level safety stock using both normal-distribution z-scores and a non-parametric quantile method.

- **GitHub Repository:** [OM620_Projects](https://github.com/farhaanpathan/OM620_Projects)

## What We Did & Key Takeaways

* **Cleaning & Exploring the Transaction Data (Assignment 1):**
  * Matched the transaction column names (`sku_number`, `inventory_type`, `stocking_type`, `lead_time`, `unit_price`, `manufacturing_site`, `division_code`, `transaction_date`, and `order_quantity`) to `meta_data.csv`.
  * Flagged and dropped `10` extreme `lead_time` rows (`2100` and `2800` days vs. the standard `14`–`28` day range) and dropped rows with missing values to get `572,753` rows across `599` unique SKUs, `18` manufacturing sites, `54` divisions, and `4` countries (`PL`, `JP`, `US`, and `CA`).
  * Extracted country prefixes from `manufacturing_site`, calculated `total_sales_value` (`unit_price * order_quantity`), and pulled the top and bottom 10 transactions for both `order_quantity` and `total_sales_value`.
* **SKU Demand & Parametric Safety Stock (Assignment 2):**
  * For the safety stock side, we divided `lead_time` values over `28` by `100`, took `.abs()` on negative `order_quantity` and `unit_price` entries, filled missing categorical values with `'unknown'`, mapped full country names (`Poland`, `Japan`, `United States`, and `Canada`), and filtered to known SKUs with `stocking_type == 'MTS'` (`486` SKUs).
  * Calculated safety stock at **75%**, **90%**, and **95%** service levels using z-scores (`0.6745`, `1.2816`, and `1.6449`) and `std_quantity * np.sqrt(avg_lead_time)`.
  * At the **95%** service level (`ss_95`), SKU **`E46FB532`** came out largest (`365.25` units), SKU **`5971C01E`** came out smallest (`32.10` units), and the average across all `486` SKUs was **`119.85` units**.
* **Non-Parametric Safety Stock Check (Side Quest):**
  * Because normal-distribution safety stock doesn't fit every SKU's demand shape, we also calculated 95th-percentile safety stock (`np_ss_95`) using `mquantiles` from `scipy.stats.mstats` and `(q_95 - avg_quantity) * np.sqrt(avg_lead_time)`.
  * That gave a slightly lower average (`112.02` units) and a different lowest SKU (`4A6D52B8` at `30.27` units), while keeping **`E46FB532`** at the top (`301.54` units).

## Repository Contents

* `Data/` — `transaction_data.csv` and `meta_data.csv`
* `Notebooks/` — Combined Jupyter notebook (`Inventory_Management_and_Safety_Stock...ipynb`) covering Assignments 1 and 2
* `README.md` — Project summary, folder layout, key findings, and references

## References
1. Databricks. (2020, April 22). "How a Fresh Approach to Safety Stock Analysis Can Optimize Inventory." Retrieved November 20, 2026, from (https://www.databricks.com/blog/2020/04/22/how-a-fresh-approach-to-safety-stock-analysis-can-optimize-inventory.html)
2. SciPy. (n.d.). "scipy.stats.mstats.mquantiles." Retrieved November 20, 2026, from (https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mstats.mquantiles.html)
3. pandas development team. (n.d.). *pandas.Series.str.startswith* [Documentation]. Retrieved from (https://pandas.pydata.org/docs/reference/api/pandas.Series.str.startswith.html)
4. pandas development team. (n.d.). *pandas.DataFrame.sort_values* [Documentation]. Retrieved from (https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html)