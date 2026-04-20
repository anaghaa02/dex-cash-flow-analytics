# DEX Cash Flow Analytics: Forecasting, Risk Signals, and Financial Performance Dashboard

## Project Overview

This project analyzes the financial performance and cash flow management of DEX using Python and Power BI.

The objective is to identify potential liquidity concerns, understand financial performance trends, and build a simple predictive monitoring layer that supports better cash flow decision-making.

The project combines:

- Data cleaning and preparation
- Financial KPI engineering
- Exploratory data analysis
- Cash flow forecasting
- Anomaly detection
- Cash flow risk classification
- Model driver interpretation
- Power BI dashboarding

This was developed as a finance analytics case study using static historical financial data.

---

## Business Problem

DEX shows potential cash flow and liquidity management concerns. The main issues explored in this project include:

- Fluctuating Net Cash Flow
- Increasing expenses relative to revenue
- Imbalance between receivables and payables
- Changes in debt-to-equity structure
- Possible working capital pressure

The analysis aims to understand whether DEX may face liquidity challenges and which financial indicators should be monitored more closely.

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, KPI engineering, EDA, forecasting, anomaly detection, classification |
| Pandas / NumPy | Data manipulation and financial metric creation |
| Matplotlib | Data visualization in Python |
| Scikit-learn | Forecasting, anomaly detection, classification, feature importance |
| Power BI | Dashboard creation and financial storytelling |
| CSV | Data exchange between Python and Power BI |

---

## Repository Structure

```text
dex-cash-flow-analytics/
│
├── notebooks/
│   └── dex_cash_flow_ml_analysis.ipynb
│
├── data/
│   ├── finance_dataset_final_for_powerbi.csv
│   └── finance_forecast.csv
│
├── dashboard/
│   └── dex_cash_flow_dashboard.pbix
│
├── reports/
│   └── dex_finance_case_study_report.pdf
│
├── images/
│   ├── page_1_financial_performance_overview.png
│   ├── page_2_liquidity_working_capital.png
│   └── page_3_forecast_risk_signals.png
│
└── README.md
