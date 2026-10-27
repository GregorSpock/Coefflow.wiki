# Sort

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Sorts the rows by one or more fields.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Data | The same rows, sorted by the chosen fields in the order they were chosen |

## Settings

| Setting | Options | Default |
|---|---|---|
| Direction (per field) | **A-Z / Z-A** compare values as text, ignoring case. **0-9 / 9-0** compare them as numbers, with values that aren't numbers going last. Click the chosen one again to stop sorting by the field | Not sorted |
| Clear | Stop sorting by every field | |

The panel numbers the fields in the order they are used: `1. region`, `2. year`.

## Notes

- Fields are sorted in the order you choose them, so later fields only break ties.
- Missing values go last.
- Sort panel data by entity then time (`region` A-Z, then `year` 0-9) before using `lag`, `lead`, `diff` or `growth` in [[Gen]].

## See also

[[Gen]] · [[ARIMAX]]
