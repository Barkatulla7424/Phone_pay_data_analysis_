# PhonePe Data Analysis | Python EDA

A data analyst portfolio project exploring PhonePe transactions, user adoption, app engagement, device usage and demographics across India from Q1 2018 to Q2 2021.

## Project highlights

- **36 states and union territories** in the source state tables; five datasets.
- **13.44 crore → 394.14 crore** quarterly transactions over the analysis period.
- **10.75%** quarter-on-quarter decline in Q2 2020, followed by recovery.
- **43.1%** merchant-payment share in Maharashtra, Q2 2021.
- **0.4188** Pearson correlation between district population density and transaction volume (628 matched districts).

## Tools and skills

Python · Pandas · Matplotlib · Jupyter Notebook · Excel data ingestion · Exploratory Data Analysis · Data quality checks · Aggregation · Data merging · Visualization · Business insights

## Project files

- [Jupyter Notebook](phonepe%281%29.ipynb) — analysis code and saved outputs.
- [Project Report](PROJECT_REPORT.md) — methodology, findings, business recommendations and limitations.
- Original presentation: `PhonePe_Analytics_final.pptx` (provided separately; not yet uploaded).

## Analytical workflow

1. Load and understand five Excel datasets.
2. Inspect summary statistics, data types and missing values.
3. Analyze transaction trends, categories, device brands and district populations.
4. Combine relevant datasets and calculate ratios and correlation.
5. Visualize findings using line, bar, donut and scatter charts.
6. Summarize business insights and limitations.

## Run locally

Install Python and the required libraries:

```bash
pip install pandas matplotlib openpyxl jupyter
```

Place the original `phonepe-pulse_raw-data.xlsx` workbook next to the notebook and open the notebook in Jupyter. The workbook is required for a fresh execution and is not included in this repository at present. The notebook has saved outputs for review.

## Interpretation notes

The findings are historical, based on the supplied project outputs. App opens are not completed payments; registration ratios are not verified individual adoption rates. The notebook's state/district consistency check needs correction before it can validate cross-level totals. See the [report](PROJECT_REPORT.md) for details.

## Author

Barkat Ulla — Data Analytics Portfolio Project
