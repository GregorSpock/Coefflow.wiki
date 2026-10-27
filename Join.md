# Join

**Core module** · **Toolbar tab:** Clean · **Inputs:** 2 · **Outputs:** 1

Combines two tables side by side, matching rows on the key columns they share.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Left | A table sharing one or more key columns with Right |
| In 2 | Right | A table sharing one or more key columns with Left |
| Out 1 | Data | The rows of both tables side by side, matched on the key columns |

## Settings

| Setting | Options | Default |
|---|---|---|
| Key (per shared field) | Click **Key** on the fields to match on. **Clear** removes them all | None chosen: every shared field is a key |
| Relationship | 1:1 / M:1 / 1:M / M:M | M:1 |
| Rows kept | **Both** (only matched rows) / **Left** / **Right** / **All** | Both |

## Relationship

The relationship checks the keys are unique where they should be, and the run stops with an example if they aren't.

| Relationship | Left keys | Right keys | Typical use |
|---|---|---|---|
| 1:1 | Unique | Unique | Two tables about the same units |
| M:1 | May repeat | Unique | Adding region facts to many rows per region |
| 1:M | Unique | May repeat | The same, the other way round |
| M:M | May repeat | May repeat | Rarely what you want: every pairing is kept |

## Notes

- Fields both tables have that aren't keys are kept twice, with `_left` and `_right` added to their names.
- With panel data, use both the entity and the time field as keys (e.g. `region` and `year`).
- A chosen key missing from either table is skipped, so the workflow still runs if a file changes.

## See also

[[Split]] (By Fields with Both, to join back together) · [[Select]] · Sample workflow 08 in [[Sample Workflows]]
