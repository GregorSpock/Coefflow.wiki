# Gen

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Makes new fields from the ones you have, one line of Python each, such as `gdp_pc = rgdpe / pop`.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Data | The same rows with each new field added at the end, or in place of a field it shares a name with |

## Settings

| Setting | Options |
|---|---|
| **+** | Add a line |
| **Clear** | Remove every line |
| Edit (per line) | Open the line to type it or build it with buttons |
| ^ / v (per line) | Move the line up or down |
| X (per line) | Remove the line |
| Code box (in Edit) | The line, `name = expression` |
| Delete / Clear / Back (in Edit) | Remove the line, empty it, or return |

The lines sit in their own **Lines** section, five rows tall. The mouse wheel scrolls through them, and **Shift** + wheel (or a sideways swipe) slides long lines along so you can read them in full. The box beside the **Lines** heading hides the section to give the preview more room, and stays that way for every Gen panel until you show it again.

In Edit, operator, function and field-name buttons go in at the cursor. A function wraps the field just before the cursor, so clicking `rgdpe` then `log()` writes `log(rgdpe)`.

## Rules

- Lines run top to bottom, so a line can use the fields made above it.
- A line using a name the data already has **replaces** that field.
- Write field names with spaces or symbols in backticks: `` `GDP per head` ``.
- Only the functions below can be called. Python methods such as `x.round()` or `x.to_csv()` can't be used, so a line can only work on the data.

## What you can write

| Group | Buttons | Notes |
|---|---|---|
| Maths | `+ - * / ^2 ^ ( )` | `^` or `**` for powers |
| More | `// % log() exp() sqrt() abs()` | `log10` too. `log`, `log10` and `sqrt` give missing where they don't work, e.g. `log(0)` |
| Round | `int() round() floor() ceil()` | |
| Compare | `== != > < >= <=` | A condition gives 1 where true and 0 where false, and missing where a field it compares is missing |
| Logic | `and or not where() missing()` | `where(condition, a, b)` and `a if condition else b` pick row by row. `missing(x)` is 1 where x is missing |
| Panel | `lag() lead() diff() growth() by=` | Look back or forward a number of rows (1 unless set) within each group given by `by=` |
| Group | `mean() sum() std() min() max()` | Also `median` and `count`. A statistic of the whole field on every row, or of each group with `by=` |

## Function reference

| Function | Gives |
|---|---|
| `log(x)`, `ln(x)`, `log10(x)` | Natural or base-10 log; missing where x <= 0 |
| `sqrt(x)` | Square root; missing where x < 0 |
| `exp(x)`, `abs(x)` | e to the power x, absolute value |
| `int(x)`, `round(x)`, `floor(x)`, `ceil(x)` | Drop the decimals, round, round down, round up |
| `where(condition, a, b)` | a where the condition holds, else b; missing where the condition is missing |
| `missing(x)` | 1 where x is missing, else 0 |
| `float(x)`, `str(x)` | x as a number (missing if it isn't one), or as text |
| `lag(x, n=1, by=)` | The value n rows back |
| `lead(x, n=1, by=)` | The value n rows ahead |
| `diff(x, n=1, by=)` | x minus its lag |
| `growth(x, n=1, by=)` | The change on n rows back as a share: 0.05 is 5% growth |
| `mean`, `median`, `sum`, `std`, `min`, `max`, `count` `(x, by=)` | The statistic of the field (or of each group) on every row |
| `cumsum(x, by=)` | Running total |
| `pi`, `e`, `nan` | Constants; `nan` is a missing value |

## Examples

```
gdp_pc = rgdpe / pop
log_wage = log(median_weekly_wage)
post = year >= 2008
high_unemp = where(unemployment > 8, 1, 0)
growth_rate = growth(gdp_growth, by=region)
unemp_lag = lag(unemployment, 2, by=region)
region_mean = mean(unemployment, by=region)
demeaned = unemployment - mean(unemployment, by=region)
```

## Notes

- For `lag`, `lead`, `diff` and `growth`, [[Sort]] the rows by group and time first.
- Use `diff()` to difference an X or C field the [[ADF]] test says isn't stationary.

## See also

[[Convert]] · [[Sort]] · [[Filter]]
