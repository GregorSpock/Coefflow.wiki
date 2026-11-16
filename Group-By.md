# Group By

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Summarises the rows in groups, like a pivot table or Stata's collapse. Click G on the fields to group by, then click the statistics wanted for each other field: mean, sum, median, sd, min, max, n (values present), distinct, first or last. Each comes out as a column named like unemployment_mean, with a rows column counting the rows in each group.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table, with one or more fields to group the rows by (G) and fields to summarise |
| Out 1 | Data | One row per group with the group fields, a rows column counting the rows in each and a column per statistic, named like gdp_mean. With Every row on, the statistics are added to every row of the input instead |

## Settings

| Setting | Options | Default |
|---|---|---|
| G (per field) | Group the rows by this field. Any number of fields | none |
| Statistics (per field) | mean / sum / median / sd / min / max / n / distinct / first / last: click each one wanted | none |
| Every row | Off: one row per group. On: every input row is kept and each group's statistics are added to it | Off |
| Clear | Clears every choice |  |

## How it works

With no G field the whole table is one group. Switch Every row on to keep every row of the input and add each group's statistics to it instead, as egen does, e.g. to subtract a group mean. Missing values in a group field make a group of their own.

## Reading the results

| Result | Meaning |
|---|---|
| `<field>_<statistic>` | Each statistic's column, e.g. `unemployment_mean` |
| `rows` | How many rows are in the group |
| `n` | How many values are present (not missing), which can be fewer than `rows` |

## Example

With the sample data: **G** on `region`, **mean** on `unemployment` and `gdp_growth` gives 20 rows, one per region.

```
Input Data ──► Group By ──► Bar Chart
```

## Notes

- With **Every row** on it works like Stata's `egen`: e.g. add `unemployment_mean` by region, then subtract it in [[Gen]].
- Missing values in a group field make a group of their own.
- The mean of a text field is refused; use n, distinct, first or last for text.

## See also

[[Pivot]] · [[Gen]] · [Summary Stats](Descriptives#summary-stats)
