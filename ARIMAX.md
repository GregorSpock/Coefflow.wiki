# ARIMAX

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 2

A regression with ARIMA(p, d, q) errors for time series data, with seasonal (SARIMA) terms if a season length is set. With no X or C it is a plain ARIMA model.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table: numeric Y, X and C columns, a time column (T), and a group column (G) if it holds several series |
| Out 1 | Coefficients | One row per term with role, variable, lag, coefficient, std_error, z_stat, p_value and stars |
| Out 2 | Fitted data | One row per period with the time, actual, fitted and residual values |

## Settings

| Setting | Options | Default |
|---|---|---|
| AR order (p) | 0 to 4 | 1 |
| Differencing (d) | 0 to 2 | 0 |
| MA order (q) | 0 to 4 | 0 |
| Season length (s) | 0, 2, 4, 7, 12, 24, 52: the number of periods in a season, 0 for none | 0 |
| Seasonal AR (P), diff. (D), MA (Q) | With a season set: P 0 to 2, D 0 to 1, Q 0 to 2 | 0 |
| Roles | **Y** (one), **X** (any), **C** (any), **T** (time), **G** (series) | none |
| Lag (per X and C) | Click to raise the highest lag, L0 to L4, then back to 0 | 0 |
| Lag 0 | On / Off: whether each X and C enters at its current value as well as its lags | On |
| Constant | On / Off: the constant, or the drift when d is 1 | On |
| Next series | With G, step through the series to fit | The first series |

## The model

- **p (AR):** how many past values of the errors' own series enter.
- **d:** how many times Y is differenced before fitting. Use the d the [[ADF]] module suggests.
- **q (MA):** how many past shocks enter.
- **Lags:** an X with lag 2 and Lag 0 on enters as `x`, `x (t-1)` and `x (t-2)`. With Lag 0 off it starts at `(t-1)`, so a field needs at least L1.
- **Season (s, P, D, Q):** with s set, e.g. 4 for quarterly or 12 for monthly data, the seasonal AR, differencing and MA orders act at lags s, 2s and so on. SARIMA(0, 1, 1)(0, 1, 1)[12], the "airline model", is a good start for monthly data with a trend and a season.
- **Constant / drift:** with d = 0 a constant, with d = 1 a drift (a steady trend in Y); with d = 2 there is none.

## Choosing orders

Look at [ACF/PACF](ACF-PACF) first: a PACF cutting off after k lags suggests p = k, an ACF cutting off after k lags suggests q = k. Or let [[Auto ARIMAX]] search for you.

## Notes

- Rows are put in order by T.
- With G, one series is fitted at a time: the one **Next series** has chosen, shown in the panel.
- Out 1 goes into [[Forecast]], connected directly, for forecasts that carry on from the end of the series. Seasonal models carry on too.
- Check the residuals in Out 2 with [ACF/PACF](ACF-PACF): no significant bars means the model has caught the autocorrelation.

## See also

[[Auto ARIMAX]] · [ACF/PACF](ACF-PACF) · [[ADF]] · [[Forecast]] · [[VAR]] · [[GARCH]] · [[TS Filter]] · Sample workflow 06 in [[Sample Workflows]]
