# What's New

## v0.3.1

New Windows launchers for v0.3: `Coefflow.exe` and `CoefflowInstaller.exe`. Nothing else in the app has changed.

- **`Coefflow.exe` starts a fresh install again.** The v0.3.0 launcher was still the v0.2.0 one, which looked for a package Coefflow no longer uses, so on a computer that had never had Coefflow it could not get past installing the packages.
- **It says why if Coefflow can't open.** If the app closes as soon as it starts, the launcher shows the error and what to try, rather than nothing appearing.
- **It says what it is downloading.** The first start downloads about 250 MB of packages, and the window now says so.
- **`CoefflowInstaller.exe` no longer stops at changed files.** Opening a sample workflow used to be enough to block the next update. Now any of Coefflow's own files you have changed that an update replaces are listed, copied to a `backup` folder inside the Coefflow folder once you agree, and the update carries on.
- **It shows versions**, such as *from v0.2.0 to v0.3.1*, and says when an update changes the packages, as the next start then takes longer.

### If the update to v0.3 is refused

The installer in your Coefflow folder is the old one until the update has gone through, so it can still stop with *Your local changes to the following files would be overwritten*. If it does, download the new [`CoefflowInstaller.exe`](https://github.com/GregorSpock/Coefflow/raw/main/CoefflowInstaller.exe) from GitHub and run that instead: it finds your copy and updates it.

## v0.3.0

The biggest release so far: a new window, 20 new core modules, and a way to run workflows without the window.

### Before you update

- **The packages changed.** The window is now drawn with Qt (PySide6) rather than pygame. `Coefflow.exe` installs the new packages the first time it runs after updating; from source, run `pip install -r requirements.txt` again.
- **The window opens maximised** rather than full screen. **F11** or **Settings > Fullscreen** fills the screen.
- **Modules are deleted with the Delete key** (or right-click > Delete), not by dragging them onto the toolbar.
- **Add-on packs you wrote yourself** still load if they only use panels and tables. A pack that draws its own chart with pygame needs its drawing code moved to the new painter: see [[Writing an Add-on]].
- Workflows saved by earlier versions open as before.

### The window

- **Runs no longer freeze the app.** A run works on its own thread, with a **Stop** button.
- **Only what changed is run.** Modules whose settings and inputs are the same as last time keep their results. **Shift + Run** works everything out again, and right-click > **Run to here** runs up to one module.
- **Undo and redo** for every change, including settings changed in a panel.
- **Copy, cut, paste and duplicate**, between workflows too, and **selecting several modules** to move or delete together.
- **Typed ports.** A port carries a table or a fitted model, model ports are drawn in their own colour, and a connection that would hand a module something it can't use is refused with the reason.
- **View data**: a window for looking through every table a module was given and gave back, with sorting, search, a condition, a summary of every column and export.
- Results tables scroll properly and sort by a click on a heading; the panel can be resized; hovering over a port says what it carries.

See [[Using a Module]] for all of these.

### New core modules

| Tab | New |
|---|---|
| Input/Output | [[Database]], [[Online Data]] |
| Clean | [[Group By]], [[Pivot]], [[Concat]], [[Missing Values]], [[Dates]] |
| More Reg. (new tab) | [[Count]], [[Tobit]], [[Heckman]], [[Quantile Reg]] |
| Time Series | [[VAR]], [[VECM]], [[Cointegration]], [[GARCH]], [[TS Filter]] |
| Cross Sect. | [[Dynamic Panel]] |
| Tests (new tab) | [[Diagnostics]], [[Wald Test]], [[Bootstrap]] |

### Changes to existing modules

- **[[Input Data]]** reads Stata, SPSS, SAS, Parquet, Feather, JSON, gretl, OpenDocument and SQLite files as well as CSV and Excel, and steps through a workbook's sheets.
- **[[Output Data]]** saves Stata, Parquet, JSON and LaTeX as well as CSV and Excel.
- **[[OLS]]** has Newey-West **HAC** standard errors for time series.
- **[[ARIMAX]]** fits seasonal (SARIMA) models.
- **[[Forecast]]** takes Count, Tobit and Quantile Reg models.
- **[Reg Table](Tables#reg-table)** exports to LaTeX as well as Excel.

### Without the window

`python main.py run analysis.confw` runs a saved workflow from a terminal, a script or a scheduler. See [[Command Line]].

### Under the bonnet

- Modules no longer depend on the window, so every one can be run and tested with no screen.
- A test suite of nearly 400 tests checks the estimators against NIST's certified results and textbook formulas, every sample workflow against stored results, and the window itself.

## v0.2.0

- The **Psych** add-on pack: t-tests, ANOVA, post hoc and rank tests, correlations, Cronbach's alpha, scale scores, factor analysis and mediation. See [[Psych]].
- **Chart settings**: every chart's title, labels, scales and colours can be changed, and it can be saved as a PNG.

## v0.1.1.1

- UI hotfix, the Retro, Dark and Light themes, a scrolling toolbar and support for Python 3.14.

## v0.1.1

- [[Line Chart]], panels for [[Select]] and [[Gen]], and workflow files that record the version that saved them.
