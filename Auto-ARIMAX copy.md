# Auto ARIMAX

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 3

Searches for the best ARIMA orders instead of you choosing them, then fits that model exactly as [[ARIMAX]] would.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table: numeric Y, X and C columns, a time column (T), and a group column (G) if it holds several series |
| Out 1 | Coefficients | The best model's terms, as ARIMAX's Out 1, so it can go straight into [[Forecast]] |
| Out 2 | Fitted data | One row per period with the time, actual, fitted and residual values of the best model |
| Out 3 | Search | One row per model tried with p, d, q, AIC, BIC and whether it converged, best first |

## Settings

| Setting | Options | Default |
|---|---|---|
| Max AR order (p) | 0 to 4 | 3 |
| Differencing (d) | Auto / 0 / 1 / 2 | Auto |
| Max MA order (q) | 0 to 4 | 3 |
| Pick by | AIC / BIC | AIC |
| Roles, Lags, Lag 0, Constant, Next series | As in [[ARIMAX]] | |

## How it works

1. **d:** fixed, or with **Auto**, Y is differenced until an ADF test says it is stationary (p < 0.05).
2. Every p from 0 to Max p and every q from 0 to Max q is fitted, all with the same d (AIC and BIC can't compare models with different d).
3. The model with the lowest AIC, or BIC, wins. BIC favours smaller models.

With the defaults that is 16 models.

## Notes

- Look at Out 3 to see how close the runners-up were. If several are nearly tied, the smaller one is often the safer choice.
- Check the best model's residuals (Out 2) with [ACF/PACF](ACF-PACF).

## See also

[[ARIMAX]] · [[ADF]] · [[Forecast]]
