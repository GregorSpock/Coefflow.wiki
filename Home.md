# Coefflow Wiki

Coefflow is a visual workflow tool for econometrics: you drop modules onto a canvas, wire their inputs and outputs together, and run the workflow to clean data, fit models and make tables and charts, without writing code.

This wiki documents every module: the **core modules** that are always loaded, and the modules from **add-on packs**, the optional bundles you load from **Settings > Add-ons**.

## Start here

- **[[Installing Coefflow]]**: download, install, update and start the app.
- **[[Building Your First Workflow]]**: new to Coefflow? A ten-minute, step-by-step guide from an empty canvas to a saved regression.
- **[[Sample Workflows]]**: eight ready-made workflows to open, run and learn from.
- **[[Core Modules]]**: every built-in module, with a page each, and common workflows.
- **[[Add-ons]]**: what a pack is, how to load and remove one, and the full list of add-on modules.
- **[[Using a Module]]**: the parts every module page refers to (ports, roles, the Set box, Show buttons).
- **[[Writing an Add-on]]**: how to build your own pack.
- **[[Reporting Bugs]]**: found a problem? How to report it on the Issues tab.

## Core modules

| Tab | Modules |
|---|---|
| Input/Output | [[Input Data]], [[Output Data]] |
| Clean | [[Join]], [[Split]], [[Filter]], [[Select]], [[Sort]], [[Convert]], [[Gen]] |
| Base Reg. | [[OLS]], [[Auto OLS]], [[Logit]], [[Probit]] |
| Time Series | [[Durbin-Watson]], [[Forecast]], [[ARIMAX]], [[Auto ARIMAX]], [ACF/PACF](ACF-PACF), [[ADF]] |
| Cross Sect. | [[Fixed Effects]], [[Random Effects]], [[Hausman]] |
| Graph | [[Scatter]], [[Bar Chart]], [[Line Chart]] |

## Add-on packs

| Pack | Toolbar tab(s) | Modules | What it adds |
|---|---|---|---|
| [[Causal]] | Causal | IV 2SLS, RDD, DiD | Research designs for causal effects |
| [[Descriptives]] | Describe | Summary Stats, Pearson | Quick descriptions of a table |
| [[Distributions]] | Continuous, Discrete | 15 distributions | Probabilities, quantiles, tables and random samples |
| [[Graphs Plus]] | Graph | Pie Chart, Histogram, Box Plot | Extra charts |
| [[Ordered]] | Ordered | Ologit, Oprobit, Brant Test, Lipsitz Test, Ordinal Assoc | Models and tests for ordered outcomes |
| [[Tables]] | Tables | Reg Table | Journal-style regression tables exported to Excel |

## Finding a module by task

| I want to... | Use |
|---|---|
| Load or save data | [[Input Data]], [[Output Data]] |
| Combine, split or subset tables | [[Join]], [[Split]], [[Filter]], [[Select]] |
| Make new variables, logs, lags or dummies | [[Gen]] |
| Turn text into numbers or ordered codes | [[Convert]] |
| Run a linear regression | [[OLS]], or [[Auto OLS]] to pick controls |
| Model a 0/1 outcome | [[Logit]], [[Probit]] |
| Predict for new data or test a model out of sample | [[Split]] + [[Forecast]] |
| Model a time series | [[ADF]], [ACF/PACF](ACF-PACF), [[ARIMAX]], [[Auto ARIMAX]] |
| Model panel data | [[Fixed Effects]], [[Random Effects]], [[Hausman]] |
| Check residuals for autocorrelation | [[Durbin-Watson]], [ACF/PACF](ACF-PACF) |
| Plot one variable against another | [[Scatter]] |
| Compare a value across categories | [[Bar Chart]] |
| Plot variables over time | [[Line Chart]] |
| Describe every numeric column | [Summary Stats](Descriptives#summary-stats) |
| See how variables correlate | [Pearson](Descriptives#pearson), or [Ordinal Assoc](Ordered#ordinal-assoc) for an ordered Y |
| Look at a variable's distribution | [Histogram](Graphs-Plus#histogram), [Box Plot](Graphs-Plus#box-plot) |
| Show shares of a whole | [Pie Chart](Graphs-Plus#pie-chart) |
| Get a p value or critical value | [Normal](Distributions#normal), [Student t](Distributions#student-t), [Chi-Square](Distributions#chi-square), [F](Distributions#f) |
| Simulate data or a random treatment | Any distribution in **Sample** mode, e.g. [Bernoulli](Distributions#bernoulli), [Uniform](Distributions#uniform) |
| Model a 1-5 rating or other ordered outcome | [Ologit](Ordered#ologit), [Oprobit](Ordered#oprobit) |
| Check an ordered model | [Brant Test](Ordered#brant-test), [Lipsitz Test](Ordered#lipsitz-test) |
| Deal with an endogenous X | [IV 2SLS](Causal#iv-2sls) |
| Estimate the effect of a cutoff rule | [RDD](Causal#rdd) |
| Compare treated and untreated groups over time | [DiD](Causal#did) |
| Put several regressions side by side | [Reg Table](Tables#reg-table) |

## License

Coefflow is free software under the [GNU AGPLv3](https://github.com/GregorSpock/Coefflow/blob/main/LICENSE) with an [add-on exception](https://github.com/GregorSpock/Coefflow/blob/main/ADDON-EXCEPTION.md): add-on packs you write can be licensed however you like. Your workflows, data and results are yours.
