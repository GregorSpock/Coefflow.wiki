# Using a Module

Every module page in this wiki uses the same headings. This page explains the terms they use, and how the canvas, running and viewing data work.

## The canvas

| To... | Do this |
|---|---|
| Place a module | Drag it from the toolbar onto the canvas, or double-click it to place it in the middle |
| Open a module's settings | Click it |
| Move a module | Drag it. With several selected, they all move |
| Select several modules | **Shift** + drag the background to draw a box, **Ctrl** + click to add one, **Ctrl+A** for all |
| Delete modules or lines | Select them and press **Delete**, or right-click > **Delete** |
| Connect two modules | Drag from an output port to an input port |
| Remove or move a line | Drag it away from its input end, or click the line and press **Delete** |
| Undo / redo | **Ctrl+Z** / **Ctrl+Y**. Every change can be undone, including settings changed in a panel |
| Copy / cut / paste / duplicate | **Ctrl+C** / **Ctrl+X** / **Ctrl+V** / **Ctrl+D**. Copies keep their settings and the lines between them, and can be pasted into another workflow |
| Move around / zoom | Drag the background / scroll the mouse wheel. **Fit** in the bottom right shows the whole workflow |
| Learn what a module does | Click its **?**, on the toolbar or on the canvas |
| See what a port carries, or why a module failed | Hover over the port or the module |

Right-clicking a module gives **Open settings**, **Run to here**, **View data**, **Help**, and the copy and delete commands.

## Ports

