# Quantile Reg

**Core module** · **Toolbar tab:** More Reg. · **Inputs:** 1 · **Outputs:** 3

Fits the line through a quantile of Y given the fields, rather than its mean: 0.5 is median regression, which outliers in Y barely move, and 0.1 or 0.9 show how the fields affect the low or high end of Y. Give Y, X and C, and type the quantiles separated by commas.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric Y and numeric or text X and C fields |
| Out 1 | Coefficients *(model port)* | The fit at the first quantile typed: one row per term with role, variable, coefficient, std_error, t_stat, p_value and stars, ready for Forecast, Wald Test or Bootstrap |
| Out 2 | All quantiles | One row per quantile and term with quantile, variable, coefficient, std_error, lower and upper (95%), and the OLS coefficient for comparison |
| Out 3 | Fitted data | The rows used, plus fitted_q<quantile> for each quantile |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one): the dependent variable<br>**X** (any): independent variables<br>**C** (any): controls | none |
| Errors | Robust / Ordinary (click to step) | Robust |
| Text box | Quantiles, e.g. 0.25, 0.5, 0.75 | `0.25, 0.5, 0.75` |
| View | Table / Chart | Table |
| Chart | Which term the chart draws across the quantiles (click to step) | the first X |

See [[Using a Module]] for how roles work.

## How it works

Out 1 holds the first quantile typed, ready for Forecast, Wald Test or Bootstrap. Out 2 has every quantile's coefficients with 95% bands beside OLS's; View: Chart draws them across the quantiles, one term at a time (Chart chooses the term). Effects whose bands don't overlap differ across the distribution of Y. Errors are robust (Hendricks-Koenker) unless switched to ordinary.

## Reading the results

| Result | Meaning |
|---|---|
| coefficient at 0.5 | The effect on the median of Y, which outliers barely move |
| coefficients across quantiles (Out 2) | How a field affects the low and high ends of Y. Bands that don't overlap mean the effect differs across the distribution |
| OLS column (Out 2) | The effect on the mean, for comparison |

## Example

```
Input Data ──► Quantile Reg (0.1, 0.5, 0.9) ──Out 1──► Forecast / Wald Test
                                         └─Out 2──► Output Data
```

## Notes

- Out 1 holds the first quantile typed, so put the one you want to forecast or test first.

## See also

[[OLS]] · [[Bootstrap]] · [[Forecast]]
