# Core Modules

Core modules are always loaded and can't be removed. Each has its own page. There are 45 of them.

| Module | Tab | In | Out | Summary |
|---|---|---|---|---|
| [[Input Data]] | Input/Output | 0 | 1 | Load a table from a file of almost any kind, or the sample data |
| [[Output Data]] | Input/Output | 1 | 0 | Save a table as CSV, Excel, Stata, Parquet, JSON or LaTeX |
| [[Database]] | Input/Output | 0 | 1 | Run a SQL query against a SQLite file or a database server |
| [[Online Data]] | Input/Output | 0 | 1 | Download series from FRED, the World Bank, the OECD or DBnomics |
| [[Join]] | Clean | 2 | 1 | Combine two tables on shared key columns |
| [[Split]] | Clean | 1 | 2 | Split a table by rows (share, count, condition) or by fields |
| [[Filter]] | Clean | 1 | 1 | Keep, drop and rename fields |
| [[Select]] | Clean | 1 | 1 | Keep only the chosen columns, in the order chosen |
| [[Sort]] | Clean | 1 | 1 | Sort rows by one or more fields |
| [[Convert]] | Clean | 1 | 1 | Turn text fields into ordered codes or numbers |
| [[Gen]] | Clean | 1 | 1 | Make new fields with one line of Python each |
| [[Group By]] | Clean | 1 | 1 | Summarise rows in groups, or add group statistics to every row |
| [[Pivot]] | Clean | 1 | 1 | Reshape between long and wide form |
| [[Concat]] | Clean | 1+ | 1 | Stack any number of tables on top of each other |
| [[Missing Values]] | Clean | 1 | 1 | Drop, fill or interpolate missing values, field by field |
| [[Dates]] | Clean | 1 | 1 | Read dates, split them into parts, and make gaps and trends |
| [[OLS]] | Base Reg. | 1 | 2 | Ordinary least squares, with robust, clustered or HAC errors |
| [[Auto OLS]] | Base Reg. | 1 | 2 | OLS that picks the controls by adjusted R squared |
| [[Logit]] | Base Reg. | 1 | 2 | Logistic regression for a 0/1 outcome |
| [[Probit]] | Base Reg. | 1 | 2 | Probit regression for a 0/1 outcome |
| [[Count]] | More Reg. | 1 | 2 | Poisson, negative binomial and zero-inflated models for counts |
| [[Tobit]] | More Reg. | 1 | 2 | Regression for a Y censored at a limit |
| [[Heckman]] | More Reg. | 1 | 2 | Sample selection model, two-step or maximum likelihood |
| [[Quantile Reg]] | More Reg. | 1 | 3 | Regression at the median or any other quantile |
| [[Durbin-Watson]] | Time Series | 1 | 1 | Test residuals for autocorrelation, per series and pooled for panels |
| [[Forecast]] | Time Series | 2 | 1 | Apply a fitted model to new data, and score it |
| [[ARIMAX]] | Time Series | 1 | 2 | Regression with ARIMA or seasonal SARIMA errors |
| [[Auto ARIMAX]] | Time Series | 1 | 3 | Search ARIMA orders by AIC or BIC |
| [ACF/PACF](ACF-PACF) | Time Series | 1 | 1 | Correlogram for choosing ARIMA orders |
| [[ADF]] | Time Series | 1 | 1 | ADF and KPSS stationarity tests, with the d to use |
| [[VAR]] | Time Series | 1 | 4 | Vector autoregression with impulse responses and Granger causality |
| [[VECM]] | Time Series | 1 | 4 | Vector error correction model for cointegrated series |
| [[Cointegration]] | Time Series | 1 | 2 | Johansen and Engle-Granger tests for long-run relations |
| [[GARCH]] | Time Series | 1 | 3 | GARCH, GJR-GARCH and EGARCH models of volatility |
| [[TS Filter]] | Time Series | 1 | 1 | Trend and cycle (HP, Baxter-King, Christiano-Fitzgerald, Hamilton) and STL seasonal adjustment |
| [[Fixed Effects]] | Cross Sect. | 1 | 2 | Panel regression with entity (and time) fixed effects |
| [[Random Effects]] | Cross Sect. | 1 | 2 | Panel regression with random entity effects |
| [[Hausman]] | Cross Sect. | 2 | 1 | Choose between fixed and random effects |
| [[Dynamic Panel]] | Cross Sect. | 1 | 2 | Arellano-Bond and Blundell-Bond GMM with a lagged Y |
| [[Diagnostics]] | Tests | 2 | 3 | Every standard test of a fitted OLS, with VIF and influence |
| [[Wald Test]] | Tests | 2 | 1 | Test restrictions on a model's coefficients, or an LR test |
| [[Bootstrap]] | Tests | 2 | 2 | Bootstrap or permutation standard errors, intervals and p values |
| [[Scatter]] | Graph | 1 | 0 | Scatter plot with a Breusch-Pagan note |
| [[Bar Chart]] | Graph | 1 | 0 | Mean, sum, median or count of a value by category |
| [[Line Chart]] | Graph | 1 | 0 | Up to six numeric fields as lines against another, e.g. over time |

**1+** means the module grows a new input each time you connect one.

## Common workflows

Most of these have a ready-made version in [[Sample Workflows]]. The first uses [Reg Table](Tables#reg-table) from the Tables add-on.

**Clean, model, save**

```
Input Data ──► Convert ──► Gen ──► OLS ──Out 1──► Reg Table   (Export to Excel or LaTeX)
```

**Model, then check it**

```
Input Data ──► OLS ──Out 1──► Diagnostics In 1
                   ├─Out 2──► Diagnostics In 2
                   └─Out 1──► Wald Test
```

**Train and test**

```
Input Data ──► Split ──Out 1──► OLS ──Out 1──► Forecast In 1
                     └─Out 2─────────────────► Forecast In 2
```

**Reshape and summarise**

```
Input Data ──► Dates ──► Missing Values ──► Group By ──► Pivot ──► Output Data
```

**One time series**

```
Input Data ──► ADF                (choose d)
           ├─► ACF/PACF           (choose p and q)
           └─► ARIMAX ──Out 1──► Forecast  ◄── future periods
```

**Several time series**

```
Online Data ──► Cointegration     (is there a long-run relation?)
            ├─► VAR               (no: on stationary series)
            └─► VECM              (yes: on the levels)
```

**Panel data**

```
Input Data ──► Fixed Effects ──Out 1──► Hausman In 1
           ├─► Random Effects ─Out 1──► Hausman In 2
           └─► Dynamic Panel            (when last period's Y is a regressor)
```
