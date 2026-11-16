# Output Data

**Core module** · **Toolbar tab:** Input/Output · **Inputs:** 1 · **Outputs:** 0

Saves the table it receives as a CSV, Excel, Stata, Parquet, JSON or LaTeX file.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table, saved as it arrives |

## Settings

| Setting | Options | Default |
|---|---|---|
| Folder | The folder to save in | Not chosen |
| File name | The name without its extension | `output` |
| File type | CSV / Excel / Stata / Parquet / JSON / LaTeX (click to step) | CSV |

## Notes

- If no folder is chosen, nothing is saved: the data is only printed to the terminal, when Coefflow was started with `python main.py`.
- **LaTeX** saves a booktabs table ready to `\input` into a paper, which needs `\usepackage{booktabs}`. For side-by-side regression tables, use [Reg Table](Tables#reg-table)'s **Export LaTeX** instead.
- **Stata** needs short plain field names, so names are tidied to suit.
- A folder that doesn't exist yet is made when the workflow runs.
- The file is written every time the workflow runs, replacing the previous one, even when nothing else had to run again.
- Row numbers are not saved.
- Connect any output to it: a cleaned table, a coefficient table (Out 1 of a model) or a test result.

## See also

[[Input Data]] · [Reg Table](Tables#reg-table) for formatted regression tables in Excel or LaTeX · [[Command Line]] to save every module's outputs at once
