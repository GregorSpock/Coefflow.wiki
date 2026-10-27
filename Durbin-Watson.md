# Durbin-Watson

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 1

Tests the residuals of a regression for first-order autocorrelation: whether each residual is related to the one before it. Works on a single time series or on panel data.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Fitted data | A table with a residual column (R), such as Out 2 of [[OLS]], [[Fixed Effects]] or [[ARIMAX]], with a time column (T) if the rows aren't in time order and a group column (G) for panel data |
| Out 1 | Test | One row per series with `series`, `observations`, `durbin_watson`, `rho` (the autocorrelation it implies), `z_stat` and `p_value`. With G, a pooled row for the whole panel, `All (pooled)`, comes first |

## Settings

| Setting | Options | Default |
|---|---|---|
| R (numeric fields) | The residual column | A field called `residual`, if there is one |
| T | The time column, to put the rows in order | none: the rows are used in their current order |
| G | The column naming each entity or series | none: the whole table is one series |

Each role belongs to one field; choosing a new one replaces the old. Click a chosen role again to clear it.

## Reading the result

The statistic d runs from 0 to 4. The panel gives d, the implied rho, the p value and N for the first row of Out 1, with a plain-English verdict in its note.

| d | p value | Means |
|---|---|---|
| Near 2 | 0.05 or above | No evidence of autocorrelation |
| Well below 2 (towards 0) | Below 0.05 | **Positive** autocorrelation, common in time series. The standard errors are too small: cluster them, add lags, or model the errors with [[ARIMAX]] |
| Well above 2 (towards 4) | Below 0.05 | **Negative** autocorrelation, which often means a field has been differenced too many times |

## How it works

- d is the sum of squared changes between neighbouring residuals over the sum of squared residuals.
- rho is about 1 - d/2.
- The p value is a large-sample approximation: rho x √(number of neighbouring pairs) is roughly standard normal when there is no autocorrelation. The exact p value depends on the regressors, so treat a borderline result with care.

## Panel data

Choose the entity as **G**. Each entity is tested on its own, and the first row pools them all into one statistic for the whole panel (Bhargava, Franzini and Narendranathan, 1982), never comparing one entity's last residual with the next one's first. Judge the model by the pooled row.

## Example

With the sample data:

```
Input Data ──► Fixed Effects ──Out 2──► Durbin-Watson   (R = residual, T = year, G = region)
```

Sample workflow 05 in [[Sample Workflows]] tests an OLS on London's series.

## Notes

- The test is **not valid when a lag of Y is among the regressors**, which pulls d towards 2. For ARIMAX models with AR terms, use the Ljung-Box p values from [ACF/PACF](ACF-PACF) on the residuals instead.
- With T chosen, rows with no time value are dropped, and a time that repeats is an error unless G separates the series.
- Blank residuals are skipped, so the values either side of each are treated as neighbours; the note says how many.
- A series needs at least 3 residuals; shorter ones are left out.

## See also

[ACF/PACF](ACF-PACF) · [[ARIMAX]] · [[OLS]] · [[Fixed Effects]]
