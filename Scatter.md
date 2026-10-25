# Scatter

**Core module** · **Toolbar tab:** Graph · **Inputs:** 1 · **Outputs:** 0

Plots one numeric variable against another, fits a line and tests whether the spread of Y changes with X.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with at least two numeric columns for X and Y |

Scatter has no outputs: the chart and note are in its panel.

## Settings

| Setting | Options | Default |
|---|---|---|
| X (per numeric field) | The field on the horizontal axis. Click again to clear | none |
| Y (per numeric field) | The field on the vertical axis. Click again to clear | none |

A field can't be on both axes: choosing it for one takes it off the other.

## Reading the result

The panel fits a straight line of Y on X and runs a **Breusch-Pagan** test on its residuals:

| p value | Note says |
|---|---|
| Below 0.05 | The spread of Y changes with X (heteroscedasticity): turn on robust standard errors in [[OLS]] |
| 0.05 or above | No significant evidence of heteroscedasticity: ordinary standard errors should be fine |

## Example

Plot residuals against fitted values: connect Out 2 of [[OLS]], X = `fitted`, Y = `residual`. A fan shape means heteroscedasticity.

## See also

[[Bar Chart]] · [Histogram](Graphs-Plus#histogram) · [Box Plot](Graphs-Plus#box-plot)
