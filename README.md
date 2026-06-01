# FP&A Dashboard & EPM Simulation – Superstore Retail

*Automated budgeting, forecasting, variance analysis, and interactive reporting*

---

## 📌 Overview

This project simulates a complete **Enterprise Performance Management (EPM)** engagement for a national retailer. It transforms raw transactional data into a production‑ready FP&A workflow:

- **Data consolidation** – ETL pipeline that cleans and aggregates sales data.
- **Budgeting & forecasting** – Baseline YoY budget + rolling 3‑month forecast.
- **Advanced forecasting** – Meta’s Prophet model to capture seasonality (MAPE improvement from 29% → 20.8%).
- **Variance analysis** – Drill‑down from total variance to individual product root causes.
- **Executive dashboard** – Interactive Power BI report with three focused pages.

---

## 🛠 Tools & Technologies

| Area | Tools |
|------|-------|
| Data processing | Python (Pandas, NumPy, Matplotlib, Seaborn, Prophet) |
| Forecasting | Prophet (Meta), scikit‑learn |
| Reporting | Power BI Desktop |
| Version control | Git + GitHub |

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `FPandA.ipynb` | Full Python notebook: ETL, KPI creation, budget/forecast logic, Prophet implementation, root cause analysis, and export to CSV. |
| `fpna_dataset.csv` | Clean, aggregated dataset ready for Power BI (monthly sales, profit, budget, forecast, variances). |
| `Superstore_EPM_Dashboard.pbix` | Power BI report with three interactive pages (see below). |
| `README.md` | This file. |

---

## 📊 Power BI Dashboard – Three Pages

### 1. Executive Overview
- **KPI cards**: Total Sales, Total Profit, Profit Margin %, Budget Variance %.
- **Line chart**: Actual Sales vs Budget vs Forecast over time.
- **Line chart**: Profit Margin over time.
- **Column chart**: Sales and Profit by region.
- **Column chart**: Sales by Category.
- **Slicers**: Year, Month.

![Executive Overwiew](/images/Executive_overview.png)

### 2. Forecasting & Planning
- **Line chart**: Sales vs Budget vs Forecast (detailed monthly view).
- **Cards**: Sales, Forecast, Budget variance, Prophet MAPE (20.8%), Baseline MAPE (29.1%), Improvement (+8.3 pp).
- **Table**: Monthly forecast errors (Actual, Budget, Variance, Forecast).

![Planning&Forecasting](/images/Planning&Forecasting.png)

### 3. Variance & Root Cause
- **Matrix drill‑down**: Region → Category → Sub‑Category → Product Name. Values: Sales, Profit, Profit Margin.
- **Conditional formatting**: Negative profit in black, low margin in red.
- **Bar chart**: Sales by Sub‑Category.
- **Line chart**: Sales trend for selected region/product.


![Variance&Root](/images/Variance&root.png)

> *Note: Budget is set at the national monthly level – root cause analysis uses actual sales/profit/margin only.*

---

## 🔍 Key Insights from the Analysis

- **Sales grew 32%** from 2014 to 2017, but profit margins are volatile (-18% to +27%).
- **Budget vs Actual**: 2017 exceeded budget in most months (variance up to +39% in November).
- **Forecast accuracy**: Baseline 3‑month MA gave MAPE = 29.08%; Prophet improved to **20.80%** (28% better).
- **Root cause**: July 2014 loss of -$3,702 driven by a *GBC DocuBind P400* (Office Supplies, Binders, Central region) sold at **80% discount**.

---
