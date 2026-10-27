# Logit

**Core module** · **Toolbar tab:** Base Reg. · **Inputs:** 1 · **Outputs:** 2

Logistic regression for a 0/1 outcome: P(Y = 1) = F(Xb), with F the logistic distribution.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A 0/1 Y column, numeric or text X and C columns (text ones enter as dummies), and optionally a field to cluster by |
| Out 1 | Coefficients | One row per term with coefficient, std_error, z_stat, p_value, stars, **odds_ratio**, **marginal_effect** and marginal_p |
| Out 2 | Fitted data | The rows used, plus `probability` (that Y is 1) and `predicted` (0/1) columns |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one, 0/1), **X** (any), **C** (any) | none |
| Robust | On / Off | Off |
| Cluster | A field to cluster the standard errors by | none |

## Reading the results

| Result | Meaning |
|---|---|
| Coefficient | The change in the log odds of Y = 1 per unit of the term. Its sign is what to read |
| Odds ratio | The factor the odds of Y = 1 change by per unit of the term: 1.5 means 50% higher odds |
| Marginal effect | The average change in the probability that Y = 1 per unit of the term. Usually the easiest number to explain |

## Notes

- Make a 0/1 Y with [[Gen]], e.g. `employed = status == "Employed"`.
- `predicted` is 1 where the probability is at least 0.5.
- If some of the variables are perfectly collinear, the run stops and names the fields involved, as in [[OLS]].
- Out 1 goes into [[Forecast]], which gives the probability for new rows.
- For an outcome with more than two ordered categories use [Ologit](Ordered#ologit).

## See also

[[Probit]] · [[OLS]] · [[Forecast]]
