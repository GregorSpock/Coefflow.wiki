# Pivot

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Reshapes a table between long form (a row per id and period) and wide form (a column per period).

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table in long form (one row per id and period) to spread wide, or in wide form (a column per period) to stack long |
| Out 1 | Data | The same data reshaped: wide with a column for each value of the column field (C), or long with one row per id and stacked field |

## Settings

| Setting | Options | Default |
|---|---|---|
| Long to wide / Wide to long | The direction to reshape | Long to wide |
| I (per field) | Fields that identify a row, such as `region` | none |
| C (per field) | Long to wide: the field whose values become new columns, such as `year` | none |
| V (per field) | The values to spread (long to wide) or the fields to stack (wide to long; none means every other field) | none |
| Duplicates | Long to wide: how several rows for the same id and column are combined: first / mean / sum / count / last / min / max | first |
| Names box | Wide to long: the names of the column naming each stacked field and of the value column | `variable, value` |
| Stata style | Wide to long: split names like `gdp_2019`, `pop_2019` into `gdp` and `pop` columns with a period column | Off |

## How it works

Long to wide: click I on the fields that identify a row, such as region, C on the field whose values become new columns, such as year, and V on the values to spread, such as gdp. The new columns are named like gdp_2019. If an id has more than one row for a year, Duplicates says how they are combined: first, mean, sum, count, last, min or max.

Wide to long: click I on the id fields and V on the fields to stack (or none for every other field). They go into one value column beside a column naming the field they came from; type the two names in the box. Switch Stata style on to split names like gdp_2019, gdp_2020, pop_2019 into gdp and pop columns with a period column, as Stata's reshape long does.

## Reading the results

| Result | Meaning |
|---|---|
| Long to wide | One row per id, with columns named like `gdp_2019` |
| Wide to long | One row per id and stacked field |

## Example

With the sample data, **I** = `region`, **C** = `year`, **V** = `unemployment` gives 20 rows with `unemployment_1995` to `unemployment_2024`. A second Pivot set to **Wide to long** with **Stata style** on turns it back.

## Notes

- Sample workflow 09 in [[Sample Workflows]] spreads a table wide and stacks it again.

## See also

[[Group By]] · [[Concat]] · [[Join]]
