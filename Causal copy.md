# Causal

**Pack:** Causal · **Version:** 1.0.0 · **Toolbar tab:** Causal

Research designs for estimating causal effects: instrumental variables, regression discontinuity and difference in differences. The pack's `sample_data/` folder has a table to try each module on.

| Module | Use it when | Sample data |
|---|---|---|
| [IV 2SLS](#iv-2sls) | An X is endogenous and you have instruments for it | `iv_schooling.csv` |
| [RDD](#rdd) | Treatment is decided by crossing a cutoff | `rdd_scholarship.csv` |
| [DiD](#did) | A group was treated from some point in time and others weren't | `did_states.csv` |

All three take **one input** and give **three outputs**, and all offer **Robust** and **Cluster** standard errors. Text fields given a role enter as dummies.

---

## IV 2SLS

Instrumental variables regression by two stage least squares, for when an X is **endogenous**: correlated with the error because of omitted variables, reverse causality or measurement error, so OLS is biased.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A numeric Y, the endogenous variables (En), the instruments (Z) and any exogenous controls (C). Rows missing any of them are dropped |
| Out 1 | Coefficients | The second stage: one row per term with role, variable, coefficient, std_error, t_stat, p_value and stars |
| Out 2 | First stage | One row per term of each first stage regression of an endogenous variable on the instruments and controls |
| Out 3 | Tests | One row per diagnostic test with its statistic, p value and verdict |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **En** (one or more), **Z** (one or more), **C** (any) | none |
| Robust | On / Off (HC1) | Off |
| Cluster | Any field | none |
| Show | Coefficients / First stage / Tests | Coefficients |

You need **at least as many instruments as endogenous terms**. Each instrument must move the endogenous variables but affect Y only through them.

### How it works

1. **First stage:** each endogenous variable is regressed on the instruments and controls.
2. **Second stage:** Y is regressed on the first stage's fitted values and the controls, with standard errors corrected for the two steps.

### Reading the tests (Out 3)

| Test | What it asks | Rule of thumb |
|---|---|---|
| First stage F | Are the instruments strong? | Below 10: weak, so 2SLS is biased towards OLS and its p values are too small |
| Partial R squared | How much of the endogenous variable do the instruments explain after the controls? | Higher is better |
| Sanderson-Windmeijer F | With several endogenous variables, is each one separately well instrumented? | Compare with 10 |
| Cragg-Donald F | Are all the endogenous variables jointly well instrumented? | Compared with Stock-Yogo critical values. Assumes ordinary errors |
| Anderson-Rubin | Do the endogenous variables affect Y? | Valid however weak the instruments are |
| Sargan / Hansen J | With more instruments than endogenous terms, do the instruments agree? Sargan for ordinary errors, Hansen J for robust or clustered | p < 0.05: at least one may be invalid. Passing can't prove they are valid |
| Durbin-Wu-Hausman | Are the endogenous variables really endogenous? | p < 0.05: OLS is inconsistent. Otherwise OLS may do and is more precise |

### Example

With `iv_schooling.csv`: Y = `log_wage`, En = `educ`, Z = `distance` and `q1_birth`, C = `female`, `region`.

```
Input Data ──► IV 2SLS ──Out 1──► Reg Table
                       └─Out 3──► Output Data
```

### Notes

- With two instruments and one endogenous variable the model is overidentified, so the Sargan/Hansen test is reported.
- Put the OLS of the same model next to it in a [Reg Table](Tables#reg-table) to show how much the estimate moves.

---

## RDD

Regression discontinuity: the effect of a treatment given to units on one side of a **cutoff** in a **running variable**, such as a grant for exam scores of 50 or more. Units just either side of the cutoff are alike, so the jump in Y there is the effect.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A numeric Y, a numeric running variable (R), optionally a 0/1 treatment (D) for a fuzzy design, and any controls (C) |
| Out 1 | Estimate | The local regression around the cutoff: one row per term, the **Effect** row being the jump at the cutoff, with std_error, t_stat, p_value and stars |
| Out 2 | Checks | The estimate at other bandwidths and polynomial orders, placebo cutoffs, covariate balance and the McCrary density test, each with its p value and verdict |
| Out 3 | Bins | The mean of Y in evenly spaced bins of R on each side of the cutoff, as drawn on the chart |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **R** (one), **D** (one, optional), **C** (any) | none |
| Set box: `cutoff` | A number. Units **at or above** it count as treated | `0` |
| Set box: `bandwidth` | `auto` (Imbens-Kalyanaraman) or a number | `auto` |
| Set box: `bins` | Number of bins per side on the RD plot (up to 200) | `20` |
| Kernel | Triangular / Epanechnikov / Uniform | Triangular |
| Order | 1 (local linear) / 2 (local quadratic) | 1 |
| Robust | On / Off (HC1) | **On** |
| Cluster | Any field, e.g. the running variable when it takes few values | none |
| Show | Estimate / Checks / Chart | Estimate |

Example Set box: `cutoff = 60, bandwidth = auto, bins = 20`

### Sharp and fuzzy designs

- **Sharp** (no D): crossing the cutoff decides treatment. The estimate is the jump in Y.
- **Fuzzy** (D chosen): crossing the cutoff only raises the chance of treatment. The estimate is the jump in Y divided by the jump in D, by 2SLS: the effect for units whose treatment the cutoff decides.

A separate line (or curve with Order 2) is fitted each side of the cutoff using only rows within the bandwidth. Triangular and Epanechnikov kernels weight rows near the cutoff more.

### Reading the checks (Out 2)

| Check | What you want to see |
|---|---|
| Half / double bandwidth, other order | The estimate changes little |
| Placebo cutoffs (median of R each side) | No jump |
| Covariate balance (each C) | No jump in the controls |
| McCrary density test | No jump in the number of units at the cutoff; a jump suggests units sorted themselves across it |

Choose **Show: Chart** for the RD plot: binned means of Y and the fitted lines.

### Example

With `rdd_scholarship.csv`: Y = `earnings`, R = `score`, Set `cutoff = 60`. For the fuzzy version also set D = `took_up`. Add `parent_income` as C to check balance.

### Notes

- The confidence intervals are conventional: they don't correct for the bias the bandwidth leaves. Prefer estimates that are stable across bandwidths.

---

## DiD

Difference in differences: the effect of a treatment, from how much more Y changed for the treated units than for the others. It assumes **parallel trends**: without treatment, Y would have changed by the same amount in both groups.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | For 2x2: a numeric Y with 0/1 fields for the treated group (G) and the post period (P). For TWFE or Event study: panel data with Y, a 0/1 treatment (D), the entity (E) and time (T). Any controls (C) |
| Out 1 | Coefficients | One row per term with role, variable, coefficient, std_error, t_stat, p_value and stars. The **Effect** rows are the treatment effect (2x2, TWFE) or the effect in each period relative to treatment (Event study) |
| Out 2 | Means | The mean of Y in each group and period: the 2x2 table with its differences, or by period for ever-treated and never-treated units |
| Out 3 | Fitted data | The rows used, plus fitted and residual columns (residual only for TWFE and Event study, after the fixed effects) |

### Settings

| Setting | Options | Default |
|---|---|---|
| Design | 2x2 / TWFE / Event study | 2x2 |
| Roles (2x2) | **Y**, **G**, **P** (one each), **C** (any) | none |
| Roles (TWFE, Event study) | **Y**, **D**, **E**, **T** (one each), **C** (any) | none |
| Window (Event study only) | `leads = n, lags = n`; leads must be at least 2 | `leads = 4, lags = 4` |
| Robust | On / Off (HC1) | **On** |
| Cluster | Any field. TWFE and Event study cluster by entity by default | none |
| Show | Coefficients / Means / Chart | Coefficients |

### The three designs

| Design | Model | Effect |
|---|---|---|
| **2x2** | Y on G, P and G x P | The G x P coefficient. Out 2 shows the four means it comes from |
| **TWFE** | Y on D with entity and period fixed effects | The D coefficient |
| **Event study** | Y on dummies for each period from `leads` before to `lags` after treatment starts, with entity and period effects | One coefficient per period. The period just before treatment is the reference |

**Staggered timing:** when units start treatment at different times, TWFE compares later-treated units with already-treated ones, which can badly mislead if the effect grows over time. The panel shows how many treated rows get a negative weight. Prefer the Event study and treat TWFE with caution.

**Pre-trends:** in the Event study the leads should be near 0; the panel gives their joint test. **Show: Chart** plots the estimates with 95% confidence intervals.

### Example

With `did_states.csv` (60 states, 2010-2021):

- **2x2:** Y = `employment`, G = `treated_state`, P = `post`, C = `income`, Cluster = `state`.
- **TWFE / Event study:** Y = `employment`, D = `policy`, E = `state`, T = `year`. Some states are treated from 2015 and others from 2017, so this is a staggered design.
