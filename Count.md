# Count

**Core module** · **Toolbar tab:** More Reg. · **Inputs:** 1 · **Outputs:** 2

Regression for counts, such as patents filed, doctor visits or accidents: whole numbers of 0 or more. Give a count Y and X and C fields, and click Model to choose Poisson, negative binomial (whose variance can grow faster than its mean), or their zero-inflated forms for data with more zeros than they expect.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a count for Y (whole numbers, 0 or more), numeric or text X and C fields, optionally an exposure field (E) such as population or months observed, and for zero-inflated models the fields (Z) that predict an excess zero |
| Out 1 | Coefficients *(model port)* | One row per term with role, variable, coefficient, std_error, z_stat, p_value, stars and irr (the incidence rate ratio, exp of the coefficient). Negative binomial models add alpha; zero-inflated ones add the Inflate rows |
| Out 2 | Fitted data | The rows used, plus predicted (the expected count) and residual |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one): the dependent variable<br>**X** (any): independent variables<br>**C** (any): controls<br>**E** (one): an exposure field, such as population or months observed<br>**Z** (any): zero-inflated models: the fields that predict an excess zero | none |
| Model | Poisson / Neg. binomial / ZI Poisson / ZI neg. binomial (click to step) | Poisson |
| Errors | Ordinary / Robust (click to step) | Ordinary |

See [[Using a Module]] for how roles work.

## How it works

Coefficients are effects on the log of the expected count; irr (the incidence rate ratio, exp of the coefficient) is the factor the count is multiplied by when a field rises by one. An exposure field (E), such as population or months observed, makes the coefficients effects on the rate per unit of exposure. In zero-inflated models a logit on the Z fields gives each row's chance of being an excess zero (the Inflate rows).

The panel gives an overdispersion test for Poisson (if the variance grows faster than the mean, use Robust errors or negative binomial), the LR test of negative binomial against Poisson, and how many zeros there are against how many Poisson expects.

## Reading the results

| Result | Meaning |
|---|---|
| coefficient | The effect on the log of the expected count |
| irr | The incidence rate ratio, exp(coefficient): the factor the expected count is multiplied by when the field rises by one |
| alpha | Negative binomial: how much faster than the mean the variance grows. 0 is Poisson |
| Overdispersion test | Poisson only. A small p value means the variance grows faster than the mean: switch Errors to Robust or use negative binomial |
| LR test against Poisson | Negative binomial only. A small p value means it fits better than Poisson |
| Zeros | How many zeros there are against how many Poisson expects. Many more suggests a zero-inflated model |
| Inflate rows | Zero-inflated models: a logit for each row's chance of being an excess zero |

## Example

```
Input Data ──► Count ──Out 1──► Reg Table / Forecast / Wald Test
```

## Notes

- Y must hold whole numbers of 0 or more.
- With an exposure field, coefficients are effects on the rate per unit of exposure.

## See also

[[OLS]] · [[Tobit]] · [[Forecast]] · [[Wald Test]] · [[Bootstrap]]
