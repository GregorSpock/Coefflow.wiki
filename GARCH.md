# GARCH

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 3

Models volatility that comes in clusters, as in financial returns: calm and turbulent spells. Give Y, usually returns in percent (100 times the change in log prices), the time field (T), and optionally X fields for the mean.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table with a numeric Y, usually returns or growth rates in percent (e.g. 100 times the change in log prices), optionally X fields for the mean, a time field (T), and a group field (G) for several series |
| Out 1 | Coefficients *(model port)* | The mean equation's terms, then omega (the constant in the variance), alpha (ARCH: how much last period's shock moves the variance), gamma (GJR or EGARCH: the extra effect of bad news), beta (GARCH: how long volatility lasts) and nu (Student t degrees of freedom), with robust std_error, z_stat, p_value and stars |
| Out 2 | Fitted data | One row per period with the time, actual, mean, residual, volatility (the conditional standard deviation) and std_residual |
| Out 3 | Volatility forecast | One row per period ahead with the expected variance and volatility |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one): usually returns in percent: 100 times the change in log prices<br>**X** (any): optional fields for the mean<br>**T** (one): the time field<br>**G** (one): the field naming each series | none |
| Model | GARCH / GJR-GARCH / EGARCH (click to step) | GARCH |
| Mean | Constant / Zero / AR(1) (click to step) | Constant |
| Errors | Normal / Student t (click to step) | Normal |
| ARCH order (alpha) | 1, 2, 3 | 1 |
| GARCH order (beta) | 0, 1, 2, 3 | 1 |
| Forecast periods | 5, 10, 20, 50 | 10 |
| Next series | With G, step through the series to fit | the first series |
| View | Table / Chart | Table |

See [[Using a Module]] for how roles work.

## How it works

GARCH lets this period's variance depend on last period's shock (alpha) and last period's variance (beta). GJR-GARCH adds an extra effect of bad news (gamma), and EGARCH models the log variance so bad news can raise volatility more than good news. Mean chooses a constant, zero or an AR(1) mean, and Errors normal or Student t (fat tails). Standard errors are robust (Bollerslev-Wooldridge).

Persistence (alpha + beta) near 1 means shocks to volatility last a long time; the panel gives the half-life. Out 2 has each period's volatility and standardised residual, which should show no ARCH effects left, and Out 3 forecasts volatility. View: Chart draws the volatility against the size of the residuals.

## Reading the results

| Result | Meaning |
|---|---|
| alpha | How much last period's shock moves the variance |
| beta | How long volatility lasts |
| gamma | GJR and EGARCH: the extra effect of bad news |
| Persistence (alpha + beta) | Near 1 means shocks to volatility last a long time. The panel gives the half-life |
| nu | Student t errors: the degrees of freedom. Low values mean fat tails |
| `volatility`, `std_residual` (Out 2) | Each period's conditional standard deviation, and the residual divided by it, which should show no ARCH effects left |

## Example

```
Input Data ──► Gen (ret = 100 * diff(log(price))) ──► GARCH ──Out 3──► Line Chart
```

## Notes

- Standard errors are robust (Bollerslev-Wooldridge).
- [[Forecast]] does not take a GARCH model: its volatility forecast is Out 3.
- Test for ARCH effects first with the ARCH-LM test in [[Diagnostics]].

## See also

[[ARIMAX]] · [[Diagnostics]] · [[Wald Test]]
