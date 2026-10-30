# Core Modules

Core modules are always loaded and can't be removed. Each has its own page.

| Module | Tab | In | Out | Summary |
|---|---|---|---|---|
| [[Input Data]] | Input/Output | 0 | 1 | Load a CSV or Excel file, or the sample data |
| [[Output Data]] | Input/Output | 1 | 0 | Save a table as CSV or Excel |
| [[Join]] | Clean | 2 | 1 | Combine two tables on shared key columns |
| [[Split]] | Clean | 1 | 2 | Split a table by rows (share, count, condition) or by fields |
| [[Filter]] | Clean | 1 | 1 | Keep rows matching a condition; keep, drop and rename fields |
| [[Select]] | Clean | 1 | 1 | Keep only the chosen columns, in the order chosen |
| [[Sort]] | Clean | 1 | 1 | Sort rows by one or more fields |
| [[Convert]] | Clean | 1 | 1 | Turn text fields into ordered codes or numbers |
| [[Gen]] | Clean | 1 | 1 | Make new fields with one line of Python each |
| [[OLS]] | Base Reg. | 1 | 2 | Ordinary least squares regression |
| [[Auto OLS]] | Base Reg. | 1 | 2 | OLS that picks the controls by adjusted R squared |
| [[Logit]] | Base Reg. | 1 | 2 | Logistic regression for a 0/1 outcome |
| [[Probit]] | Base Reg. | 1 | 2 | Probit regression for a 0/1 outcome |
| [[Durbin-Watson]] | Time Series | 1 | 1 | Test residuals for autocorrelation, per series and pooled for panels |
| [[Forecast]] | Time Series | 2 | 1 | Apply a fitted model to new data, and score it |
| [[ARIMAX]] | Time Series | 1 | 2 | Regression with ARIMA(p, d, q) errors |
| [[Auto ARIMAX]] | Time Series | 1 | 3 | Search ARIMA orders by AIC or BIC |
| [ACF/PACF](ACF-PACF) | Time Series | 1 | 1 | Correlogram for choosing ARIMA orders |
| [[ADF]] | Time Series | 1 | 1 | ADF and KPSS stationarity tests, with the d to use |
| [[Fixed Effects]] | Cross Sect. | 1 | 2 | Panel regression with entity (and time) fixed effects |
| [[Random Effects]] | Cross Sect. | 1 | 2 | Panel regression with random entity effects |
| [[Hausman]] | Cross Sect. | 2 | 1 | Choose between fixed and random effects |
| [[Scatter]] | Graph | 1 | 0 | Scatter plot with a Breusch-Pagan note |
| [[Bar Chart]] | Graph | 1 | 0 | Mean, sum, median or count of a value by category |
| [[Line Chart]] | Graph | 1 | 0 | Up to six numeric fields as lines against another, e.g. over time |

## Common workflows

Most of these have a ready-made version in [[Sample Workflows]]. The first uses [Reg Table](Tables#reg-table) from the Tables add-on.

**Clean, model, save**

```
Input Data ──► Convert ──► Gen ──► OLS ──Out 1──► Reg Table   (Export to Excel)
```

**Train and test**

```
Input Data ──► Split ──Out 1──► OLS ──Out 1──► Forecast In 1
                     └─Out 2─────────────────► Forecast In 2
```

**Time series**

```
Input Data ──► ADF                (choose d)
           ├─► ACF/PACF           (choose p and q)
           └─► ARIMAX ──Out 1──► Forecast  ◄── future periods
```

**Panel data**

```
Input Data ──► Fixed Effects ──Out 1──► Hausman In 1
           └─► Random Effects ─Out 1──► Hausman In 2
```
