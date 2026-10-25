# Durbin-Watson

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 1

Tests the residuals of a regression for first-order autocorrelation.

> **Status:** Durbin-Watson is a placeholder in the current version: it has no settings and no run step yet, so running a workflow with it gives *This module has no run function yet*. Until it is finished, use [ACF/PACF](ACF-PACF) on the `residual` column of OLS's Out 2: its lag 1 ACF and Ljung-Box p values answer the same question.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Fitted data | A table with a `residual` column in time order, e.g. Out 2 of [[OLS]] |
| Out 1 | Test | The Durbin-Watson statistic |

## Settings

None.

## Reading the result

| Statistic | Suggests |
|---|---|
| Near 2 | No autocorrelation |
| Well below 2 (towards 0) | Positive autocorrelation |
| Well above 2 (towards 4) | Negative autocorrelation |

The statistic is roughly 2 x (1 - r), where r is the correlation between each residual and the one before it.

## Notes

- The residuals must be in time order: [[Sort]] by time before the regression.
- With panel data, test each entity's series separately, or use [[Fixed Effects]] with clustered errors.

## See also

[ACF/PACF](ACF-PACF) · [[ARIMAX]] · [[OLS]]
