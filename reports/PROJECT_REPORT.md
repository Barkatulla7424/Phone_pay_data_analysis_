# 📊 PhonePe Transaction and User Analytics

**Technical project report | Q1 2018 – Q2 2021**

[← Project home](../README.md) · [Notebook](../notebooks/phonepe_analysis.ipynb) · [Dataset](../data/README.md)

---

## Executive summary

This portfolio project explores digital payment activity, registered users, app opens, device usage and demographic relationships across India from Q1 2018 through Q2 2021. The analysis uses Python, Pandas, NumPy and Matplotlib in Jupyter Notebook. The findings below are historical and reflect the supplied notebook and presentation, not current PhonePe performance.

## Data and methodology

| Dataset | Rows | Analytical purpose |
|---|---:|---|
| State_Txn and Users | 504 | State-level quarterly transactions, values, registrations and app opens |
| State_TxnSplit | 2,514 | Transaction categories and amounts |
| State_DeviceData | 5,544 | Device brands and registrations |
| District_Txn and Users | 10,248 | District-level transactions and users |
| District Demographics | 742 | Population, area and density |

The source state tables cover 36 states and union territories. The notebook loads five Excel sheets, inspects data types, descriptive statistics and missing values, aggregates and ranks records, joins demographic and transaction tables, calculates ratios and Pearson correlation, and uses line, bar, donut and scatter charts to communicate findings.

## Key findings

| Metric | Result | Interpretation |
|---|---|---|
| National quarterly transactions | 13.44 crore (Q1 2018) to 394.14 crore (Q2 2021) | Strong historical growth |
| National quarterly change, Q2 2020 | -10.75% | Temporary decline followed by recovery |
| Maharashtra merchant payments, Q2 2021 | 43.1% of transactions | Largest category by count for that state and quarter |
| Maharashtra peer-to-peer payments, Q2 2021 | 39.8% | Second-largest category |
| Maharashtra Xiaomi share, Q2 2021 | 24.6% of registered users | Largest reported device-brand share |
| Registrations relative to summed district population, Q2 2021 | Delhi ~67%; Meghalaya ~6% | Substantial geographic variation |
| Population density vs. transaction volume | Pearson r = 0.4188, 628 matched districts | Moderate positive association, not causation |

Maharashtra's quarterly transaction count and amount both increased overall, with a dip in Q2 2020. Its recorded app opens also grew substantially over the observed period. App opens measure interactions rather than completed payments; device registration shares do not measure payment frequency.

## Business implications and recommendations

- Investigate the causes of the Q2 2020 decline and subsequent recovery using contextual data.
- Examine merchant-payment adoption alongside peer-to-peer activity to understand differences in payment behavior.
- Investigate low registration-to-population ratios alongside infrastructure, connectivity and demographic context before deciding on expansion opportunities.
- Use device-brand distributions to prioritize compatibility testing, while validating actual engagement with separate metrics.
- Explore population size, density and other potential drivers in a multivariate analysis before attributing growth to geography.

## Limitations and quality checks

- The original workbook is required to reproduce the analysis; it was not included with the supplied notebook and presentation. Results in this report were transcribed from the supplied project outputs and were not independently recomputed.
- The notebook's state-versus-district consistency check (Task 3.1) aggregates the state-level table on both sides. It does not establish agreement with the district table. Correct the district-side source, compare at state/year/quarter grain, and investigate differences.
- Task 2.5 uses the mean of existing ATV values; for overall transaction-weighted ATV, divide total transaction amount by total transaction count.
- Registrations can be cumulative; avoid summing quarterly snapshots and describing the result as unique users. Registration-to-population ratios are approximations, not verified individual adoption rates.
- The density correlation uses matched districts only; unmatched districts and outliers may affect representativeness. No causal conclusion is supported.
- Early app-open zeros should be checked against data availability before being interpreted as no engagement.

## Conclusion

The analysis documents the historical expansion of digital payments across India, geographic variation in registrations, differences in transaction categories and device usage, and a moderate association between district population density and transaction volume. The work demonstrates exploratory data analysis, aggregation, joins, visualization and business interpretation.

## Sources

Supplied project notebook: `notebooks/phonepe_analysis.ipynb`; supplied 14-slide presentation: `PhonePe_Analytics_final.pptx` (particularly slides 2–4 and 6–14). Dataset period: Q1 2018–Q2 2021.
