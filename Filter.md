# Filter

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Keeps only the rows that match a condition, and lets you drop or rename fields on the way through.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Data | The rows that match the condition, without the dropped fields and with any renamed fields given their new names |

## Settings

| Setting | Options | Default |
|---|---|---|
| Condition | A condition on the incoming fields, e.g. `year >= 2021` | None: every row is kept |
| Keep / Drop (per field) | Whether the field comes out | Kept |
| Rename (per field) | A new name for the field | Its incoming name |
| Keep all / Drop all / Reset names | Act on every field at once | |

> **Status:** the panel doesn't yet have a box for typing the condition, so in the current version you can only keep, drop and rename fields here. A condition saved in a workflow file still applies, as in sample workflows 02 and 05 (see [[Sample Workflows]]), and the panel shows it. To keep rows by a condition in your own workflows, use [[Split]] with **Rows to Out 1: Condition** and take Out 1.

## Writing conditions

| Condition | Keeps |
|---|---|
| `year >= 2021` | Rows from 2021 on |
| `region == "London"` | One region |
| `unemployment > 5 and urban == 1` | Both must hold |
| `` `GDP per head` > 30000 `` | Field names with spaces or symbols go in backticks |

## Notes

- The condition uses the **incoming** field names, before any renaming here.
- A condition can compare fields and values, combine them with `and`, `or` and `not`, use `in [...]` and plain functions such as `abs(x)`. Methods such as `region.str.contains(...)` and `@` variables aren't allowed.
- Renaming a field upstream updates the condition to match.

## See also

[[Split]] · [[Select]] · [[Input Data]]
