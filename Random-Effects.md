# Random Effects

**Core module** · **Toolbar tab:** Cross Sect. · **Inputs:** 1 · **Outputs:** 2

Panel regression that treats each entity's own effect as random. It is set up exactly like [[Fixed Effects]].

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A panel table: a numeric Y, numeric or text X and C columns, a field naming each entity (E) and optionally a time field (T). Rows missing any of them are dropped |
| Out 1 | Coefficients | One row per term with role, variable, coefficient, std_error, t_stat, p_value and stars. R squared within, between and overall, theta and a Breusch-Pagan test for entity effects are shown above |
| Out 2 | Fitted data | The rows used, plus `fitted`, `residual` and `effect` (each entity's predicted effect) columns |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (any), **C** (any), **E** (entity), **T** (time) | none |
| Robust | On / Off: cluster the standard errors by entity | Off |
| Cluster | Another field to cluster by | none |
| Time effects | On / Off: a dummy for each period (needs T) | Off |

## Fixed or random?

| | Fixed effects | Random effects |
|---|---|---|
| Entity effects related to X | Still right | Biased |
| Entity effects unrelated to X | Right | Right, and more precise |
| Fields that never change within an entity | Dropped | Estimated |

Use [[Hausman]] to choose.

## Reading the results

- **theta:** the share of each entity's average removed from the data. 0 gives pooled OLS and 1 gives fixed effects.
- **Breusch-Pagan test:** a small p value says the entity effects matter, so pooled OLS would be wrong.

## Notes

- Out 1 goes into [[Forecast]] and [[Hausman]].

## See also

[[Fixed Effects]] · [[Hausman]]
