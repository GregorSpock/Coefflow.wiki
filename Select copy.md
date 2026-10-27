# Select

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Keeps only the chosen columns of a table.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Data | The same rows with only the chosen columns |

## Settings

| Setting | Options | Default |
|---|---|---|
| Columns | The fields to keep, in the order to keep them | None: the data passes through unchanged |

> **Status:** Select has no settings panel yet, so a Select you place yourself passes the data through unchanged. Columns saved in a workflow file still apply, as in sample workflow 02 (see [[Sample Workflows]]). To keep only some fields in your own workflows, use **Keep / Drop** in [[Filter]] or [[Input Data]], or **By Fields** in [[Split]].

## Notes

- Fields left out don't reach the modules downstream, so they drop out of those modules' settings too.

## See also

[[Filter]] · [[Split]]
