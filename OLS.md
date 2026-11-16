# OLS

**Core module** · **Toolbar tab:** Base Reg. · **Inputs:** 1 · **Outputs:** 2

Ordinary least squares regression of Y on the X and C variables. An intercept is always included.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A numeric Y, numeric or text X and C columns, and optionally a field to cluster by. Rows missing any of them are dropped |
| Out 1 | Coefficients | One row per term with role, variable, coefficient, std_error, t_stat, p_value and stars. R squared, N and the Breusch-Pagan p value are shown above |
| Out 2 | Fitted data | The rows used, plus `fitted` and `residual` columns |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (any), **C** (any) | none |
| Robust | On / Off: heteroscedasticity-robust (HC1) standard errors | Off |
| Cluster | A field to cluster the standard errors by | none |
| HAC | On / Off: Newey-West standard errors, robust to autocorrelation as well as heteroscedasticity. For time series, with the rows in time order | Off |
| HAC lags | With HAC on: how many lags apart errors can be correlated. Blank uses Newey and West's automatic number | blank |

X and C are fitted the same way; the difference is only how they're labelled, so [Reg Table](Tables#reg-table) can list or fold the controls. Text fields enter as dummies.

If some of the variables are perfectly collinear, such as a field that never changes within a region alongside `region` as dummies, the run stops and names the fields involved. Remove one of them.

## Reading the results

| Result | Meaning |
|---|---|
| Coefficient | The change in Y for a one unit rise in the term, holding the others fixed |
| Stars | One per significance level the p value is below (set in **Settings > Configure**) |
| R squared | The share of the variation in Y the model explains |
| Breusch-Pagan p | Below 0.05 suggests heteroscedasticity: switch Robust on |

Out 1 is a **model port**: it carries the fit as well as the coefficients, so it can go straight into [[Forecast]], [[Diagnostics]], [[Wald Test]], [[Bootstrap]] and [Reg Table](Tables#reg-table). For the full set of checks on a fitted model (normality, heteroscedasticity, functional form, autocorrelation, stability, VIF and influence), connect it to [[Diagnostics]].

HAC and Cluster can't both be chosen.

## Example

With the sample data: Y = `unemployment`, X = `gdp_growth`, C = `inflation`, `bank_rate`, Cluster = `region`.

```
Input Data ──► OLS ──Out 1──► Reg Table / Forecast / Wald Test / Diagnostics In 1
                   └─Out 2──► Durbin-Watson / Histogram (residual) / Diagnostics In 2
```

[[Building Your First Workflow]] walks through this step by step.

## See also

[[Auto OLS]] · [[Diagnostics]] · [[Wald Test]] · [[Bootstrap]] · [[Forecast]] · [[Quantile Reg]] · [[Logit]] · [[Fixed Effects]] · [IV 2SLS](Causal#iv-2sls)
