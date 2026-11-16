# Descriptives

**Pack:** Descriptives · **Version:** 0.1.0 · **Toolbar tab:** Describe

Quick descriptions of a table. Neither module has settings: connect a table, run the workflow, and click the module to see the result.

| Module | Gives |
|---|---|
| [Summary Stats](#summary-stats) | Count, mean, sd, min, quartiles and max of each numeric column |
| [Pearson](#pearson) | The correlation between each pair of numeric columns |

---

## Summary Stats

Describes every numeric column of a table.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Summary | One row per statistic (`count`, `mean`, `std`, `min`, `25%`, `50%`, `75%`, `max`) and one column per numeric field. The first column, `statistic`, names the row |

### Settings

None. Text and date columns are left out.

### Example

```
Input Data ──► Summary Stats ──► Output Data
```

### Notes

- Fails with *The data has no numeric columns* if there are none. Use **Convert** first to turn text that holds numbers into numbers.
- `count` is the number of non-missing values, so comparing it across columns shows where data is missing.

---

## Pearson

The Pearson correlation between each pair of numeric columns, as a square table. Values run from -1 (a perfect negative linear relationship) through 0 (none) to 1 (a perfect positive one).

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Correlations | A square table with one row and one column per numeric field, rounded to 4 decimals. The first column, `field`, names the row |

### Settings

None.

### Notes

- Pearson only measures **linear** association and is sensitive to outliers. For an ordered outcome, [Ordinal Assoc](Ordered#ordinal-assoc) gives rank-based measures with p values.
- Each pair uses the rows where both columns are present.
