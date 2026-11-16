# Sample Workflows

Coefflow comes with ten ready-made workflows in the **`sample_workflows`** folder. They all use the built-in sample data (20 UK regions, 1995 to 2024) and are numbered in the order to try them: each one adds new modules and ideas to the ones before.

## Using them

1. **File > Open** (Ctrl+O) and choose one from the `sample_workflows` folder.
2. Click **Run**.
3. Click any module to see its settings and results.

Every Output Data module saves to the `output` folder next to `sample_workflows`, which is made the first time one runs.

They can also be run without the window, e.g. `python main.py run sample_workflows/01_first_regression.confw` (see [[Command Line]]).

Change anything you like: to keep your version, use **File > Save As** so the original stays as it was.

## The workflows

| # | Workflow | What it shows | Modules |
|---|---|---|---|
| 01 | First regression | Unemployment on GDP growth with controls; the coefficients are saved and the residuals plotted against the fitted values. The same workflow as [[Building Your First Workflow]] | [[Input Data]], [[OLS]], [[Output Data]], [[Scatter]] |
| 02 | Cleaning and charts | Dropping and renaming fields, sorting, making logs and growth rates within each region, filtering years, keeping a set of fields, turning region names into codes, then charting house prices against wages by region | [[Sort]], [[Gen]], [[Filter]], [[Select]], [[Convert]], [[Bar Chart]] |
| 03 | Robust and Auto OLS | Wages with region dummies and errors clustered by region; unemployment with a lag of GDP growth and robust errors; Auto OLS choosing the controls for house prices | [[OLS]] (clustered, robust, text fields as dummies), [[Auto OLS]] |
| 04 | Logit, probit and holdout | Whether a region has high unemployment, by logit and probit, then a logit fitted on a random 80% of rows and scored on the other 20% | [[Logit]], [[Probit]], [[Split]] (shuffled share), [[Forecast]] |
| 05 | Time series diagnostics | London on its own: ADF and KPSS tests, ACF/PACF of unemployment in levels and differences, and a Durbin-Watson test on an OLS | [[Filter]], [[ADF]], [ACF/PACF](ACF-PACF), [[Durbin-Watson]] |
| 06 | ARIMAX forecasting | ARIMAX and Auto ARIMAX fitted on 1995 to 2019 and forecast for 2020 to 2024 with 90% intervals, scored against what happened | [[Split]] (condition), [[ARIMAX]], [[Auto ARIMAX]], [[Forecast]] |
| 07 | Fixed and random effects | House prices across the regions by fixed and random effects, the Hausman test between them, a two-way fixed effects model with clustered errors, and each region's effect charted | [[Fixed Effects]], [[Random Effects]], [[Hausman]] |
| 08 | Full project pipeline | A 1995 baseline table joined back onto every year, new fields from it, a train/test split by year, OLS and two-way fixed effects, and out-of-sample forecasts exported to Excel | [[Join]], and every step above together |
| 09 | Reshape and diagnostics | Dates split into parts, regional averages, a table spread wide and stacked long again, then an OLS checked with every diagnostic test and a joint test of its coefficients | [[Dates]], [[Group By]], [[Pivot]], [[Diagnostics]], [[Wald Test]] |
| 10 | Time series and panel GMM | A VAR with Granger causality, a cointegration test, trend and cycle by filter, a dynamic panel by GMM, quantile regression, and a bootstrap of an OLS with a forecast | [[VAR]], [[Cointegration]], [[TS Filter]], [[Dynamic Panel]], [[Quantile Reg]], [[Bootstrap]] |

## Learning path

| If you want to learn... | Open |
|---|---|
| The basics | 01, then [[Building Your First Workflow]] to build it yourself |
| Preparing data | 02 |
| Standard errors and choosing controls | 03 |
| 0/1 outcomes and testing a model out of sample | 04 |
| Time series | 05, then 06 |
| Panel data | 07 |
| How a whole project fits together | 08 |
| Reshaping data and checking a regression | 09 |
| Several time series, dynamic panels and bootstrapping | 10 |
