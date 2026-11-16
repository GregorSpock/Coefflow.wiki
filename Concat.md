# Concat

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1+ · **Outputs:** 1

Stacks tables on top of each other, matching fields by name. Connect a table to the empty input at the bottom and a new one appears, so you can keep adding tables; In 1's rows come first.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1, In 2, ... | Tables | Any tables to stack on top of each other, one per input. In 1's rows come first, then In 2's and so on |
| Out 1 | Data | The rows of every input, one table after another, with the fields matched by name |

## Settings

| Setting | Options | Default |
|---|---|---|
| All fields / Shared fields | Keep every field any table has (empty where a table lacks it), or only those every table has | All fields |
| Source column | Adds a column saying which input each row came from | Off |
| Drop repeats | Takes out rows that repeat an earlier one | Off |

## How it works

All fields keeps every field any table has, leaving it empty for the rows of tables without it; Shared fields keeps only those every table has. Source column adds a column saying which input each row came from, and Drop repeats takes out rows that repeat an earlier one.

## Example

```
Input Data (2023.csv) ──► Concat In 1
Input Data (2024.csv) ──► Concat In 2 ──► OLS
```

## Notes

- **Growing inputs:** connect a table to the empty input at the bottom and a new one appears. In 1's rows come first.
- Fields are matched by name, so rename them upstream if the tables call the same thing different names.
- To put tables side by side on a key rather than stack them, use [[Join]].

## See also

[[Join]] · [[Split]] · [[Pivot]]
