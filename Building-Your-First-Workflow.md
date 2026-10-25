# Building Your First Workflow

This guide takes you from an empty canvas to a working regression, its saved results and a residual plot, in about ten minutes. It uses the sample data built into the app, so you don't need a file of your own.

**The question:** across UK regions, does faster GDP growth go with lower unemployment, once inflation and the bank rate are taken into account?

The pictures use the **Normal** theme. Pick it with the theme button at the bottom of the start screen, or later with **Settings > Theme**.

---

## 1. Start the app

On the start screen, click **Start**. Leave **Load all modules: On**: every module loads before the app opens, so nothing pauses the first time you use it.

## 2. Find your way around

![The Econometryx screen: toolbar, workflows strip, canvas, panel and zoom buttons](images/screen-layout.svg)

| Part | What it does |
|---|---|
| **Top row** | Tabs that group the modules (File, Input/Output, Clean, Base Reg., Time Series, Cross Sect., Graph, plus any add-on tabs). **Settings**, **Run** and **Exit** sit on the right |
| **Second row** | The modules of the open tab. Each has a **?** that shows what it does |
| **Workflows strip** | One small tab per open workflow. The arrow box at the top right of the canvas shows or hides it |
| **Canvas** | Where you build the workflow. Scroll the mouse wheel to zoom, and drag empty space to move around |
| **Panel** | Opens on the right when you click a module, with its settings and results. **X** closes it |
| **+ / -** | Zoom buttons, with the zoom level beside them |

A workflow is a set of **modules** joined by **lines**. Data flows along the lines from left to right: each module takes in tables, does one job, and passes tables on.

## 3. Add the data

1. Click the **Input/Output** tab.
2. Drag **Input Data** from the second row onto the left of the canvas and let go.

With no file chosen, Input Data uses the built-in sample: 600 rows of UK regions by year, with fields such as `region`, `year`, `unemployment`, `gdp_growth`, `inflation` and `bank_rate`. To use your own data later, click the module and choose **Select** to pick a CSV or Excel file.

## 4. Add a regression

1. Click the **Base Reg.** tab.
2. Drag **OLS** onto the canvas, to the right of Input Data.

## 5. Connect them

![Drag from an output port to an input port](images/connect-modules.svg)

Outputs are the dots on the **right** of a module, inputs the dots on the **left**.

1. Press the mouse on Input Data's output dot.
2. Drag to OLS's input dot and let go.

A line now joins them. OLS has two outputs: **Out 1**, the coefficient table, and **Out 2**, the data with fitted values and residuals. The order matters, so open a module's panel to see what each port gives.

**To undo a line:** grab it at the input end and drag it away (or to another input). Lines can't loop back on themselves.

## 6. Run it once

Click **Run** at the top right.

![Border colours: light blue not run, green ran, red failed](images/node-status.svg)

Each module's border shows how it went:

- **Green:** it ran without problems. Input Data should be green.
- **Red:** it failed. OLS will be red, as it doesn't know which variable to explain yet. That's expected.

This first run also tells OLS which fields arrive from Input Data, so its panel can list them.

## 7. Set up the regression

Click **OLS** (a click, not a drag) to open its panel.

![The OLS panel with Y, X and C chosen and Robust on](images/ols-panel.svg)

Each field has a row of role buttons. Click a letter to give the field that role, and click it again to clear it:

| Field | Role | Meaning |
|---|---|---|
| `unemployment` | **Y** | The variable to explain |
| `gdp_growth` | **X** | The variable you're interested in |
| `inflation`, `bank_rate` | **C** | Controls: held fixed so they don't muddy the X effect |

Then click **Robust: Off** to switch it **On**. This gives standard errors that stay valid when the spread of the errors isn't constant.

Click **Run** again. OLS turns green and the panel fills with the results.

## 8. Read the results

At the top of the results:

- **R squared:** the share of the variation in unemployment the model explains.
- **N:** the number of rows used.
- **Breusch-Pagan p:** below 0.05 means the spread of the errors isn't constant, which is why you switched Robust on.

Then one row per term:

| Column | Read it as |
|---|---|
| `coefficient` | The change in unemployment for a one point rise in that variable, holding the others fixed. A negative `gdp_growth` coefficient means faster growth goes with lower unemployment |
| `std_error` | How uncertain the coefficient is |
| `p_value` | How likely a coefficient this far from zero would be if the true effect were zero |
| `stars` | One star per significance level the p value is below (set in **Settings > Configure**) |

## 9. Save the results and look at the residuals

![The finished workflow: Input Data to OLS, with Out 1 to Output Data and Out 2 to Scatter](images/first-workflow.svg)

**Save the coefficients:**

