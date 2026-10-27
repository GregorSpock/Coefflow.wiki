# Fixed Effects

**Core module** · **Toolbar tab:** Cross Sect. · **Inputs:** 1 · **Outputs:** 2

Panel regression for data that follows the same entities, such as countries or firms, over several periods. It controls for anything about each entity that doesn't change over time, measured or not, by comparing each entity only with itself.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A panel table: a numeric Y, numeric or text X and C columns, a field naming each entity (E) and optionally a time field (T). Rows missing any of them are dropped |
| Out 1 | Coefficients | One row per term with role, variable, coefficient, std_error, t_stat, p_value and stars. The intercept is the average entity effect |
| Out 2 | Fitted data | The rows used, plus `fitted`, `residual` and `effect` (each entity's effect, measured from the intercept) columns |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (any), **C** (any), **E** (entity), **T** (time) | none |
| Robust | On / Off: cluster the standard errors by entity | Off |
| Cluster | Another field to cluster by | none |
| Time effects | On / Off: a dummy for each period (needs T) | Off |

## Reading the results

| Result | Meaning |
|---|---|
| R squared within | How well the model explains changes over time inside entities: the one that matters here |
| R squared between / overall | Fit across entity averages / across all rows |
| sigma_u | The spread of the entity effects |
| sigma_e | The spread of the rest |
| rho | The share of the variance due to the entity effects |
| F test | A small p value says the entity effects matter, so pooled OLS would be wrong |

## Notes

- Fields that never change within an entity, such as a country's continent, are absorbed by the entity effects and left out.
- **Time effects** control for anything that hits every entity in the same period, such as a recession.
- **Robust** allows each entity's errors to be correlated over time and is usually what you want.
- Out 1 goes into [[Forecast]] (which predicts for an average entity), into [[Hausman]] and into [Reg Table](Tables#reg-table).

## Example

With the sample data: Y = `unemployment`, X = `gdp_growth`, C = `inflation`, E = `region`, T = `year`, Robust on. Sample workflow 07 in [[Sample Workflows]] has a full fixed-versus-random-effects comparison.

## See also

[[Random Effects]] · [[Hausman]] · [DiD](Causal#did)
