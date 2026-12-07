# Exploratory Data Analysis (EDA) for Online Store

An exploratory data analysis project built in **Python** (`Google Colab` / `Jupyter Notebook`) to audit, clean, merge, and visualize online store order, product, and country data[cite: 13, 14].

## What it does

The notebook (`Exploratory_data_analysis_for_online_store.ipynb`) performs data preparation, metric calculation, and visual exploration across products, sales channels, and countries[cite: 13, 14]:

- **Data Cleaning & Validation**: Checks missing values in `events`, drops rows missing `Country Code` or `Units Sold` (`1,246` rows retained after dropping nulls), parses `Order Date` and `Ship Date` (`%m/%d/%Y`) to `datetime64[ns]`, standardizes object columns with `.str.strip().str.upper()`, removes duplicates, and verifies there are no rows where `Unit Price < Unit Cost`[cite: 14].
- **Country Reference Adjustments & Merging**: Updates `Namibia` (`alpha-2` = `'NA'`) and `Antarctica` (`alpha-2` = `'AQ'`, `region` = `'Antarctica'`, `sub-region` = `'Antarctica'`) in `countries`, renames join keys (`id` -> `Product ID`, `alpha-3` -> `Country Code`), and merges `events`, `products`, and `countries` using left joins[cite: 14].
- **Financial & Channel Metrics**: Computes `Profit` (`Unit Price - Unit Cost`), `Profit From Order` (`Profit * Units Sold`), `Total_Income`, and `Total_Cost`, and reports overall order count, total profit, unique country count in the merged frame, and `ONLINE` vs. `OFFLINE` shares[cite: 14].
- **Visualizations**: Builds a 2x2 `matplotlib` bar chart grid by `item_type` (income, cost, profit, units sold), a 2x2 `Plotly` choropleth map grid by country name (`Price`, `Cost`, `Profit`, `Popularity`), and a 2x2 `matplotlib` pie chart grid comparing `ONLINE` and `OFFLINE` sales channels[cite: 14].

## Datasets used

- `products.csv` — Product catalog attributes (`id`, `item_type`, etc.)[cite: 13, 14]
- `events.csv` — Order records (`Order ID`, `Order Date`, `Ship Date`, `Order Priority`, `Country Code`, `Product ID`, `Sales Channel`, `Units Sold`, `Unit Price`, `Unit Cost`)[cite: 14]
- `countries.csv` — Country reference data (`name`, `alpha-2`, `alpha-3`, `region`, `sub-region`, etc.)[cite: 14]

## Key findings in the notebook outputs

- **Dataset & Channels**: After dropping missing `Country Code` and `Units Sold` values, the working `events` dataset contains `1,246` rows across `10` columns, with `ONLINE` accounting for `~50.16%` and `OFFLINE` for `~49.84%` in the merged `df` (`45` unique `Country Code` values)[cite: 14].
- **Profitability**: Total `Profit From Order` across the merged dataset equals `473,709,035.06`[cite: 14].
- **Product & Geographic Views**: Multi-panel bar charts highlight differences in revenue, cost, profit, and unit volume across product categories (`item_type`), while interactive choropleth maps compare country-level revenue, cost, profit, and order counts[cite: 14].

## Notes / assumptions

- Designed for **Google Colab** (`drive.mount('/content/drive')` and `%cd /content/drive/MyDrive/mate`)[cite: 14].
- `countries` is renamed using `alpha-3` -> `Country Code` prior to merging with `events`, and row counts (`len(df)`) reflect post-merge rows rather than distinct `Order ID`s[cite: 14].
- Delivery duration (`Ship Date - Order Date`) is not yet computed in the notebook cells, and `seaborn` is imported without active chart calls[cite: 13, 14].

## How to use

1. Place `products.csv`, `events.csv`, and `countries.csv` in `/content/drive/MyDrive/mate` (or update the path in the setup cell)[cite: 13, 14].
2. Open `Exploratory_data_analysis_for_online_store.ipynb` in Google Colab or Jupyter Notebook and run the cells sequentially[cite: 13, 14].
