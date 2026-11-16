# Cointegration

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 2

Tests whether trending fields share long-run relationships that keep them from drifting apart, as the prices of one good in two markets do. Give two or more Y fields in levels (not differenced) and the time field (T).

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table with two or more numeric Y fields in levels (not differenced), such as log prices or log output and consumption, a time field (T), and a group field (G) if it holds several series |
| Out 1 | Tests | Johansen: one row per rank r with the trace and maximum eigenvalue statistics, their 90%, 95% and 99% critical values and whether rank r is rejected. Engle-Granger: the ADF test on the residuals of the cointegrating regression |
| Out 2 | Cointegrating vectors | Johansen: one column per vector (normalised so the first Y has coefficient 1), one row per Y. Engle-Granger: the cointegrating regression's coefficients |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (any): two or more fields in levels (not differenced)<br>**T** (one): the time field<br>**G** (one): the field naming each series | none |
| Test | Johansen / Engle-Granger (click to step) | Johansen |
| Terms | Constant / Trend / None (click to step) | Constant |
| Lags (in differences) | 0, 1, 2, 3, 4, 5, 6, 7, 8 | 1 |
| Next series | With G, step through the series to fit | the first series |

See [[Using a Module]] for how roles work.

## How it works

Johansen tests the number of relations (the rank) with the trace and maximum eigenvalue tests, with critical values; no relation means using a VAR in differences, and one or more means a VECM. Engle-Granger regresses the first Y on the others and tests whether the residuals are stationary, with MacKinnon's p value. Out 2 has the relations. Lags is the number of lagged differences; Terms the deterministic terms.

## Reading the results

| Result | Meaning |
|---|---|
| Johansen: rank r rejected | Read down the rows: the first rank that is **not** rejected is the number of long-run relations |
| No relation (rank 0) | Use a [[VAR]] on the differenced fields |
| One or more relations | Use a [[VECM]] |
| Engle-Granger p value | Below 0.05 means the residuals of the regression of the first Y on the others are stationary, so the fields are cointegrated |

## Example

Log consumption and log income both trend upwards but stay close together: **Y** on both, **T** on the date.

## Notes

- Engle-Granger tests for a single relation and depends on which Y is chosen first; Johansen handles several.

## See also

[[VECM]] · [[VAR]] · [[ADF]]
