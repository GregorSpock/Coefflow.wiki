# Ordered

**Pack:** Ordered · **Version:** 1.0.0 · **Toolbar tab:** Ordered

Models and tests for **ordered outcomes**: categories that have an order but no meaningful gaps between them, such as a 1-5 rating or low / medium / high coded 1 / 2 / 3.

| Module | Use it to |
|---|---|
| [Ologit](#ologit) | Fit an ordered logistic regression |
| [Oprobit](#oprobit) | Fit an ordered probit regression |
| [Brant Test](#brant-test) | Test the proportional odds assumption |
| [Lipsitz Test](#lipsitz-test) | Test the goodness of fit of an ordered model |
| [Ordinal Assoc](#ordinal-assoc) | Measure association with an ordered Y without a model |

## What counts as an ordered Y

A numeric field with **2 to 30 whole number values**, or **2 to 12 values** if they aren't all whole numbers. Higher values mean higher categories. Fields with more values get no Y button. To use a text field such as `low / medium / high`, code it with the core **Convert** module (Codes) first.

Text fields given an X or C role enter as dummies.

A typical workflow:

```
Input Data ──► Convert ──► Ologit ──Out 1──► Reg Table
                      ├──► Brant Test
                      └──► Lipsitz Test
```

---

## Ologit

Ordered logistic regression: P(Y <= category j) = F(cut_j - Xb), with F the logistic distribution.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | An ordered numeric Y, numeric or text X and C columns, and optionally a field to cluster by |
| Out 1 | Coefficients | One row per term with coefficient, std_error, z_stat, p_value, stars and **odds_ratio**, then one row per cut point |
| Out 2 | Fitted data | The rows used, plus the probability of each category (`prob_<category>`) and the predicted (most likely) category |
| Out 3 | Marginal effects | The average marginal effect of each term on the probability of each category, with std_error, p_value and stars |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (any), **C** (any) | none |
| Robust | On / Off | Off |
| Cluster | Any field | none |

### Reading the results

- **Odds ratio:** the factor the odds of being in a higher category change by when the term rises by one.
- **Cut points:** the thresholds between neighbouring categories on the latent scale. They are rarely interpreted directly.
- **Marginal effects (Out 3):** usually the easiest result to explain: how much the probability of each category changes per unit of X. The effects for one term add to zero across the categories. For a dummy the effect is the derivative, a close approximation to the change from 0 to 1.

### Notes

- Ologit assumes **proportional odds**: each X has the same effect at every cut. Check it with the [Brant Test](#brant-test).
- Out 1 can go to the core **Forecast** module to predict categories for new data, or to [Reg Table](Tables#reg-table).

---

## Oprobit

Ordered probit regression: set up exactly like [Ologit](#ologit), but F is the standard normal distribution.

### Ports

Same as Ologit, except Out 1 has **no odds_ratio** column.

### Settings

Same as Ologit.

### Notes

- Probit coefficients are not odds ratios, so the marginal effects in Out 3 are usually the easier numbers to read.
- Ologit and Oprobit nearly always agree on signs and significance; logit coefficients are roughly 1.6 to 1.8 times the probit ones.

---

## Brant Test

Tests the **proportional odds** (parallel lines) assumption behind Ologit and Oprobit: that each X shifts the chance of being above every cut by the same amount.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | An ordered numeric Y with **at least 3 categories**, and numeric or text X and C columns |
| Out 1 | Test | One row for all terms together and one per term, with chi2, df and p_value |
| Out 2 | Cut logits | Each term's coefficient in the binary logit of Y being above each cut, which the test compares |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (any), **C** (any): set up as for Ologit | none |

### Reading the results

- The test fits one binary logit for each cut and checks whether their coefficients are equal.
- **All terms p < 0.05:** the assumption fails. The per-term rows show which terms break it, and Out 2 shows how their effect changes across the cuts.
- If it fails, consider a generalised ordered logit, a multinomial logit, or separate binary logits at the cuts that matter.

---

## Lipsitz Test

A goodness of fit test for an ordered logit or probit: the ordered version of the Hosmer-Lemeshow test.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | An ordered numeric Y and numeric or text X and C columns |
| Out 1 | Test | The likelihood ratio statistic, df and p_value, with the number of groups and rows |
| Out 2 | Groups | For each group of rows with similar predicted scores, the observed and expected count of each category |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (any), **C** (any): set up as for Ologit | none |
| Link | logit / probit (click to switch) | logit |
| Groups | 6 / 8 / 10 / 12 (click to step) | 10 |

### Reading the results

- Rows are split into equal groups by their predicted score, and the model is refitted with a dummy for each group.
- **p < 0.05:** the groups explain something the model misses, so it fits poorly. Out 2 shows where observed and expected counts differ.
- Lipsitz et al. suggest no more groups than **rows / (5 x number of categories)**. With 300 rows and 5 categories, use at most 12.

---

## Ordinal Assoc

Measures and tests the association between an ordered Y and each numeric X, without fitting a model. Every measure only uses the **order** of the values and runs from -1 (higher X goes with lower Y) through 0 (none) to 1 (higher X goes with higher Y).

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | An ordered numeric Y and one or more numeric X columns |
| Out 1 | Association | One row per X with Goodman-Kruskal gamma, Kendall's tau-b, Somers' D and Spearman's rho, each with a p_value for no association |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (one or more) | none |

### Which measure to report

| Measure | Ties | Best for |
|---|---|---|
| Goodman-Kruskal gamma | Ignores tied pairs, so it is larger when there are many ties | A quick, easily explained measure |
| Kendall's tau-b | Counts ties on both variables | Symmetric association with many ties |
| Somers' D | Treats Y as the outcome and X as the predictor | Asymmetric "X predicts Y" questions |
| Spearman's rho | Correlation of the ranks | Comparing with a Pearson correlation |
