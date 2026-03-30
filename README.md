# ♻️ Time Series Analysis of Recycled Plastic Prices in South Korea

> Analyzing structural patterns and forecasting future price trends of recycled waste plastics using ARIMA models, within the context of the circular economy and ESG management.

---

## Overview

This project performs time series analysis on monthly average recycled waste plastic prices in South Korea (January 2003 – January 2025), sourced from the Korea Environment Corporation's Resource Circulation Information System. Using classical time series methods — stationarity testing, ACF/PACF-based model identification, and ARIMA modeling — the study identifies the structural characteristics of plastic price fluctuations and forecasts price trends through December 2025.

---

## Background & Motivation

As circular economy principles and ESG (Environmental, Social, Governance) frameworks gain traction globally, the price of recycled waste plastic has emerged as a key structural economic indicator — reflecting recycling industry profitability, policy effectiveness, and market supply-demand dynamics.

Plastic is widely used across industries due to its durability and processability, yet its near-permanent chemical structure makes biodegradation difficult, contributing to ocean pollution, ecosystem disruption, and microplastic contamination. Increasing the recycling rate of plastics has become a central goal of environmental policy and industrial strategy.

This project aims to:
1. Identify whether recycled plastic prices exhibit structural patterns such as trend or seasonality
2. Evaluate the predictability of price movements using 20+ years of historical data
3. Derive policy and industry implications from the forecasting results

---

## Dataset

- **Source**: Korea Environment Corporation — Resource Circulation Information System ([recycling-info.or.kr](https://www.recycling-info.or.kr/sds/marketIndex.do?menuNo=M130301))
- **Period**: January 2003 – January 2025 (monthly, unit: KRW/kg)
- **Variable**: National average recycled waste plastic price
- **Key characteristics**: Clear long-term upward trend, stable variance, no significant monthly seasonality

---

## Methodology

### 1. Exploratory Data Analysis
- Visualized raw time series to identify long-term trend and variance structure
- Confirmed non-stationarity: gradual upward trend in mean; variance relatively stable

### 2. Stationarity Testing & Transformation
- ACF showed slowly decaying pattern → non-stationary confirmed
- Applied **log transformation** (variance stabilization) + **1st-order differencing** (trend removal)
- No 12-month seasonal pattern detected → seasonal differencing not applied

### 3. Model Identification
- ACF of transformed series: significant at lags 1–2 → suggests MA(2)
- PACF: cutoff at lag 2 → suggests AR(2)
- Candidate models: `ARIMA(0,1,2)`, `ARIMA(1,1,1)`, `ARIMA(1,1,2)`, `ARIMA(2,1,0)`, `ARIMA(2,1,1)`, `ARIMA(2,1,2)`

### 4. Model Diagnostics

| Model | AIC | Coefficient Significance | Residual (Ljung-Box) |
|-------|-----|--------------------------|----------------------|
| ARIMA(0,1,2) | **-1217.64** | All significant (p<0.01) | ✅ White noise |
| ARIMA(1,1,1) | -1213.51 | All significant | ✅ White noise |
| ARIMA(1,1,2) | -1216.35 | AR(1), MA(1) non-significant | ✅ White noise |
| ARIMA(2,1,0) | -1216.85 | All significant | ✅ White noise |
| ARIMA(2,1,1) | -1216.08 | AR(1), MA(1) non-significant | ✅ White noise |
| ARIMA(2,1,2) | -1214.35 | All coefficients non-significant | ✅ White noise |

### 5. Final Model Selection
**ARIMA(0,1,2)** selected based on:
- Lowest AIC (-1217.64) among all candidates
- All coefficients statistically significant at α = 0.01
  - MA(1): 0.1683 (SE=0.0619, z=2.72, p=0.0066)
  - MA(2): 0.1886 (SE=0.0581, z=3.25, p=0.0012)
- Residuals satisfy white noise assumption across all tested lags (Ljung-Box p > 0.05)
- Q-Q plot confirms approximate normality of residuals

---

## Key Results

### 2025 Price Forecast (ARIMA(0,1,2))

| Month | Forecast (KRW/kg) | 95% CI Lower | 95% CI Upper |
|-------|-------------------|--------------|--------------|
| Feb 2025 | 823.32 | 793.44 | 853.19 |
| Mar 2025 | 826.02 | 781.05 | 870.98 |
| Jun 2025 | 831.50 | 748.87 | 914.12 |
| Sep 2025 | 836.97 | 729.12 | 944.83 |
| Dec 2025 | **842.45** | 714.24 | 970.67 |

- Prices are forecast to rise gradually from ~823 KRW/kg (Feb) to ~842 KRW/kg (Dec 2025)
- Confidence intervals widen progressively with forecast horizon, reflecting accumulating uncertainty in long-term prediction
- The gradual upward trajectory suggests recycled plastic prices follow a structurally predictable trend rather than random movement

---

## Conclusions & Limitations

**Conclusions:**
- Recycled waste plastic prices in South Korea exhibit a clear long-term upward trend, predictable through ARIMA modeling
- ARIMA(0,1,2) provides a statistically sound and parsimonious fit, with practical implications for recycling industry planning and policy development
- The results can serve as empirical reference material for supply-demand strategy and circular economy policy evaluation

**Limitations:**
- Univariate model only — does not incorporate exogenous variables (e.g., international oil prices, exchange rates, trade policy)
- Future work: multivariate models (ARIMAX, VAR), structural break analysis, or deep learning approaches (LSTM, Prophet) for comparison

---

## Tech Stack

- **Language**: R
- **Packages**: `forecast`, `tseries`, `astsa`, `lmtest`, `portes`, `dplyr`, `stringr`, `car`, `showtext`

---

## Project Structure

```
recycled-plastic-price-forecast/
├── data/
│   └── recycled_resource_plastic_price_fixed.csv
├── code/
│   ├── analysis_original.R
│   └── analysis_clean.R
├── report/
│   └── 재활용 폐플라스틱 가격 시계열 분석.pdf
└── README.md
```

---

## How to Run

1. Place the CSV data file and R scripts in the same directory
2. Adjust the file path in the R script to match your local environment
3. Run `analysis_clean.R` sequentially from top to bottom

---

## Authors

- 정선우 (Sunwoo Jung)
- 김서윤 (Seoyun Kim)

*Applied Time Series Analysis*

---

## References

- 박병한 (2008). *시계열 분석: 이론과 실제 (Box & Jenkins 공저)*. 자유아카데미.
- 이성덕 (2017). *SAS와 R을 이용한 시계열자료분석*. 자유아카데미.
- 정은서, 임성균 (2024). 폐플라스틱 에너지화의 경제성 평가. KOSCO SYMPOSIUM.
- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5th ed.). Wiley.
- 한국환경공단 자원순환마루: https://www.recycling-info.or.kr
