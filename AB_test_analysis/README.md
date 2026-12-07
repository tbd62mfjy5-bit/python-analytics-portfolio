# A/B Testing & Conversion Analysis

A Python and SQL portfolio project that extracts multi-variant A/B testing telemetry from **Google BigQuery**, performs automated statistical significance testing (two-proportion Z-test), and exports structured metrics for a Tableau dashboard.

## Interactive Dashboard

An interactive Tableau Public dashboard has been built to visualize the test variants and conversion metrics:
👉 [View A/B Test Dashboard on Tableau Public](https://public.tableau.com/app/profile/yehor.kahadii/viz/A_Btest_17959902481480/Dashboard1?publish=yes)

## What it does

The notebook evaluates concurrent A/B tests across key conversion funnel events (`add_payment_info`, `add_shipping_info`, `begin_checkout`, and `new account`) normalized by total session volume.

The analytical workflow incorporates:
- **BigQuery Extraction**: Joins session telemetry, geographic/device/channel dimensions, test assignments (`test`, `test_group`), orders, funnel events, and account creations into a unified long-format table (`event_name`, `value`), exported as `AB_dataset.csv`.
- **Metric Aggregation**: Sums control (`test_group = 1`) and test (`test_group = 2`) session counts and event counts per test variant.
- **Statistical Testing**: Computes conversion rates, relative percentage lift/drop (`metric_change`), and runs a two-proportion Z-test (`statsmodels.api.stats.proportions_ztest`) for each funnel metric.
- **Significance Flagging**: Marks statistically significant differences at `alpha = 0.05` (`p_value < 0.05`) and exports the summary table to `ab_test_results.csv` (`sep=';'`, `encoding='utf-8-sig'`).

## Tables used

- `DA.ab_test` — Session-level test and test group assignments
- `DA.session` — Core session identifiers and dates
- `DA.session_params` — Session attributes (`country`, `device`, `continent`, `channel`)
- `DA.order` — Order records linked by `ga_session_id`
- `DA.event_params` — Funnel and behavioral events (`event_name`)
- `DA.account_session` — Account-to-session links for new account tracking

## Output columns / Metrics (`ab_test_results.csv`)

- `test_number` — A/B test identifier (`test`)
- `metric` — Metric label (`add_payment`, `add_shipping`, `begin_checkout`, `new_accounts`)
- `numerator_event` / `denominator_event` — Event name in numerator and baseline denominator (`session`)
- `numerator_test` / `denominator_test` — Event count and session count in the test group (`test_group = 2`)
- `conversion_rate_test` / `conversion_rate_control` — Event-to-session ratio for test and control (`test_group = 1`) groups
- `numerator_control` / `denominator_control` — Event count and session count in the control group
- `metric_change` — Relative percentage change vs. control: `((conv_test - conv_control) / conv_control) * 100`
- `z_stat` / `p_value` — Two-proportion Z-test statistic and two-sided p-value
- `significant` — `'TRUE'` or `'FALSE'` based on `p_value < 0.05`

## Notes / assumptions

- Built for **Google Colab** using `google.colab.auth` and BigQuery queries against `data-analytics-mate.DA`.
- Funnel event counts use `COUNT(ga_session_id)` in the `events` CTE while session counts use `COUNT(DISTINCT ga_session_id)`, so multiple occurrences of the same event within a single session contribute to the numerator.
- Two-proportion Z-tests are evaluated independently per test and metric without multiple-testing correction.

## How to use

Run the cells sequentially in Google Colab (`A_B_test_analysis.ipynb`) after authenticating with a Google Cloud account that has access to `data-analytics-mate.DA`.
