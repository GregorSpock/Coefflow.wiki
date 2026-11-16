# Wald Test

**Core module** · **Toolbar tab:** Tests · **Inputs:** 2 · **Outputs:** 1

Tests restrictions on a fitted model's coefficients. Connect Out 1 of a regression (OLS, Logit, Probit, Count, Tobit, Heckman, Quantile Reg, GARCH, VAR, Dynamic Panel, an add-on model...) and type the restrictions, separated by commas: gdp_growth = 0 for one coefficient, gdp_growth = 0, inflation = 0 to test both together, gdp_growth = inflation for two being equal, or 2*a + b = 1 for any linear combination. A restriction with no = means = 0. Click Add beside a coefficient to put its name in; names with spaces or symbols, such as region=London, are written in backticks. All = 0 tests every coefficient but the intercept.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Model *(model port)* | The coefficient table (Out 1) of a regression: OLS, Logit, Probit, Count, Tobit, Heckman, Quantile Reg, GARCH, VAR, VECM, Dynamic Panel, or a model from an add-on. In systems such as VAR a coefficient is named like gdp: L1.inflation |
| In 2 | Restricted model *(model port)* | Optional: the same model fitted without some of its variables, on the same rows, for a likelihood ratio (LR) test |
| Out 1 | Test | The joint Wald test of every restriction, then each restriction on its own, with the statistic, its distribution, the p value and the estimated value of each restricted combination. With In 2 connected, an LR test row comes first |

## Settings

| Setting | Options | Default |
|---|---|---|
| Restrictions box | Restrictions separated by commas | blank |
| Add (per coefficient) | Puts the coefficient's name in the box |  |
| All = 0 | Tests every coefficient but the intercept |  |
| Clear | Empties the box |  |

## How it works

The first row is the joint test of every restriction, then each one on its own with its estimated value. Linear models are tested with F and the others with chi-squared, using the model's own standard errors, so robust, clustered or HAC errors carry through.

Connect the same model fitted without some of its variables, on the same rows, to In 2 for a likelihood ratio (LR) test of whether the left-out variables matter.

In a system of equations, such as a VAR, a coefficient is named with its equation first, like gdp: L1.inflation, so cross-equation restrictions can be tested. VECM keeps only each coefficient's own standard error, so it can be tested one coefficient at a time.

## Reading the results

| Result | Meaning |
|---|---|
| `gdp_growth = 0` | One coefficient is zero |
| `gdp_growth = 0, inflation = 0` | Both are zero, tested together |
| `gdp_growth = inflation` | Two coefficients are equal |
| `2*a + b = 1` | Any linear combination |
| First row | The joint test of every restriction. A small p value rejects them |
| Later rows | Each restriction on its own, with its estimated value |
| LR row (with In 2) | Whether the variables left out of the restricted model matter |

## Example

```
Input Data ──► OLS ──Out 1──► Wald Test   (gdp_growth = 0, inflation = 0)
```

## Notes

- A restriction with no `=` means `= 0`.
- Names with spaces or symbols, such as `region=London`, are written in backticks.
- Linear models are tested with F and the others with chi-squared, using the model's own standard errors, so robust, clustered or HAC errors carry through.
- In a system such as a [[VAR]], a coefficient is named with its equation first: `gdp: L1.inflation`.
- In 1 needs a model **connected directly**.

## See also

[[Diagnostics]] · [[Bootstrap]] · [[OLS]] · [[VAR]]
