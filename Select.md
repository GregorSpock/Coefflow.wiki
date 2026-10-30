# Select

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Keeps only the chosen columns of a table, in the order you choose them.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Data | The same rows with only the chosen columns, in the order they were chosen |

## Settings

| Setting | Options | Default |
|---|---|---|
| Keep (per field) | Keep the field. Fields come out in the order you click them, numbered in the panel. Click again to take it out | None chosen: the data passes through unchanged |
| Keep all | Choose every field, in the order they arrive | |
| Clear | Choose no fields, so the data passes through unchanged | |

The line at the top of the panel says how many fields are kept, and the preview shows the data as it will come out.

## Notes

- Taking a field out also takes it out of the settings of the modules downstream, such as a regression's variables.
- Fields that were never chosen stop reaching the modules downstream as soon as the first field is chosen. A module below that still uses one shows an error on the next run until its settings are changed.
- If a chosen field no longer arrives, for example after the input file changes, the run stops with a message naming it.
- To keep only some fields without reordering them, **Keep / Drop** in [[Filter]] or [[Input Data]] works too, and can rename them.

## See also

[[Filter]] · [[Split]]
