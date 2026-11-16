# Coefflow Wiki

Coefflow is a visual workflow tool for econometrics: you drop modules onto a canvas, wire their inputs and outputs together, and run the workflow to clean data, fit models and make tables and charts, without writing code.

This wiki documents version **0.3.1**: the **core modules** that are always loaded, and the modules from **add-on packs**, the optional bundles you load from **Settings > Add-ons**.

## Start here

- **[[Installing Coefflow]]**: download, install, update and start the app.
- **[[Building Your First Workflow]]**: new to Coefflow? A ten-minute, step-by-step guide from an empty canvas to a saved regression.
- **[[Sample Workflows]]**: ten ready-made workflows to open, run and learn from.
- **[[Using a Module]]**: the canvas, running, ports, roles, viewing data and everything else module pages refer to.
- **[[Core Modules]]**: every built-in module, with a page each, and common workflows.
- **[[Add-ons]]**: what a pack is, how to load and remove one, and the full list of add-on modules.
- **[[Command Line]]**: run a saved workflow from a terminal, a script or a scheduler, without the window.
- **[[Writing an Add-on]]**: how to build your own pack.
- **[[Whats New]]**: what changed in each version.
- **[[Reporting Bugs]]**: found a problem? How to report it on the Issues tab.

## Core modules

| Tab | Modules |
|---|---|
| Input/Output | [[Input Data]], [[Output Data]], [[Database]], [[Online Data]] |
| Clean | [[Join]], [[Split]], [[Filter]], [[Select]], [[Sort]], [[Convert]], [[Gen]], [[Group By]], [[Pivot]], [[Concat]], [[Missing Values]], [[Dates]] |
| Base Reg. | [[OLS]], [[Auto OLS]], [[Logit]], [[Probit]] |
| More Reg. | [[Count]], [[Tobit]], [[Heckman]], [[Quantile Reg]] |
| Time Series | [[Durbin-Watson]], [[Forecast]], [[ARIMAX]], [[Auto ARIMAX]], [ACF/PACF](ACF-PACF), [[ADF]], [[VAR]], [[VECM]], [[Cointegration]], [[GARCH]], [[TS Filter]] |
| Cross Sect. | [[Fixed Effects]], [[Random Effects]], [[Hausman]], [[Dynamic Panel]] |
| Tests | [[Diagnostics]], [[Wald Test]], [[Bootstrap]] |
| Graph | [[Scatter]], [[Bar Chart]], [[Line Chart]] |

## Add-on packs

| Pack | Toolbar tab(s) | Modules | What it adds |
|---|---|---|---|
| [[Causal]] | Causal | IV 2SLS, RDD, DiD | Research designs for causal effects |
| [[Descriptives]] | Describe | Summary Stats, Pearson | Quick descriptions of a table |
| [[Distributions]] | Continuous, Discrete | 15 distributions | Probabilities, quantiles, tables and random samples |
| [[Graphs Plus]] | Graph | Pie Chart, Histogram, Box Plot | Extra charts |
| [[Ordered]] | Ordered | Ologit, Oprobit, Brant Test, Lipsitz Test, Ordinal Assoc | Models and tests for ordered outcomes |
| [[Psych]] | Psych | T-Test, ANOVA, RM ANOVA, Post Hoc, Rank Tests, Crosstab, Correlations, Normality, Cronbach Alpha, Scale Score, EFA, Mediation, Means Plot | The tests and scale tools psychologists use most |
| [[Tables]] | Tables | Reg Table | Journal-style regression tables exported to Excel or LaTeX |

## Finding a module by task

