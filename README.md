<div align="center">

# 📊 PhonePe Data Analysis

### Exploring India's Digital Payment Landscape | 2018–2021

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

[Explore Notebook](notebooks/phonepe_analysis.ipynb) · [Read Project Report](reports/PROJECT_REPORT.md) · [Dataset Details](data/README.md)

</div>

---

## 🎯 Project overview

A data analyst portfolio project exploring PhonePe transactions, user adoption, app engagement, device usage and demographics across India from Q1 2018 to Q2 2021.

## 📈 Key findings

- **36 states and union territories** in the source state tables; five datasets.
- **13.44 crore → 394.14 crore** quarterly transactions over the analysis period.
- **10.75%** quarter-on-quarter decline in Q2 2020, followed by recovery.
- **43.1%** merchant-payment share in Maharashtra, Q2 2021.
- **0.4188** Pearson correlation between district population density and transaction volume (628 matched districts).

## 🛠️ Technology stack

| Technology | Purpose |
| --- | --- |
| Python | Data analysis and programming |
| Pandas | Data manipulation, cleaning and aggregation |
| NumPy | Numerical computing |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis |
| Excel | Source data ingestion |

**Core skills:** Exploratory Data Analysis (EDA), data quality checks, merging, aggregation, visualization and business insights.

## 📁 Project structure

```text
Phone_pay_data_analysis_/
├── data/
│   └── README.md
├── notebooks/
│   └── phonepe_analysis.ipynb
├── presentation/
│   └── README.md
├── reports/
│   └── PROJECT_REPORT.md
├── requirements.txt
└── README.md
```

- [Jupyter Notebook](notebooks/phonepe_analysis.ipynb) — analysis code and saved outputs.
- [Project Report](reports/PROJECT_REPORT.md) — methodology, findings, recommendations and limitations.
- [Dataset documentation](data/README.md) — workbook requirements and sheet descriptions.
- [Presentation folder](presentation/README.md) — slide overview; original PPTX pending upload.
- [Python dependencies](requirements.txt).

## 🔍 Analytical workflow

1. Load and understand five Excel datasets.
2. Inspect summary statistics, data types and missing values.
3. Analyze transaction trends, categories, device brands and district populations.
4. Combine relevant datasets and calculate ratios and correlation.
5. Visualize findings using line, bar, donut and scatter charts.
6. Summarize business insights and limitations.

## 🚀 Getting started

Install Python and the required libraries:

```bash
pip install -r requirements.txt
```

Place your authorized copy of the original `phonepe-pulse_raw-data.xlsx` workbook in `data/`. Copy it into `notebooks/` for execution with the unchanged notebook, or update the five `read_excel` paths to `../data/phonepe-pulse_raw-data.xlsx` when running from the notebook directory. The workbook is required for a fresh execution and is not included in this repository at present. The notebook has saved outputs for review.

## 📌 Interpretation notes

The findings are historical, based on the supplied project outputs. App opens are not completed payments; registration ratios are not verified individual adoption rates. The notebook's state/district consistency check needs correction before it can validate cross-level totals. See the [report](reports/PROJECT_REPORT.md) for details.

## 👨‍💻 Author

Barkat Ulla — Data Analytics Portfolio Project
