# Bar Chart

**Core module** · **Toolbar tab:** Graph · **Inputs:** 1 · **Outputs:** 0

Draws a bar for each category of a field: the mean, sum or median of a numeric value in that category, or the number of rows.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a category column, and a numeric column to sum or average (or none to count the rows) |

Bar Chart has no outputs: the chart is in its panel.

## Settings

| Setting | Options | Default |
|---|---|---|
| Cat (any field) | The field holding the categories. Click again to clear | none |
| Value (numeric fields) | The field to chart. Click again to clear | none |
| Bars | **Mean** / **Sum** / **Median** of the value in each category, or **Count** of rows (needs no value field). Click to step | Mean |
| Order | **A-Z** by category / **Largest** first / **Smallest** first. Click to step | A-Z |

A field can't be both Cat and Value: choosing it for one takes it off the other.

## Notes

- Rows missing the category are left out, and a category with no values gets no bar.
- At most **30 bars** are drawn: the first 30 in the chosen order, and the note says how many categories there are. Use **Order: Largest** to show the top 30.
- The y axis always includes zero, so negative values draw downwards.
- Running the workflow only checks the fields are chosen; there is nothing to pass on.

## Examples

With the sample data:

| Chart | Cat | Value | Bars | Order |
|---|---|---|---|---|
| Average unemployment by region | `region` | `unemployment` | Mean | Largest |
| Rows per region | `region` | | Count | A-Z |
| Unemployment by year | `year` | `unemployment` | Mean | A-Z |

## See also

[[Scatter]] · [Pie Chart](Graphs-Plus#pie-chart) for shares of a whole · [Box Plot](Graphs-Plus#box-plot) to compare spreads, not only averages · Sample workflows 02 and 07 in [[Sample Workflows]]
