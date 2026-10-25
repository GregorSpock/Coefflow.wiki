# Econometryx Wiki

Econometryx is a visual workflow tool for econometrics: you drop modules onto a canvas, wire their inputs and outputs together, and run the workflow to clean data, fit models and make tables and charts.

This wiki documents every module that comes from an **add-on pack**: the optional bundles of extra modules you load from **Settings > Add-ons**. Core modules (Input Data, OLS, Forecast, ...) are always loaded and are described by the **?** on each module in the app.

## Start here

- **[[Add-ons]]**: what a pack is, how to load and remove one, and the full list of add-on modules.
- **[[Using a Module]]**: the parts every module page refers to (ports, roles, the Set box, Show buttons).
- **[[Writing an Add-on]]**: how to build your own pack.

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
