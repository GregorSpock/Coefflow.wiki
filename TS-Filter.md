# TS Filter

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 1

Splits time series into a smooth trend and a cycle, or removes their season. Give the Y fields, the time field (T) and a group field (G) to filter each series on its own, and choose the data's frequency, which sets the usual settings.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table with numeric Y fields to filter, a time field (T), and a group field (G) if it holds several series, each of which is filtered on its own |
| Out 1 | Filtered data | The rows, in time order, plus <field>_trend and <field>_cycle for each Y (Baxter-King leaves the first and last K periods blank). STL gives <field>_trend, <field>_seasonal, <field>_adjusted (seasonally adjusted) and <field>_remainder instead |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (any): the series to filter (any number)<br>**T** (one): the time field<br>**G** (one): filter each of these series on its own | none |
| Filter | Hodrick-Prescott / Baxter-King / Christiano-Fitzgerald / Hamilton / STL seasonal (click to step) | Hodrick-Prescott |
| Data | Quarterly / Annual / Monthly (click to step) | Quarterly |
| Text box | Settings (blank for the usual ones), e.g. lambda=100 or low=6, high=32, K=12 | blank |
| View | Table / Chart | Table |
| Chart | Which Y the chart draws with its trend (click to step) | the first Y |

See [[Using a Module]] for how roles work.

## How it works

Hodrick-Prescott gives a smooth trend (lambda sets how smooth: 1600 for quarterly data). Baxter-King and Christiano-Fitzgerald keep cycles between 6 and 32 quarters (or the band you set with low= and high=); Baxter-King loses K periods at each end. Hamilton's filter regresses Y two years ahead on its recent values, avoiding some of HP's problems. STL seasonal splits each series into trend, seasonal and remainder parts and gives the seasonally adjusted series.

Type other settings in the box, e.g. lambda=100, or low=6, high=32, K=12, or h=8, p=4, or period=7. View: Chart draws a Y with its trend.

## Reading the results

| Result | Meaning |
|---|---|
| Hodrick-Prescott | A smooth trend. `lambda` sets how smooth: 1600 for quarterly data, 6.25 for annual, 129600 for monthly |
| Baxter-King, Christiano-Fitzgerald | Keep cycles between 6 and 32 quarters, or the band set with `low=` and `high=`. Baxter-King leaves the first and last `K` periods blank |
| Hamilton | Regresses Y `h` periods ahead on its `p` most recent values, avoiding some of HP's problems |
| STL seasonal | Splits each series into trend, seasonal and remainder, and gives the seasonally adjusted series |

## Example

Settings box: `lambda=100`, or `low=6, high=32, K=12`, or `h=8, p=4`, or `period=7`. Blank uses the usual settings for the frequency chosen.

## Notes

- Out 1 adds `<field>_trend` and `<field>_cycle` for each Y; STL adds `_trend`, `_seasonal`, `_adjusted` and `_remainder` instead.

## See also

[[ARIMAX]] · [[ADF]] · [[Line Chart]]
