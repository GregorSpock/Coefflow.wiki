# Graphs Plus

**Pack:** Graphs+ · **Version:** 0.1.1 · **Toolbar tab:** Graph (added after the core charts)

Extra charts. Each takes one table, draws the chart in its panel, and outputs the numbers behind it so they can be saved or used downstream.

| Module | Shows |
|---|---|
| [Pie Chart](#pie-chart) | Each category's share of the whole |
| [Histogram](#histogram) | How a numeric variable is distributed |
| [Box Plot](#box-plot) | The spread and outliers of a numeric variable, by group |

---

## Pie Chart

Shows each category's share of the whole.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a category column, and optionally a numeric column to add up |
| Out 1 | Shares | Each category with its total and its share of the whole, largest first |

### Settings

| Setting | Options | Default |
|---|---|---|
| Cat | The category column (required) | none |
| Sum | A numeric column to add up | none: each category's number of rows is used |

### Notes

- At most 8 slices are drawn: with more categories than that, the 7 biggest are drawn on their own and the rest are joined into one **Other** slice. The output still lists every category.
- Shares only make sense for values that add up to a meaningful whole (sales, population), not for rates or averages.

---

## Histogram

Shows how a numeric variable is distributed by counting its values in bins, with an optional fitted normal curve.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric column |
| Out 1 | Bins | The start, end, count and share of rows of each bin |

### Settings

| Setting | Options | Default |
|---|---|---|
| Column | The numeric column to draw (**Use**) | none |
| Bins | **Fewer bins** / **More bins** step by one (1 to 100); **Auto bins** goes back to choosing automatically | Auto |
| Normal | On / Off: draws a normal curve with the column's mean and sd | On |

### Reading the result

The panel's note gives the mean, spread, skew and kurtosis and a **Jarque-Bera** normality test in plain English, e.g. *not normally distributed (a long right tail)* or *no significant evidence that ... is not normal at the 5% level*.

### Example

Check a regression's residuals: connect **OLS Out 2** (which has a residual column) to Histogram and choose `residual`.

---

## Box Plot

Shows the spread of a numeric variable (Y), optionally split into groups (By).

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric column, and optionally a column to group the rows by |
| Out 1 | Summary | Each group's count, five-number summary (min, Q1, median, Q3, max), mean and number of outliers |

### Settings

| Setting | Options | Default |
|---|---|---|
| Y | The numeric column | none |
| By | A column to group by | none: one box for all rows |

### Reading the chart

- Each box covers the middle half of the values (Q1 to Q3), with a line at the median and a marker at the mean.
- The whiskers reach the furthest values within **1.5 interquartile ranges** of the box; points beyond them are drawn as outliers.
- Up to 12 boxes are drawn: with more groups, the 12 with the most rows are kept and the note says how many were left out.
