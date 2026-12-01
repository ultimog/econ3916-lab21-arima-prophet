# econ3916-lab21-arima-prophet
# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I forecast U.S. inflation with ARIMA and Prophet, and compared them fairly against a naive forecast.

## Methodology
- I pulled monthly U.S. CPI (CPIAUCSL) from FRED, January 1990 to July 2026, filled the one missing month (October 2025), and took logs.
- I held out the last 24 months and let auto_arima choose an order on the rest.
- I tested the residuals with Ljung-Box at lags 6, 12, 18 and 24.
- I fitted Prophet on the same months, and scored both 24-month forecasts with MASE.
- I wrote a function, expanding_mae(), that refits ARIMA before each of the 24 test months and forecasts one month ahead.
- I looked at the changepoints Prophet found in the CPI trend.

## Key Findings
- auto_arima chose ARIMA(0,1,2), with an AIC of -3821.21.
- The Ljung-Box p-values were 0.5803, 0.0034, 0.0013 and 0.0022 at lags 6, 12, 18 and 24: autocorrelation remains at lags 11 and 12, a leftover yearly pattern.
- On the 24-month forecasts, MASE was 1.2564 for ARIMA and 1.9529 for Prophet. Both are above 1 partly because they compare 24-month-ahead forecasts with one-month naive errors.
- Refitted before every month and forecasting one month ahead, ARIMA's MAE was 0.00140, against 0.00283 for the naive forecast on the same months: about half the naive forecast's error.
- Prophet's largest changepoints included the Great Recession (2008-10-01 and 2009-11-01), but its last candidate changepoint was 2017-08-01, so it could not place one on COVID or the 2021-22 inflation surge.