1. From **Input/Output**, drag **Output Data** onto the canvas, right of OLS.
2. Connect OLS's **Out 1** (the top output) to Output Data's input.
3. Click Output Data. Choose a **Folder**, type a **File name** such as `coefficients`, and leave the type on **CSV** (click it for **XLSX**).

**Check the residuals:**

1. From **Graph**, drag **Scatter** onto the canvas.
2. Connect OLS's **Out 2** (the bottom output) to Scatter's input.
3. Click **Run**, then click Scatter. Choose **X** for `fitted` and **Y** for `residual`.

A shapeless cloud is good. A fan shape means the errors spread out as the fitted values grow, and the note under the chart tells you if that's significant.

Every module should now be green, and the coefficients are saved in your folder. Output Data writes the file again on every run.

## 10. Save the workflow

Click **File > Save** (or press **Ctrl+S**) and choose where to save it. Workflows are saved as `.ectyx` files and can be opened again with **File > Open** (**Ctrl+O**).

- The file keeps the modules, lines and settings, but **not the results**. Click **Run** after opening a workflow to see them again.
- An unsaved workflow is kept safe while the app is open, and you are asked to save it when you close its tab or exit.
- **File > New** opens another workflow in a new tab on the workflows strip.

---

## Going further

Once the basics feel natural, grow the workflow. This one makes a new field, holds back a fifth of the rows, and checks how well the model predicts them:

![Input Data to Gen to Split; Split Out 1 to OLS, then OLS and Split Out 2 into Forecast, then Output Data](images/extended-workflow.svg)

1. **[[Gen]]** makes `log_house = log(house_price_k)`, a new field to use as a control.
2. **[[Split]]** with **Share** `80` and **Shuffle** on sends 80% of the rows to Out 1 (training) and the other 20% to Out 2 (test).
3. **[[OLS]]** is fitted on the training rows only.
4. **[[Forecast]]** takes the coefficients (OLS Out 1) in In 1 and the test rows (Split Out 2) in In 2. The test rows still have `unemployment`, so it reports the forecast error (RMSE) for data the model never saw.
5. **[[Output Data]]** saves the forecasts.

## Handy moves

| To... | Do this |
|---|---|
| Move a module | Drag it |
| Open a module's settings | Click it |
| Delete a module | Drag it up onto the toolbar and let go. Its lines go with it |
| Remove or move a line | Drag it away from its input end |
| Learn what a module does | Click its **?**, on the toolbar or on the canvas |
| See what a port takes or gives | Open the module's panel: its ports are listed with what each holds |
| Zoom | Mouse wheel over the canvas, or **+** / **-** |
| Move around the canvas | Drag empty space |
| Work on several workflows | **File > New** or **File > Open**, then switch on the workflows strip |

## When something goes red

Click the red module: its panel shows **Last run error** and what went wrong. Common causes:

| Message or symptom | Fix |
|---|---|
| *Missing input* | A required input has no line into it, or the module feeding it failed. Fix the first red module upstream first |
| *Run the workflow to load the variables* | Click **Run** once so the module learns its input's fields |
| A number field can't be Y, or turns into lots of dummies | It's stored as text, such as `1,250` or `45%`. Turn it into numbers with **[[Convert]]** (Number) |
| *Columns not in the data* | A field was renamed or dropped upstream. Pick the field again in this module |
| A model drops a lot of rows | Rows with any missing value in the chosen fields are left out. Check N in the results |

## Next steps

- **[[Core Modules]]**: every built-in module, with its own page.
- **[[Using a Module]]**: roles, standard errors and other things module pages refer to.
- **[[Add-ons]]**: extra modules, from causal inference to journal-style regression tables.
<img width="760" height="260" alt="connect-modules" src="https://github.com/user-attachments/assets/097a6f8e-7017-4bf0-957c-b9b75bc73afb" />
<img width="1120" height="320" alt="extended-workflow" src="https://github.com/user-attachments/assets/b9f5773b-1e4c-4ac0-8c32-fcd110b6e00e" />
<img width="860" height="280" alt="first-workflow" src="https://github.com/user-attachments/assets/94721230-4ecb-48f3-a7eb-2d9e9719a400" />
<img width="760" height="200" alt="node-status" src="https://github.com/user-attachments/assets/92f5b51e-4f3b-40b7-af59-c6963d7c600b" />
<img width="560" height="520" alt="ols-panel" src="https://github.com/user-attachments/assets/e160925b-9567-4931-a190-4758ada15eeb" />
<img width="1000" height="600" alt="screen-layout" src="https://github.com/user-attachments/assets/50aab429-e5ec-4365-b97e-00ecec34cdd1" />
