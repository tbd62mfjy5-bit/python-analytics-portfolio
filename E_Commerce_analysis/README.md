# E-Commerce Sales, Geography & Traffic Analysis

A SQL and Python portfolio analysis project that extracts session, account, and product/order data from **Google BigQuery**, audits dataset quality, and explores revenue and session distributions across geography, product categories, devices, and traffic sources.

## Interactive Dashboard

An interactive Tableau Public dashboard has been built to visualize sales, geography, and overview metrics:
👉 [View E-Commerce Analysis Dashboard on Tableau Public](https://public.tableau.com/app/profile/yehor.kahadii/viz/E-CommerceAnalysis_17960297222890/Salesandgeographyoverview?publish=yes)

## What it does

The notebook (`E_Commerce_Analysis.ipynb`) queries BigQuery, performs exploratory data quality checks, and calculates revenue and session breakdowns across key dimensions:

- **BigQuery Extraction**: Combines session attributes, account links/statuses, and ordered product details via CTEs and `LEFT JOIN`s on session ID, exporting `session_product_dataset.csv` (`index=False`, `encoding='utf-8'`).
- **Data Audit**: Reports column and type counts, unique session volume (`349,545` sessions from `2020-11-01` to `2021-01-31`), duplicate row count, and missing-value counts per column.
- **Geographic & Category Breakdown**: Ranks top continents and countries by total `price` and unique `session_id` count, and plots the top 10 product categories by revenue.
- **Device & Traffic Source Shares**: Computes percentage revenue shares across `device`, `device_model`, and `traffic_source`, visualizing category, device/traffic distributions with `matplotlib`.

## Tables used

- `DA.session` — Core session identifiers (`ga_session_id`) and session dates
- `DA.session_params` — Geography, device, browser, OS, language, and traffic source/medium attributes
- `DA.account_session` & `DA.account` — Account IDs, email verification status (`is_verified`), and unsubscribe flags (`is_unsubscribed`)
- `DA.order` & `DA.product` — Ordered item links, product categories, product names, prices, and descriptions

## Key findings in the notebook outputs

- **Period & Volume**: `349,545` unique sessions spanning `2020-11-01` to `2021-01-31` across `18` columns (`0` duplicate rows; missing values present in account, product/price, and `browser_language` fields).
- **Geography**: `Americas` leads in revenue (`17,665,280.0`) and unique sessions (`193,179`), followed by `Asia` and `Europe`; at the country level, the `United States` leads in both revenue (`13,943,553.9`) and unique sessions (`153,470`).
- **Top Categories**: `Sofas & armchairs`, `Chairs`, and `Beds` generate the highest revenue overall and within the leading country (`United States`).
- **Devices & Traffic**: `desktop` accounts for ~`59.0%` of revenue (`mobile` ~`38.7%`, `tablet` ~`2.3%`), while `(organic)` (~`34.2%`) and `(direct)` (~`23.4%`) represent the largest traffic source shares.

## Notes / assumptions

- Built for **Google Colab** using `google.colab.auth` and BigQuery queries against `data-analytics-mate.DA`.
- Because `LEFT JOIN`s are used across session, account, and order/product records, multiple related records per session can produce multiple rows in `df`, affecting row-level `price` sums; `max_orders_continent` and `max_orders_country` measure unique `session_id` counts per region.
- `session_date` is parsed with `pd.to_datetime()` inside print statements without casting the column to datetime64 in `df`.

## How to use

Run the cells sequentially in Google Colab (`E_Commerce_Analysis.ipynb`) after authenticating with a Google Cloud account that has access to `data-analytics-mate.DA`.
