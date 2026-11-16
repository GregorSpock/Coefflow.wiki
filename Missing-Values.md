# Missing Values

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Deals with missing values field by field. For each field choose drop (drop the rows where it is missing), mean, median or mode (fill with that statistic), value (fill with the value typed in the box), prev or next (carry the last or next value across), or interp (a straight line between the values either side).

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table with missing values, and optionally a field naming each group (G) for panel data |
| Out 1 | Data | The same table with each chosen field's missing values dropped or filled in, plus a field_missing flag for each filled field when Flag is on. A note says how many values were changed |

## Settings

| Setting | Options | Default |
|---|---|---|
| Method (per field) | drop / mean / median / mode / value / prev / next / interp | left as it is |
| G (per field) | Work each fill out within the groups this field names | none |
| Fill value | The value used by fields set to **value** | blank |
| Flag | Adds a 0/1 field such as `income_missing` for each filled field | Off |
| Clear | Clears every choice |  |

## How it works

Click G on a field naming each group, such as a country, to work each fill out within the group: for panel data sort the rows by group and time first, so prev, next and interp follow time. Flag adds a 0/1 field such as income_missing for each filled field, so a model can control for which values were filled in. The note says how many values were filled and how many rows dropped.

## Reading the results

| Result | Meaning |
|---|---|
| drop | Drops the rows where the field is missing |
| mean, median, mode | Fills with that statistic of the field (within each group, with G) |
| prev, next | Carries the last or next value across the gap |
| interp | A straight line between the values either side |
| Note | Says how many values were filled and how many rows were dropped |

## Example

```
Input Data ──► Sort (region, year) ──► Missing Values (G = region, interp) ──► Fixed Effects
```

## Notes

- For panel data, sort by group and time first so prev, next and interp follow time.
- Model modules drop rows with a missing value in any chosen field by themselves; use this module when you would rather fill them or know how many there are.
- With **Flag** on, a model can control for which values were filled in.

## See also

[[Sort]] · [[Filter]] · [[Gen]]