| I want to... | Use |
|---|---|
| Load or save data | [[Input Data]], [[Output Data]] |
| Read from a database | [[Database]] |
| Download series from FRED, the World Bank, the OECD or DBnomics | [[Online Data]] |
| Combine, stack, split or subset tables | [[Join]], [[Concat]], [[Split]], [[Filter]], [[Select]] |
| Make new variables, logs, lags or dummies | [[Gen]] |
| Summarise by group, or add group means to every row | [[Group By]] |
| Reshape between long and wide | [[Pivot]] |
| Deal with missing values | [[Missing Values]] |
| Work with dates | [[Dates]] |
| Turn text into numbers or ordered codes | [[Convert]] |
| Look through a whole table, sort it, search it and summarise it | **View data** (see [[Using a Module]]) |
| Run a linear regression | [[OLS]], or [[Auto OLS]] to pick controls |
| Check a regression's assumptions | [[Diagnostics]] |
| Test restrictions on coefficients | [[Wald Test]] |
| Get standard errors without the usual formulas | [[Bootstrap]] |
| Model a 0/1 outcome | [[Logit]], [[Probit]] |
| Model a count | [[Count]] |
| Model a Y censored at a limit | [[Tobit]] |
| Correct for sample selection | [[Heckman]] |
| Model the median or another quantile | [[Quantile Reg]] |
| Predict for new data or test a model out of sample | [[Split]] + [[Forecast]] |
| Model one time series | [[ADF]], [ACF/PACF](ACF-PACF), [[ARIMAX]], [[Auto ARIMAX]] |
| Model several time series together | [[VAR]], [[Cointegration]], [[VECM]] |
| Model volatility | [[GARCH]] |
| Split a series into trend and cycle, or remove its season | [[TS Filter]] |
| Model panel data | [[Fixed Effects]], [[Random Effects]], [[Hausman]], [[Dynamic Panel]] |
| Check residuals for autocorrelation | [[Durbin-Watson]], [ACF/PACF](ACF-PACF), [[Diagnostics]] |
| Plot one variable against another | [[Scatter]] |
| Compare a value across categories | [[Bar Chart]] |
| Plot variables over time | [[Line Chart]] |
| Describe every numeric column | [Summary Stats](Descriptives#summary-stats) |
| See how variables correlate | [Pearson](Descriptives#pearson), [Correlations](Psych#correlations), or [Ordinal Assoc](Ordered#ordinal-assoc) for an ordered Y |
| Look at a variable's distribution | [Histogram](Graphs-Plus#histogram), [Box Plot](Graphs-Plus#box-plot), [Normality](Psych#normality) |
| Show shares of a whole | [Pie Chart](Graphs-Plus#pie-chart) |
| Compare the means of groups | [T-Test](Psych#t-test), [ANOVA](Psych#anova), [Post Hoc](Psych#post-hoc), [Rank Tests](Psych#rank-tests) |
| Check and score a questionnaire scale | [Cronbach Alpha](Psych#cronbach-alpha), [Scale Score](Psych#scale-score), [EFA](Psych#efa) |
| Get a p value or critical value | [Normal](Distributions#normal), [Student t](Distributions#student-t), [Chi-Square](Distributions#chi-square), [F](Distributions#f) |
| Simulate data or a random treatment | Any distribution in **Sample** mode, e.g. [Bernoulli](Distributions#bernoulli), [Uniform](Distributions#uniform) |
| Model a 1-5 rating or other ordered outcome | [Ologit](Ordered#ologit), [Oprobit](Ordered#oprobit) |
| Deal with an endogenous X | [IV 2SLS](Causal#iv-2sls) |
| Estimate the effect of a cutoff rule | [RDD](Causal#rdd) |
| Compare treated and untreated groups over time | [DiD](Causal#did) |
| Put several regressions side by side | [Reg Table](Tables#reg-table) |
| Run a workflow on a schedule or from a script | [[Command Line]] |

## License

Coefflow is free software under the [GNU AGPLv3](https://github.com/GregorSpock/Coefflow/blob/main/LICENSE) with an [add-on exception](https://github.com/GregorSpock/Coefflow/blob/main/ADDON-EXCEPTION.md): add-on packs you write can be licensed however you like. Your workflows, data and results are yours.
