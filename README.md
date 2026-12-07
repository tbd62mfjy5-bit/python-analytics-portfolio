# Python Analytics Portfolio

A collection of end-to-end data analytics notebooks built with **Python**, **SQL (Google BigQuery)**, and **Tableau Public**, covering A/B experiment evaluation, e-commerce performance & user behavior analysis, and online store exploratory data analysis.

## Projects

| Project | Description | Key Python & Analytical Techniques |
| :--- | :--- | :--- |
| **[A/B Test Analysis](./AB_test_analysis)** | Evaluates A/B experiment conversion funnel performance across session-level events (`account_created`, `add_payment_info`, `add_shipping_info`, `begin_checkout`, `new_account`), calculates relative lift and statistical significance, exports results to CSV, and links to an interactive Tableau Public dashboard. | BigQuery SQL (`CTEs`, `JOIN`s, `UNION ALL`), `pandas`, `numpy`, `statsmodels` (`proportions_ztest` two-proportion Z-tests), `scipy.stats` |
| **[E-Commerce Analysis](./E_Commerce_analysis)** | Analyzes e-commerce sales, traffic channels, device/geographic segments, and user behavior across BigQuery session, account, and order tables using hypothesis testing and correlation analysis. | BigQuery SQL, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy.stats` (Pearson correlation, Kruskal-Wallis, ANOVA, Wilcoxon signed-rank, paired t-tests) |
| **[Exploratory Data Analysis for Online Store](./Exploratory_data_analysis)** | Audits, cleans, and merges `events`, `products`, and `countries` CSV datasets (`1,246` cleaned records across `45` countries), computes order profitability (`473.7M`), and compares product categories, channels (`ONLINE` vs. `OFFLINE`), and country-level metrics. | `pandas` (null handling, datetime parsing, string normalization, deduplication, left merges), `numpy`, `matplotlib` (2x2 bar & pie grids), `Plotly` (choropleth maps) |

## Repository Structure

Each project has its own folder containing a Jupyter/Colab notebook (`.ipynb`) and a `README.md` with project overview, datasets/tables used, analytical workflow, key findings, and instructions to run:

- `AB_test_analysis/` — `AB_test_analysis.ipynb` and `README.md`
- `E_Commerce_analysis/` — `E_Commerce_analysis.ipynb` and `README.md`
- `Exploratory_data_analysis/` — `Exploratory_data_analysis_for_online_store.ipynb` and `README.md`
