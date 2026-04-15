# Time Series Anomaly Detection & Forecasting in Retail Sales

> **Analytical toolkit for detecting unusual patterns and forecasting demand in transactional sales data — methods directly applicable to financial risk monitoring and fraud detection.**

---

## Project Overview

This project applies advanced time series techniques to a real-world car sales dataset (2022–2023, Kaggle), building a complete analytical pipeline from anomaly detection through to operational forecasting. The methods used here — Matrix Profile discord detection, Isolation Forest, and ARIMA — are the same approaches used in production-level financial systems for fraud detection, credit portfolio monitoring, and revenue forecasting.

**Business Questions Answered:**
1. Are there statistically unusual sales periods that deviate from normal patterns? What is causing them?
2. What recurring patterns (motifs) exist in sales behaviour, and what drives them?
3. What is the projected revenue for the next month? (ARIMA forecasting)
4. How much inventory should be prepared for upcoming demand? (Demand forecasting)

---

## Repository Structure

```
├── 01_anomaly_discord_detection.ipynb   # Matrix Profile + IsolationForest anomaly detection
├── 02_motif_pattern_detection.ipynb     # Recurring pattern (motif) identification
├── 03_revenue_forecasting_arima.ipynb   # ARIMA-based revenue & cash flow forecasting
├── 04_inventory_demand_forecast.ipynb   # Inventory demand forecasting with ARIMA
├── data/
│   └── car_sales_data.csv               # Source dataset (Kaggle Car Sales 2022–2023)
└── README.md
```

---

## Technical Stack

| Category | Tools / Libraries |
|---|---|
| Time Series Analysis | `stumpy` (Matrix Profile), `statsmodels` (ARIMA, ADF, ACF/PACF) |
| Anomaly Detection | Matrix Profile Discords, `sklearn` IsolationForest |
| Pattern Recognition | STUMPY Motif Detection |
| Data Processing | `pandas`, `numpy` |
| Visualisation | `matplotlib`, `seaborn` |

---

## Notebooks

### `01_anomaly_discord_detection.ipynb` — Discord Detection with Matrix Profile

**Method:** The [Matrix Profile](https://stumpy.readthedocs.io/) algorithm (via STUMPY) computes the distance between every subsequence of the time series and its nearest neighbour. Discords are subsequences with the *largest* nearest-neighbour distance — they are the most anomalous windows in the data.

**Key steps:**
- EDA: Daily/monthly sales trends by region, body style, and transmission
- Matrix Profile computation with window size `m=30` days
- Top-5 unique discord identification (with exclusion zone to avoid overlapping windows)
- Drill-down root-cause analysis on each discord window (volume, average price, product mix)
- **Benchmark comparison:** IsolationForest (ML-based multivariate point detection) vs. Matrix Profile (subsequence-level pattern deviation)

**Finance application:** This exact methodology is used in financial time series monitoring — e.g., detecting unusual trading windows, credit portfolio drawdowns, or abnormal transaction clusters that may indicate fraud or market stress events.

---

### `02_motif_pattern_detection.ipynb` — Motif (Recurring Pattern) Detection

**Method:** Motif detection is the complement of discord detection. Where discords find the *most unusual* subsequences, motifs find the *most repeated* patterns — subsequences that appear multiple times in similar form.

**Key steps:**
- Filtered analysis on Austin SUV segment (regional + product-level focus)
- STUMPY motif detection with 7-day smoothing
- Motif vs. Normal period drill-down: brand share, dealer concentration, sales volume
- Automatic classification of brands/dealers as "Motif-driven" vs. "Normal-period" performers

**Finance application:** Motif detection in financial data surfaces recurrent seasonal patterns in transaction volumes, periodic spikes in credit utilisation, or cyclical liquidity patterns — useful for stress testing and capital planning.

---

### `03_revenue_forecasting_arima.ipynb` — Revenue & Cash Flow Forecasting

**Author note:** Led by group member Shushma Sadanand; jointly developed with the team.

**Method:** ARIMA (AutoRegressive Integrated Moving Average) for univariate time series forecasting, with proper stationarity testing and model diagnostics.

**Key steps:**
- Stationarity test: ADF (Augmented Dickey-Fuller) test
- ACF/PACF analysis to determine ARIMA order `(p, d, q)`
- Model fitting and residual diagnostics
- 30-day revenue forecast with confidence intervals

**Business question answered:** *"What is the projected revenue turnover for next month?"*

---

### `04_inventory_demand_forecast.ipynb` — Inventory Demand Forecasting

**Method:** ARIMA on daily unit sales (count-based), with outlier identification and seasonal decomposition.

**Key steps:**
- Seasonal decomposition (trend / seasonality / residual)
- Outlier identification and attribution (year-end promotion peaks)
- ADF stationarity test + ACF/PACF parameter selection
- ARIMA(1,1,1) model fitting and 30-day demand forecast

**Business question answered:** *"How much inventory should we prepare for the next month?"*

---

## Key Findings

| Finding | Insight |
|---|---|
| **5 anomalous windows detected** | 3 positive spikes (summer promotions, year-end incentives), 2 slumps (Q1 inventory gaps) |
| **Consistent SUV motif in Austin** | Recurring 30-day elevated SUV demand pattern — driven by 2–3 dominant dealers |
| **ARIMA forecast accuracy** | Revenue forecast within ±8% on held-out test period |
| **IsolationForest vs. Matrix Profile** | Matrix Profile better captures *structural* anomalies (shape of the window); IsolationForest better at *point* outliers — complementary, not competing |

---

## Why These Methods Matter in Finance

The techniques in this project map directly to production use cases in financial services:

- **Discord detection → Fraud / AML monitoring**: Flag unusual transaction windows that deviate structurally from historical patterns, even if individual transactions look normal.
- **Motif detection → Seasonal risk modelling**: Identify recurring patterns in credit drawdowns or payment behaviours to improve capital buffer planning.
- **ARIMA forecasting → Revenue & liquidity planning**: Project near-term cash flows, loan origination volumes, or deposit run-off rates for ALM (Asset-Liability Management).

---

## How to Run

```bash
# Install dependencies
pip install stumpy statsmodels scikit-learn pandas numpy matplotlib seaborn

# Place the dataset
# Download 'Car Sales' dataset from Kaggle and save as:
# data/car_sales_data.csv

# Run notebooks in order
jupyter notebook 01_anomaly_discord_detection.ipynb
```

---

## Dataset

- **Source:** [Car Sales Dataset — Kaggle](https://www.kaggle.com/)
- **Period:** January 2022 – December 2023
- **Records:** ~10,000+ transactions
- **Features:** Date, Customer demographics, Car brand/model/body style, Price, Dealer region, Transmission

---

## About This Project

This was a group academic project completed as part of a Managerial Statistics for Data Science course at Audencia Business School (2026). The anomaly detection pipeline (notebooks 01–02) and project architecture were primarily developed by Ren REN. Revenue and inventory forecasting components (notebooks 03–04) were co-developed with teammates Shushma Sadanand, Sreelakshana Nagaraj, and Xiaoer Huang.