- **In 1, In 2, ...** are a module's inputs, on its left. Each takes a table from another module's output.
- **Out 1, Out 2, ...** are its outputs, on its right. Each can feed any number of other modules, such as Output Data to save it.
- A module with **no inputs** (Input Data, Database, Online Data, every distribution) makes its own table.
- A module whose inputs are marked **1+** ([[Concat]], [Reg Table](Tables#reg-table)) grows a new empty input each time one is connected.
- Open the module's panel and its **Inputs & Outputs** section to see what each port expects or gives, or hover over a port.

### Table ports and model ports

A port carries one of two things, and is coloured to show which:

| Port | Carries | Found on |
|---|---|---|
| **Table** | Any table of data | Most ports |
| **Model** (drawn in the accent colour) | The coefficient table of a fitted model, together with the details of the fit | Out 1 of every regression, and the inputs of [[Forecast]], [[Hausman]], [[Diagnostics]], [[Wald Test]], [[Bootstrap]] and [Reg Table](Tables#reg-table) |

A model is still a table, so a model output can go anywhere a table can, such as [[Output Data]]. The other way round is refused: an input that needs a model won't take a plain table, and the status bar says why. Modules that need the model **connected directly** say so on their page: putting a [[Filter]] between them loses the fit.

## Running

- **Run** (or **F5**) runs the workflow. It works on its own thread, so the window stays in use, and the button becomes **Stop** (or **Esc**), which ends the run once the module being worked on has finished.
- **Only what changed is run.** A module whose settings, data file and inputs are the same as last time keeps its results, so changing one setting reruns that module and the ones below it. The status bar says how many ran and how many were kept.
- **Shift + Run** (or **Shift+F5**) works everything out again.
- **Run to here**, on a module's right-click menu, runs only that module and the ones it depends on.
- A module's border shows how it went: the theme's *done* colour when it worked, red when it failed, dashed while it is running. A module you change after it has run goes back to the plain border, as its results are out of date.
- The workflow can't be edited while it runs, though you can still move around and zoom.
- [[Output Data]], [[Database]] servers and random samples with no seed run again every time, as their results can't be kept.

## The panel

Click a module to open its panel beside the canvas. Drag the edge between them to resize it, and **X** or **Esc** closes it. Most panels need the workflow to have **run once** so they know the input's fields; until then they say *Run the workflow to load the variables*.

The results table in a panel can be sorted by clicking a column's heading, which never changes the data itself.

## View data

**View data**, at the top of a panel or on a module's right-click menu, opens every table the module was given and gave back in its own window:

- every row, sorted by clicking a heading;
- a **search** box, and a **condition** such as `year >= 2010 and region == 'London'`, to narrow the rows;
- a **summary of every column**: its type, how many values are present and missing, how many are distinct, and its mean, spread and range;
- the **most common values** of the column chosen;
- **Copy** to put the rows shown on the clipboard, **Save rows...** to save them to a file, and **Refresh** to show the module's tables as they are now.

Any number can be open at once, and each stays open while you edit the workflow.

## Roles

Model modules list each field of the input with a row of letter buttons. Click a letter to give the field that role; click it again to clear it. Some roles take one field (Y), others take any number (X, C).

| Letter | Role | Used by |
|---|---|---|
| Y | Dependent variable / outcome | Most models, ACF/PACF, Scatter |
| X | Independent variable of interest | Most models, Scatter |
| C | Control (exogenous covariate) | Most models |
| Skip | Left out of the search for controls | Auto OLS |
| En | Endogenous variable | IV 2SLS |
| N | A field that may be endogenous | Dynamic Panel |
| Z | Instrument | IV 2SLS |
| Z | Fields that predict selection, or an excess zero | Heckman, Count |
| S | Who is selected (0/1) | Heckman |
| E | Exposure | Count |
| R | Running variable | RDD |
| R | Residual column | Durbin-Watson |
| D | Treatment (0/1) | RDD (fuzzy), DiD (TWFE, Event study) |
| G | Group: the column naming each series or group | Time series modules, Group By, Missing Values, Bootstrap, Durbin-Watson |
| G | Treated group (0/1) | DiD (2x2) |
| P | Post period (0/1) | DiD (2x2) |
| Cat | Category field | Bar Chart, Pie Chart |
| E | Entity | Fixed Effects, Random Effects, Dynamic Panel, DiD (TWFE, Event study) |
| T | Time | Time series modules, panel modules, Bootstrap, Dates, DiD (TWFE, Event study) |
| I, C, V | Id, column and value fields | Pivot |

Text fields given an X or C role enter the model as dummies.

## Keep, Drop and Rename

[[Input Data]] and [[Filter]] list each field with **Keep** and **Rename** buttons, plus **Keep all**, **Drop all** and **Reset names**. A field renamed or dropped here is renamed or dropped in the settings of every module downstream too.

## Standard errors

- **Robust: On / Off** switches heteroscedasticity-robust (HC1) standard errors. In Fixed and Random Effects it clusters by entity.
- **Cluster** chooses a field to cluster the standard errors by (that field then leaves the role list).
- **HAC: On / Off**, in [[OLS]], switches Newey-West standard errors for time series, robust to autocorrelation as well.
- Significance stars follow the p value levels in **Settings > Configure**.
- For standard errors that don't lean on any formula, see [[Bootstrap]].

## The Set box

Some modules take a line of text of the form `name = value, name = value`, for example `cutoff = 50, bandwidth = auto` (RDD) or `mean = 100, sd = 15` (Normal). Separate settings with commas or semicolons. Anything you leave out takes its default, and a mistake is explained in the panel's note.

## Show and View buttons

Modules with several outputs or a chart have **Show** or **View** buttons (for example *Coefficients / Means / Chart*, or *View: Table / Chart*). They only change what the panel displays; every output is still produced.

## Charts

Every chart has two buttons beside its heading:

- **Settings** opens the chart's own settings in place of the module's: its title and axis labels, the ends of each axis, the number of ticks, the sizes of its text, points and lines, grid lines and the key, and every colour. **Print colours** sets colours that suit a white page, and **Reset** goes back to the automatic look. They are saved with the workflow.
- **Export PNG** saves the chart as a picture, at the size set in its settings.

## Next series

Time series modules ([[ARIMAX]], [[Auto ARIMAX]], [ACF/PACF](ACF-PACF), [[ADF]], [[VAR]], [[VECM]], [[Cointegration]], [[GARCH]]) work on one series at a time. When a **G** field names several series, **Next series** steps through them.

## Keyboard shortcuts

| Keys | Does |
|---|---|
| **Ctrl+S** / **Ctrl+Shift+S** / **Ctrl+O** | Save / save as / open |
| **Ctrl+T** or **Ctrl+N** / **Ctrl+W** | New workflow / close the one on show |
| **Ctrl+Z** / **Ctrl+Y** | Undo / redo |
| **Ctrl+C** / **Ctrl+X** / **Ctrl+V** / **Ctrl+D** | Copy / cut / paste / duplicate |
| **Ctrl+A** / **Delete** | Select all / delete what is selected |
| **F5** / **Shift+F5** / **Esc** | Run what changed / run everything / stop the run or close the panel |
| **F11** | Full screen |

## Help

The **?** on a module shows its built-in description. Its wiki page or section starts with the same summary and goes into more detail.
