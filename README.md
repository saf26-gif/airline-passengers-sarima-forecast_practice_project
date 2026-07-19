# Airline Passengers Time Series Forecasting

A complete time series forecasting pipeline built on the classic International Airline Passengers dataset (monthly totals, Jan 1949–Dec 1960), developed as a foundational practice project before applying the same methodology to a larger, original dataset.

## Objective
To forecast future airline passenger volumes by identifying and modeling the underlying trend and seasonal patterns in historical monthly data using classical statistical methods.

## Methodology
- **Data Cleaning:** Removed footer/citation rows, converted the date column to a proper datetime index.
- **Exploratory Analysis:** Visualized the raw series, identifying a clear upward trend and a repeating yearly seasonal pattern with amplitude that grows over time (multiplicative seasonality).
- **Decomposition:** Used multiplicative seasonal decomposition to separate the series into trend, seasonal, and residual components.
- **Stationarity Testing:** Applied the Augmented Dickey-Fuller (ADF) test, confirming the raw series was non-stationary (p ≈ 0.99).
- **Differencing:** Applied both regular differencing (removing trend) and seasonal differencing at lag 12 (removing the yearly pattern) to achieve stationarity.
- **Parameter Selection:** Used ACF and PACF plots to identify appropriate AR and MA orders.
- **Modeling:** Fit a SARIMA(1,1,1)x(1,1,1,12) model on a training set (first 120 months), holding out the last 24 months for evaluation.
- **Evaluation:** Forecasted the held-out period and compared against actual values.

## Results
- **RMSE:** ≈ 73.45 (thousand passengers)
- **MAPE:** ≈ 14.7% — a reasonable result for a classical statistical model trained on a relatively short (10-year) window.
- The model successfully captured seasonal timing and overall growth trend, with some underestimation of peak magnitudes in later forecasted months.

## Tools Used
Python, pandas, statsmodels, matplotlib, numpy

## Notes
This project was built as a learning exercise to establish a solid foundation in time series methodology (decomposition, stationarity, differencing, SARIMA) before applying the same pipeline to a larger, original dataset as part of a broader data science portfolio.
