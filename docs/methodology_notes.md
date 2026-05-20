# Methodology Notes

Extended technical notes on modeling decisions made in this project.

---

## 1. Why SARIMA and ARIMAX?

Classical ARIMA-family models were chosen over machine learning alternatives for three reasons:
1. **Interpretability** — Coefficients have direct economic interpretations
2. **Policy relevance** — Prediction intervals support grid investment decisions
3. **Parsimony** — Long monthly series (633 obs.) with stable seasonality fits Box-Jenkins assumptions well

---

## 2. Differencing Decision

| Test | Result | Implication |
|---|---|---|
| `unitroot_ndiffs` | d = 1 | Stochastic trend present |
| `unitroot_nsdiffs` | D = 1 | Seasonal unit root present |
| Box-Cox λ (Guerrero) | λ ≈ 0.99 ≈ 1 | Additive decomposition appropriate; no log transform needed |

---

## 3. Model Selection Logic

**Candidate identification from ACF/PACF:**
- After seasonal diff (D=1): ACF cuts off at lag 2 → MA(2); PACF spike at lag 1 → AR(1)
- After both diffs (d=1, D=1): weak correlations → low-order terms sufficient
- Seasonal component: SMA(1) appropriate from seasonal ACF spike at lag 12

**Five manual candidates + auto:**
```
ARIMA(1,1,1)(0,1,1)[12]   AICc = −324.36
ARIMA(0,1,2)(0,1,1)[12]   AICc = −324.16
ARIMA(2,1,0)(0,1,1)[12]   AICc = −306.43
ARIMA(0,1,1)(0,1,1)[12]   AICc = −303.29
ARIMA(1,0,1)(0,1,1)[12]   AICc = −266.47
Auto ARIMA(1,0,2)(2,1,1)[12] with drift  AICc = −346.51  ← SELECTED
```

**Key insight from auto-selected model:**
- `d = 0` (no regular differencing): non-stationarity captured by deterministic drift term
- `P = 2` (two seasonal AR terms): captures additional annual persistence
- Drift term implies long-run deterministic growth trend

---

## 4. COVID-19 Intervention Variable

```
x_t = 1  if  March 2020 ≤ t ≤ December 2020
x_t = 0  otherwise
```

**Rationale:**
- March 2020: U.S. national emergency declared; economic shutdowns begin
- December 2020: Vaccines authorized; partial reopening; energy demand starts recovering
- The dummy is zero in the test period, so β̂ acts as a downward constant adjustment on training-period intercept — explaining the out-of-sample underprediction

**Estimated effect:**
- β̂ = −0.436 (SE = 0.096), p < 0.001
- Cumulative impact: −0.436 × 10 months ≈ −4.36 Quad BTU

---

## 5. Why SARIMA Outperforms ARIMAX Out-of-Sample

This is a textbook bias-variance tradeoff:
- ARIMAX captures the COVID shock perfectly in-sample → lower AICc
- The COVID dummy = 0 for all test period months → it implicitly shifts the forecast baseline down slightly
- SARIMA has no such artificial downward adjustment → more accurate post-pandemic

**Lesson for portfolio:** Better in-sample fit does NOT guarantee better out-of-sample forecast. Always evaluate on held-out data.

---

## 6. Structural Break: AI/Data Center Demand

January 2024 realized consumption (9.10 Quad BTU) exceeds the ARIMAX 95% PI upper bound (8.97). This cannot be explained by model misspecification alone — it suggests a **structural upward shift** in energy demand consistent with:

- Rapid U.S. data center construction (Microsoft, Google, Amazon, Meta 2023–2025 buildouts)
- AI inference and training workloads (GPUs running 24/7)
- Crypto mining resurgence

**Future modeling recommendation:** Add U.S. commercial electricity demand, data center capacity (MW), or hyperscaler CapEx as explicit exogenous regressors in ARIMAX.

---

## 7. References

- Hyndman, R. J. & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts. https://otexts.com/fpp3
- Box, G. E. P., Jenkins, G. M., & Reinsel, G. C. (2008). *Time Series Analysis: Forecasting and Control* (4th ed.). Wiley.
- U.S. EIA. (2026). Total Energy Data Browser. https://www.eia.gov/totalenergy/data/browser/
