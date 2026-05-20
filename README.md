# Forecasting U.S. Energy Demand in the Age of AI

[![R](https://img.shields.io/badge/R-4.3%2B-276DC3?logo=r)](https://www.r-project.org/)
[![Quarto](https://img.shields.io/badge/Quarto-1.4%2B-75AADB?logo=quarto)](https://quarto.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **MBA 6660: Forecasting for Business — Spring 2026**  
> Author: Fatema Tuz Zohra | Advisor: Dr. Sandeep Kumar Rangaraju

---

## 📌 Project Overview

This project forecasts monthly U.S. total primary energy consumption using classical time-series econometric methods. Two models are developed and compared:

| Model | Specification | Purpose |
|---|---|---|
| **SARIMA** | ARIMA(1,0,2)(2,1,1)₁₂ with drift | Baseline seasonal forecasting |
| **ARIMAX** | ARIMA(2,0,1)(2,1,1)₁₂ + COVID dummy | Structural shock modeling |

**Key Findings:**
- The COVID-19 intervention is statistically significant, capturing a cumulative reduction of ~4.4 quadrillion BTU (Mar–Dec 2020)
- ARIMAX improves in-sample fit (AICc: −362.97 vs −346.51) but underperforms SARIMA out-of-sample — a classic overfitting pattern from training-period intervention variables
- Both models systematically **underpredict** 2024–2025 consumption, consistent with structural demand growth from AI data centers not captured in historical data

---

## 📁 Repository Structure

```
us-energy-forecasting/
├── data/
│   └── raw/
│       └── Energy.xlsx              # EIA monthly energy data (Jan 1973–Sep 2025)
├── notebooks/
│   └── Code_ProjectReport.qmd      # Full analysis: EDA → modeling → forecasting
├── reports/
│   ├── Fatema_FinalReport.qmd      # Formatted academic report source
│   ├── Fatema_FinalReport.pdf      # Compiled final report
│   └── figures/                    # High-res output plots (300 dpi JPG)
├── src/
│   └── R/                          # Modular R scripts (see below)
├── docs/
│   └── methodology_notes.md        # Extended methodology notes
├── TS_Project.Rproj                # RStudio project file
├── .gitignore
├── LICENSE
└── README.md
```

---

## 📊 Data

**Source:** [U.S. Energy Information Administration (EIA) Data Browser — Table T01.01](https://www.eia.gov/totalenergy/data/browser/?tbl=T01.01)

| Attribute | Value |
|---|---|
| Variable | Total Primary Energy Consumption |
| Units | Quadrillion BTU (Quad BTU) |
| Frequency | Monthly |
| Sample | January 1973 – September 2025 (633 obs.) |
| Training set | Jan 1973 – Dec 2023 (612 obs.) |
| Test set | Jan 2024 – Sep 2025 (21 obs.) |

---

## 🔬 Methodology

### 1. Exploratory Data Analysis
- Time series decomposition (classical additive)
- Seasonal plots, subseries plots, lag scatterplots
- ACF / PACF analysis at multiple differencing levels

### 2. Stationarity Testing
- KPSS and ADF unit root tests via `unitroot_ndiffs` / `unitroot_nsdiffs`
- Result: d = 1, D = 1 (seasonal period m = 12)

### 3. Model Identification & Selection
- 5 manually identified candidate SARIMA models + 1 auto-selected
- Automatic selection via `fable::ARIMA()` minimizing **AICc**
- Same candidate set replicated for ARIMAX with COVID-19 dummy

### 4. Diagnostic Checking
- Ljung–Box test (lag = 24) on model residuals
- Visual inspection of innovation residuals and ACF

### 5. Forecast Evaluation
- 21-month out-of-sample evaluation (Jan 2024 – Sep 2025)
- Metrics: **RMSE**, **MAE**, **MAPE**
- 95% prediction interval coverage assessment

---

## 📈 Results Summary

| Metric | SARIMA (no COVID) | ARIMAX (with COVID) |
|---|---|---|
| RMSE | **0.2098** | 0.2596 |
| MAE | **0.1628** | 0.2094 |
| MAPE | **1.978%** | 2.555% |
| AICc (in-sample) | −346.51 | **−362.97** |

> The SARIMA model is preferred for point forecasting; ARIMAX is preferred for structural interpretation of the pandemic shock.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **R 4.3+** | Core analysis language |
| **fpp3 / fable** | ARIMA modeling, forecasting, accuracy metrics |
| **feasts** | Feature extraction, ACF/PACF, decomposition |
| **tsibble** | Tidy time-series data structures |
| **readxl** | Excel data ingestion |
| **ggplot2** | Visualization |
| **Quarto** | Reproducible report rendering |

---

## 🚀 Reproducing the Analysis

### Prerequisites

Install R (≥ 4.3) and Quarto (≥ 1.4), then install required packages:

```r
install.packages(c(
  "fpp3",      # Loads fable, feasts, tsibble, ggplot2
  "readxl",
  "lubridate",
  "urca"
))
```

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/FatemaWSU/us-energy-forecasting.git
   cd us-energy-forecasting
   ```

2. **Open the RStudio project**
   ```
   Double-click TS_Project.Rproj  (or File → Open Project in RStudio)
   ```

3. **Run the analysis notebook**
   ```bash
   # Option A — render to HTML from terminal
   quarto render notebooks/Code_ProjectReport.qmd

   # Option B — open in RStudio and run chunks interactively
   ```

4. **Compile the final report (PDF)**
   ```bash
   quarto render reports/Fatema_FinalReport.qmd
   # Requires a LaTeX distribution (TinyTeX recommended)
   # Install TinyTeX: quarto install tinytex
   ```

> **Note:** The `Image/` folder referenced in the code saves plot outputs. Create it at the project root before running:  
> `mkdir -p Image`  
> Plots will be saved there at 300 dpi.

---

## 📂 Key Files

| File | Description |
|---|---|
| `notebooks/Code_ProjectReport.qmd` | Complete reproducible analysis pipeline |
| `reports/Fatema_FinalReport.qmd` | Academic report with LaTeX formatting |
| `reports/Fatema_FinalReport.pdf` | Compiled final PDF |
| `data/raw/Energy.xlsx` | Raw EIA energy consumption data |

---

## 🔮 Future Work

- Incorporate AI/data center electricity demand as an explicit exogenous regressor
- Evaluate machine learning alternatives (LSTM, Prophet, XGBoost)
- Extend to state-level or sector-level forecasting
- Real-time data pipeline using EIA API

---

## 📜 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## 📧 Contact

**Fatema Tuz Zohra**  
GitHub: [@FatemaWSU](https://github.com/FatemaWSU)  

*MBA candidate, Weber State University — Spring 2026*
