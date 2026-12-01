# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I forecast monthly U.S. log CPI with ARIMA and Prophet and compared their accuracy against a naive forecast using MASE and an expanding-window backtest.

## Methodology
- Pulled monthly U.S. CPI (CPIAUCSL) from FRED from January 1990 to July 2026, filled the one missing month, October 2025, by interpolation, and took logs.
- Used ACF and PACF plots of differenced log CPI to get a first idea of the ARIMA order.
- Held out the last 24 months and let auto_arima choose an order on the rest, with no seasonal part and one difference.
- Tested the ARIMA residuals with the Ljung-Box test at lags 6, 12, 18, and 24.
- Fitted Prophet on the same training months and forecast the same 24 test months.
- Scored both 24-month forecasts with MASE, which divides each model's error by the naive one-month error on the training months.
- Wrote a function, expanding_mae(), that refits ARIMA before each of the 24 test months and forecasts one month ahead, then compared its error with the naive forecast on the same months.

## Key Findings
- auto_arima chose ARIMA(0, 1, 2) with an AIC of -3821.21.
- The Ljung-Box p-values were 0.5803 at lag 6, 0.0034 at lag 12, 0.0013 at lag 18, and 0.0022 at lag 24, so some autocorrelation remains, mainly around lags 11 and 12, which suggests trying a seasonal term next.
- On the 24-month forecasts, the MASE was 1.2564 for ARIMA and 1.9529 for Prophet, so ARIMA was more accurate, but both are above 1 because a 24-month-ahead forecast is being compared with one-month-ahead naive errors.
- In the expanding-window backtest, ARIMA's one-month-ahead MAE was 0.00140 against 0.00283 for the naive forecast, so once both forecast the same distance ahead, ARIMA's errors are about half the size.
