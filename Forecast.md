# Forecast

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 2 · **Outputs:** 1

Applies a fitted model's coefficients to new data.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Coefficients *(model port)* | Out 1 of [[OLS]], [[Auto OLS]], [[Logit]], [[Probit]], [[Count]], [[Tobit]], [[Quantile Reg]], [[ARIMAX]], [[Auto ARIMAX]], [[Fixed Effects]], [[Random Effects]], or [Ologit / Oprobit](Ordered) from the Ordered add-on. A coefficient table that was saved and loaded again works too, except for ARIMAX |
| In 2 | New data | A table with the fields the model was fitted on, other than Y. For ARIMAX, one row per future period. If it has Y too, the forecasts are scored against it |
| Out 1 | Forecast | The new data plus the forecast columns below, and `error` if Y is in the new data |

## Settings

| Setting | Options | Default |
|---|---|---|
| Model | Auto-detect / Linear (OLS) / Logit / Probit / Ordered logit / Ordered probit / ARIMAX / Count (Poisson or negative binomial) / Tobit / Quantile regression (click to step) | Auto-detect |
| Interval | 80% / 90% / 95% / 99% (click to step): the width of the prediction intervals | 95% |

Forecast works out which kind of model made the coefficients by itself, and the panel says which. Use **Model** to choose by hand.

## What comes out

| Model | Columns added |
|---|---|
| Linear (OLS, Auto OLS, panel models) | `forecast`, `lower`, `upper` |
| Count | The expected count, allowing for exposure and excess zeros |
| Tobit | The expected observed value given its limits, and `xb`, the latent value |
| Quantile Reg | The chosen quantile of Y (the first one typed in the module) |
| Logit, Probit | `probability` (that Y is 1), `predicted` (0/1) |
| Ologit, Oprobit | `prob_1`, `prob_2`, ... and `predicted` (the most likely category) |
| ARIMAX | `forecast`, `lower`, `upper` for each future period |

## Scoring against actual values

If the new data also has the Y field, such as data held back with [[Split]], each row gets an `error` (actual minus forecast) and the panel gives the **RMSE** and **mean absolute error**, or the **share predicted correctly** for logit, probit and ordered models.

## ARIMAX forecasts

- The new data is one row per future period, with the X and C values for each and the time field to put them in order.
- The forecasts carry on from the end of the series the model was fitted on, with intervals that widen further ahead.
- A plain ARIMA model (no X or C) only needs the future times.
- ARIMAX's Out 1 must be **connected directly**: a saved and reloaded table no longer holds the series.

Sample workflow 06 in [[Sample Workflows]] fits on 1995 to 2019 and forecasts 2020 to 2024.

## Notes

- Text fields in the new data must hold categories the model saw. Rows with missing values, or an unseen category, get no forecast.
- A saved and reloaded coefficient table works for every model except ARIMAX.
- Panel models predict for an average entity.
- [[GARCH]] models aren't taken: GARCH's own Out 3 forecasts volatility. [[VAR]] and [[VECM]] give their impulse responses instead.

## See also

[[Split]] · [[OLS]] · [[ARIMAX]] · [[Count]] · [[Tobit]] · [[Quantile Reg]]
