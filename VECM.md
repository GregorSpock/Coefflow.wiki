# VECM

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 4

A vector error correction model, for fields that trend but share long-run relationships (cointegration; see the Cointegration module). Give the Y fields in levels and the time field (T). Rank is the number of long-run relations, by Johansen's test unless set by hand; Terms says where the constant or trend goes.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table with two or more numeric Y fields in levels that are cointegrated (see Cointegration), a time field (T), and a group field (G) if it holds several series |
| Out 1 | Coefficients *(model port)* | One row per equation and term: the adjustment (alpha) to each cointegrating relation ec1, ec2..., the short-run terms on lagged differences (e.g. L1.d_inflation) and any deterministic terms, with std_error, z_stat, p_value and stars |
| Out 2 | Cointegrating vectors | The long-run relations (beta), one row per Y and relation, normalised so the first fields have 1, with std_error, z_stat and p_value |
| Out 3 | Rank test | Johansen's trace and maximum eigenvalue tests of the number of cointegrating relations |
| Out 4 | Impulse responses | One row per horizon, shock and response with the response of each Y's level to a one standard deviation orthogonal shock |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (any): two or more fields in levels that are cointegrated<br>**T** (one): the time field<br>**G** (one): the field naming each series | none |
| Rank | Johansen / 1 / 2 / 3 (click to step) | Johansen |
| Terms | Constant in relation / Constant (drift) / Constant + trend in relation / None (click to step) | Constant in relation |
| Lags (in differences) | 0, 1, 2, 3, 4, 5, 6, 7, 8 | 1 |
| Horizon | 4, 8, 10, 12, 20, 24 | 10 |
| Next series | With G, step through the series to fit | the first series |
| View | Table / Chart | Table |
| Shock | Which Y's shock the chart draws the responses to (click to step) | the first Y |

See [[Using a Module]] for how roles work.

## How it works

In Out 1, the Adjustment rows (alpha) show how fast each field moves back towards each relation ec1, ec2...; a field with no significant adjustment drives the others. The Short run rows are effects of past changes. Out 2 has the long-run relations themselves (beta), Out 3 the rank test, and Out 4 how each field's level responds to a shock.

## Reading the results

| Result | Meaning |
|---|---|
| Adjustment rows (alpha) | How fast each field moves back towards each long-run relation `ec1`, `ec2`... A field with no significant adjustment drives the others |
| Short run rows | The effects of past changes, e.g. `L1.d_inflation` |
| Cointegrating vectors (Out 2) | The long-run relations themselves (beta), normalised so the first fields have 1 |
| Rank test (Out 3) | Johansen's test of how many relations there are |

## Example

```
Input Data ──► Cointegration   (is there a relation?)
           └─► VECM ──Out 4──► Line Chart
```

## Notes

- Give the fields in **levels**, not differences.
- In [[Wald Test]], a VECM's coefficients can be tested one at a time only.

## See also

[[Cointegration]] · [[VAR]] · [[ADF]]
