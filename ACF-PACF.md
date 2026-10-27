# ACF/PACF

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 1

Charts how a time series is correlated with its own past, to help choose ARIMA orders and to check residuals.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table: a numeric column to study (Y), a time column (T), and a group column (G) if it holds several series |
| Out 1 | Correlations | One row per lag with `acf`, `pacf`, the significance bound and the Ljung-Box p value up to that lag |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (the field to study), **T** (time), **G** (series) | none |
| Lags | 12 / 24 / 36 / 48 (click to step) | 24 |
| Differencing (d) | 0 / 1 / 2: difference the series before charting | 0 |
| Next series | With G, step through the series | The first series |

## Reading the chart

- **ACF** (autocorrelation): the correlation between the series and itself a number of periods back.
- **PACF** (partial autocorrelation): the same, leaving out what the shorter lags already explain.
- Bars beyond the dashed lines (±1.96 standard errors) are significant at the 5% level.
- **Ljung-Box p** (Out 1): below 0.05 means the autocorrelations up to that lag aren't all zero.

| Pattern | Suggests |
|---|---|
| PACF cuts off after k lags, ACF dies away | AR order p = k |
| ACF cuts off after k lags, PACF dies away | MA order q = k |
| ACF dies away slowly (still above 0.5 after 6 lags) | The series needs differencing: raise d and look again |
| No significant bars | No autocorrelation left, e.g. in a good model's residuals |

The panel adds a hint on the orders these patterns suggest.

## Example

Check a model's residuals: connect Out 2 of [[ARIMAX]] or [[OLS]], choose `residual` as Y and the time field as T.

## See also

[[ADF]] · [[ARIMAX]] · [[Auto ARIMAX]] · Sample workflow 05 in [[Sample Workflows]]
