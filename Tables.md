# Tables

**Pack:** Tables · **Version:** 0.1.0 · **Toolbar tab:** Tables

Publication-style tables made from other modules' results.

| Module | Use it to |
|---|---|
| [Reg Table](#reg-table) | Put several regressions side by side, laid out like an economics journal's, and export to Excel or LaTeX |

---

## Reg Table

Puts the coefficient tables (Out 1) of any number of regressions side by side in one table laid out like the AER or QJE.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1, In 2, ... | Models *(model port)* | The coefficient table (Out 1) of a regression such as OLS, Logit, Count, Fixed Effects, IV 2SLS or Ologit. In 1 becomes column (1), In 2 column (2), and so on |
| Out 1 | Table | The table as text: a column per model with each coefficient and its stars above its standard error, then the fit statistics |

**Growing inputs:** Reg Table starts with one empty input. Connect a model to it and a new empty input appears below, so you can keep adding models. Only In 1 is required.

**Reordering:** drag a model's line off its input and drop it on another input: it goes in there and the models below move down one. Drop it on empty canvas to take it out; the inputs below move up to close the gap.

### Settings

| Setting | Options | Default |
|---|---|---|
| Below each coefficient | **SE** (standard error) / **t** (t statistic) | SE |
| Brackets | `( )` / `[ ]` | `( )` |
| Decimal places | 3 / 2 / 4 | 3 |
| Constant | Show / Hide (shown last when on) | Show |
| Controls (C) | **List** each control / **Y/N** fold them into one *Controls: Yes / No* row / **Adv** choose term by term | List |
| Edit | Rename the title, note, column headings, dependent variables, model names and any row label | defaults |
| Export | Choose an Excel file to save to | not saved |
| Export LaTeX | Choose a `.tex` file to save to | not saved |

### Layout of the table

1. Each column is headed by its number, the dependent variable and the model.
2. Each variable's coefficient with its significance stars, and its standard error (or t) underneath.
3. The constant, last.
4. Observations, then whichever of R squared, adjusted, within or pseudo R squared each model has.
5. Entities and fixed effects for panel models, and the kind of standard errors where any are robust or clustered.
6. A note explaining the stars, which follow the levels in **Settings > Configure**.

### Adv: choosing terms

**Adv** opens a list of every covariate in the connected models. Click **Show** on each to include it or leave it out, or use **Show all** / **Hide all**. **Row: On** adds the *Controls* row, which says Yes for each model that had a covariate left out.

### Edit: renaming

Click **Edit**, then **Edit** beside an item and type its new name in the box at the top, e.g. rename `sector=Retail` to `Retail` or `Observations` to `N`. Clearing the box puts back the default; **Reset all** puts back every default. New names are kept by what they replace, so they last when the workflow runs again.

### Export

Click **Export** to choose where to save the table as an `.xlsx`. It is saved straight away if the workflow has run, and again every time it runs, with journal-style horizontal rules, a serif font (Times New Roman) and the note underneath. Out 1 can also go to **Output Data**.

Click **Export LaTeX** to save it as a `.tex` file instead, or as well: a booktabs table ready to `\input` into a paper, which needs `\usepackage{booktabs}`. Once exported, the file is written again each time the workflow runs.

### Example

```
Input Data ──► OLS ──────────Out 1──► Reg Table In 1  (1)
           ├─► OLS (+ controls) ─Out 1──► Reg Table In 2  (2)
           └─► IV 2SLS ──────Out 1──► Reg Table In 3  (3) ──► Export to results.xlsx / results.tex
```
