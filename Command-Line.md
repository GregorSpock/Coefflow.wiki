# Command Line

A saved workflow can be run without the window: from a terminal, a script, a scheduler or a CI job. Nothing is drawn, so it works on a server with no screen.

```bash
python main.py run analysis.confw
```

With no command, `python main.py` opens the app as usual.

## Commands

| Command | Does |
|---|---|
| `python main.py run FILE.confw` | Runs the workflow, saving whatever its [[Output Data]] modules save |
| `python main.py check FILE.confw` | Opens the workflow and lists its modules, connections and any problems, without running it |
| `python main.py modules` | Lists every module, core and from loaded add-ons |
| `python main.py --version` | Prints the version |
| `python main.py run --help` | Lists every option |

## Options for run

| Option | Does |
|---|---|
| `--export FOLDER` | Also saves every module's outputs to the folder, named like `3_OLS_out1.csv` |
| `--format KIND` | The file type for `--export`: `csv` (the default), `xlsx`, `dta`, `parquet`, `json` or `tex` |
| `--set ID.SETTING=VALUE` | Changes one module's setting for this run only. Can be given more than once |
| `--only ID` | Runs only this module and the ones it needs. Can be given more than once |
| `--show ID` | Prints this module's outputs when the run ends. Can be given more than once |
| `--quiet` | Prints only errors and the summary |

**ID** is the module's number, shown after `#` in its panel's title and listed by `check`.

## Examples

Run a workflow and keep every table it makes:

```bash
python main.py run analysis.confw --export results
```

Run the same analysis on another file, with HAC errors on module 3:

```bash
python main.py run analysis.confw --set 1.path=data2024.csv --set 3.hac=true
```

See what a workflow holds before running it:

```bash
python main.py check analysis.confw
```

## Setting values

`--set` reads the value as JSON where it can, and as plain text otherwise:

| Written | Becomes |
|---|---|
| `3.robust=true` | on |
| `4.share=80` | the number 80 |
| `2.independent=["gdp_growth","inflation"]` | a list of fields |
| `1.path=data2024.csv` | text. A `path` or `folder` is taken from the folder you run the command in |

The names of a module's settings are those in its saved workflow file, which is plain JSON: open the `.confw` in a text editor to see them.

## What it prints, and exit codes

A run prints a line per module as it finishes, then a summary:

```
Running analysis.confw: 4 modules
  ok     #1 Input Data
  ok     #2 OLS
  ok     #3 Output Data
  ok     #4 Scatter
4 of 4 modules worked, 0 failed, in 0.4s
```

| Exit code | Means |
|---|---|
| 0 | Every module worked |
| 1 | At least one module failed. Its error is printed |
| 2 | The workflow couldn't be opened, or an option was wrong |

So a script or scheduled job can tell whether the run worked.

## Notes

- A [[Database]] server's password comes from the `COEFFLOW_DB_PASSWORD` environment variable, as it is never saved in the workflow.
- [[Online Data]] downloads when the workflow runs, so it needs an internet connection. A free FRED key can be given in `FRED_API_KEY`.
- Charts aren't drawn from the command line; the tables behind them are still made and can be exported.
- Add-on packs in the `addons/` folder are loaded as in the app.

## See also

[[Installing Coefflow]] · [[Output Data]] · [[Sample Workflows]]
