# Using a Module

Every module page in this wiki uses the same headings. This page explains the terms they use.

## Ports

- **In 1, In 2, ...** are a module's inputs, on its left. Each takes a table from another module's output.
- **Out 1, Out 2, ...** are its outputs, on its right. Each can feed any number of other modules, such as Output Data to save it.
- A module with **no inputs** (Input Data, every distribution) makes its own table.
- Open the module's panel to see what each port expects or gives.

## The panel

Click a module to open its panel. Most panels need the workflow to have **run once** so they know the input's fields; until then they say *Run the workflow to load the variables*.

## Roles

Model modules list each field of the input with a row of letter buttons. Click a letter to give the field that role; click it again to clear it. Some roles take one field (Y), others take any number (X, C).

| Letter | Role | Used by |
|---|---|---|
| Y | Dependent variable / outcome | Most models, ACF/PACF, Scatter |
| X | Independent variable of interest | Most models, Scatter |
| C | Control (exogenous covariate) | Most models |
| Skip | Left out of the search for controls | Auto OLS |
| En | Endogenous variable | IV 2SLS |
| Z | Instrument | IV 2SLS |
| R | Running variable | RDD |
| R | Residual column | Durbin-Watson |
| D | Treatment (0/1) | RDD (fuzzy), DiD (TWFE, Event study) |
| G | Group: the column naming each series | ARIMAX, Auto ARIMAX, ACF/PACF, ADF, Durbin-Watson |
| G | Treated group (0/1) | DiD (2x2) |
| P | Post period (0/1) | DiD (2x2) |
| Cat | Category field | Bar Chart, Pie Chart |
| E | Entity | Fixed Effects, Random Effects, DiD (TWFE, Event study) |
| T | Time | Time series modules, Fixed Effects, Random Effects, DiD (TWFE, Event study) |

Text fields given an X or C role enter the model as dummies.

## Keep, Drop and Rename

[[Input Data]] and [[Filter]] list each field with **Keep** and **Rename** buttons, plus **Keep all**, **Drop all** and **Reset names**. A field renamed or dropped here is renamed or dropped in the settings of every module downstream too.

## Standard errors

- **Robust: On / Off** switches heteroscedasticity-robust (HC1) standard errors. In Fixed and Random Effects it clusters by entity.
- **Cluster** chooses a field to cluster the standard errors by (that field then leaves the role list).
- Significance stars follow the p value levels in **Settings > Configure**.

## The Set box

Some modules take a line of text of the form `name = value, name = value`, for example `cutoff = 50, bandwidth = auto` (RDD) or `mean = 100, sd = 15` (Normal). Separate settings with commas or semicolons. Anything you leave out takes its default, and a mistake is explained in the panel's note.

## Show buttons

Modules with several outputs or a chart have **Show** buttons (for example *Coefficients / Means / Chart*). They only change what the panel displays; every output is still produced.

## Next series

Time series modules ([[ARIMAX]], [[Auto ARIMAX]], [ACF/PACF](ACF-PACF), [[ADF]]) work on one series at a time. When a **G** field names several series, **Next series** steps through them.

## Help

The **?** on a module shows its built-in description. Its wiki page or section starts with the same summary and goes into more detail.
