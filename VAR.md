# VAR

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 4

A vector autoregression: two or more time series that move together, each explained by its own past and the others' past. Give the Y fields (ideally stationary, such as growth rates), the time field (T), and optionally exogenous X fields and a group field (G) to fit one series at a time. Lags fixes the lag order or picks it by AIC, BIC or HQ up to the number set.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table: two or more numeric Y fields that move together (ideally stationary, e.g. growth rates), optionally exogenous X fields, a time field (T), and a group field (G) if it holds several series |
| Out 1 | Coefficients *(model port)* | One row per equation and term with equation, role, variable (e.g. L1.inflation for last period's inflation), coefficient, std_error, t_stat, p_value and stars |
| Out 2 | Impulse responses | One row per horizon, shock and response with the response, its standard error and a 95% band (lower, upper). Orthogonal shocks are one standard deviation, in the order the Y fields were chosen |
| Out 3 | Variance decomposition | One row per horizon and response, with the share of its forecast error variance due to each shock |
| Out 4 | Tests | Granger causality between each pair of Y fields, the lag order criteria for each lag, stability, and the Portmanteau and normality tests of the residuals, each with a plain-words result |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (any): two or more series that move together, ideally stationary<br>**X** (any): optional exogenous fields<br>**T** (one): the time field<br>**G** (one): the field naming each series | none |
| Lags | Fixed / AIC / BIC / HQ (click to step) | Fixed |
| Trend | Constant / Constant + trend / None (click to step) | Constant |
| Shocks | Orthogonal / Unit (click to step) | Orthogonal |
| Lag order (most tried) | 1, 2, 3, 4, 5, 6, 7, 8 | 2 |
| Horizon | 4, 8, 10, 12, 20, 24 | 10 |
| Next series | With G, step through the series to fit | the first series |
| View | Table / Chart | Table |
| Shock | Which Y's shock the chart draws the responses to (click to step) | the first Y |

See [[Using a Module]] for how roles work.

## How it works

Out 2 traces how a shock to each Y feeds through all of them over the horizon, with 95% bands; View: Chart draws the responses to one shock, and Shock chooses which. Orthogonal shocks are one standard deviation, and depend on the order the Y fields were chosen in: earlier fields can move later ones in the same period, not the other way round. Out 3 splits each Y's forecast error into the shares due to each shock.

Out 4 has Granger causality tests (does the past of one field help predict another?), the lag order criteria, a stability check (shocks must die out) and residual tests.

## Reading the results

| Result | Meaning |
|---|---|
| `L1.inflation` | Last period's inflation; `L2.` is two periods back |
| Impulse responses (Out 2) | How a shock to one Y feeds through all of them over the horizon, with 95% bands. A band that includes zero means no clear response |
| Variance decomposition (Out 3) | The share of each Y's forecast error due to each shock |
| Granger causality (Out 4) | A small p value means the past of one field helps predict another |
| Stability (Out 4) | Shocks must die out. If the VAR is not stable, difference the data or use a [[VECM]] |

## Example

```
Input Data ──► Filter (one region) ──► VAR ──Out 1──► Wald Test
```

Sample workflow 10 in [[Sample Workflows]] fits one.

## Notes

- Orthogonal shocks depend on the **order the Y fields were chosen in**: earlier fields can move later ones in the same period, not the other way round.
- Check each Y is stationary with [[ADF]] first. Trending fields that share a long-run relation belong in a [[VECM]].
- In [[Wald Test]], a VAR coefficient is named with its equation first, e.g. `gdp: L1.inflation`.

## See also

[[VECM]] · [[Cointegration]] · [[ADF]] · [[ARIMAX]] · [[Wald Test]]
