# Using a Module

Every module page in this wiki uses the same headings. This page explains the terms they use.

## Ports

- **In 1, In 2, ...** are a module's inputs, on its left. Each takes a table from another module's output.
- **Out 1, Out 2, ...** are its outputs, on its right. Each can feed any number of other modules, such as Output Data to save it.
- A module with **no inputs** (every distribution) makes its own table from its settings.
- Hover a port, or open the module's panel, to see what it expects or gives.

## The panel

Click a module to open its panel. Most panels need the workflow to have **run once** so they know the input's fields; until then they say *Run the workflow to load the variables*.

## Roles

Model modules list each field of the input with a row of letter buttons. Click a letter to give the field that role; click it again to clear it. Some roles take one field (Y), others take any number (X, C).

| Letter | Role | Used by |
|---|---|---|
| Y | Dependent variable / outcome | Most models |
| X | Independent variable of interest | Ordered models, Ordinal Assoc |
| C | Control (exogenous covariate) | Most models |
| En | Endogenous variable | IV 2SLS |
| Z | Instrument | IV 2SLS |
| R | Running variable | RDD |
| D | Treatment (0/1) | RDD (fuzzy), DiD (TWFE, Event study) |
| G | Treated group (0/1) | DiD (2x2) |
| P | Post period (0/1) | DiD (2x2) |
| E | Entity | DiD (TWFE, Event study) |
| T | Time | DiD (TWFE, Event study) |

Text fields given an X or C role enter the model as dummies.

## Standard errors

- **Robust: On / Off** switches heteroscedasticity-robust (HC1) standard errors.
- **Cluster** chooses a field to cluster the standard errors by (that field then leaves the role list).
- Significance stars follow the p value levels in **Settings > Configure**.

## The Set box

Some modules take a line of text of the form `name = value, name = value`, for example `cutoff = 50, bandwidth = auto` (RDD) or `mean = 100, sd = 15` (Normal). Separate settings with commas or semicolons. Anything you leave out takes its default, and a mistake is explained in the panel's note.

## Show buttons

Modules with several outputs or a chart have **Show** buttons (for example *Coefficients / Means / Chart*). They only change what the panel displays; every output is still produced.

## Help

The **?** on a module shows its built-in description, which matches the summary at the top of its wiki section.
