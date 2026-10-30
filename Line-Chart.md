# Line Chart

**Core module** · **Toolbar tab:** Graph · **Inputs:** 1 · **Outputs:** 0

Draws one or more numeric fields as lines against another, such as several indices over the years.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric field for the X axis, such as year, and one or more numeric fields to draw as lines |

Line Chart has no outputs: the chart is in its panel.

## Settings

| Setting | Options | Default |
|---|---|---|
| X (numeric fields) | The field for the horizontal axis. Click again to clear | none |
| Line (numeric fields) | Each field to draw as a line, up to six. Click again to take it off | none |

A field can't be both X and a line: choosing it as X takes it off the lines.

## Notes

- Each line is drawn in its own colour, with a key in the top left of the chart. The colours follow the theme.
- Each line skips the rows where it or the X field is missing, so lines can start and end in different places.
- Points are joined in the order of the X field, so the data doesn't need sorting first.
- For panel data, keep one entity first, for example with [[Split]] (**Rows to Out 1: Condition**, `region == 'London'`). With several rows per year, a line zigzags between them.
- Running the workflow only checks the fields are chosen and numeric; there is nothing to pass on.

## Examples

With the sample data, after keeping London's rows as above:

| Chart | X | Lines |
|---|---|---|
| Unemployment and inflation over time | `year` | `unemployment`, `inflation` |
| Growth against the bank rate | `year` | `gdp_growth`, `bank_rate` |

To compare series on different scales, use [[Gen]] to turn each into an index first, e.g. `house_idx = house_price_k / max(where(year == 1995, house_price_k, nan))` sets house prices to 1 in 1995.

## See also

[[Scatter]] · [[Bar Chart]] · [[Gen]] · [[Split]]
