# Heckman

**Core module** · **Toolbar tab:** More Reg. · **Inputs:** 1 · **Outputs:** 2

Corrects for sample selection: when Y is only seen for some rows, chosen in a way linked to Y, such as wages only for people in work. Connect every row, selected or not. Give Y (missing for rows not selected, or choose a 0/1 selection field S), the outcome equation's X fields, and the Z fields that predict selection. At least one Z field should affect selection but not Y.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with every row, selected or not: a numeric Y (missing where it isn't seen, e.g. wages of those not working), the X fields of the outcome equation, the Z fields that predict selection, and optionally a 0/1 field (S) saying who is selected |
| Out 1 | Coefficients *(model port)* | The outcome equation's terms (role X), then the selection equation's (role Selection), then lambda (the inverse Mills ratio's coefficient), rho and sigma, each with std_error, z_stat, p_value and stars |
| Out 2 | Fitted data | Every row used, plus selection_prob, mills (the inverse Mills ratio) and, for the selected rows, fitted and residual |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one): the dependent variable<br>**X** (any): the outcome equation's fields<br>**Z** (any): the fields that predict selection<br>**S** (one): optional: a 0/1 field saying who is selected. Without it, rows with a missing Y are the unselected ones | none |
| Method | Two-step / Maximum likelihood (click to step) | Two-step |

See [[Using a Module]] for how roles work.

## How it works

Two-step is Heckman's original method (a probit, then OLS with the inverse Mills ratio), with standard errors corrected for it; Maximum likelihood fits both equations together. lambda measures the selection bias: if it is significant, OLS on the selected rows alone would be biased. rho is the correlation between the two equations' errors.

## Reading the results

| Result | Meaning |
|---|---|
| X rows | The outcome equation, corrected for selection |
| Selection rows | The probit for being selected |
| lambda | The coefficient on the inverse Mills ratio. If it is significant, OLS on the selected rows alone would be biased |
| rho | The correlation between the two equations' errors |

## Example

Wages are only seen for people in work. Connect every person: **Y** = wage (missing if not working), **X** = education and experience, **Z** = those plus a field such as number of young children that affects working but not the wage.

## Notes

- Connect **every** row, selected or not.
- At least one Z field should affect selection but not Y. Without one the model leans entirely on its functional form.

## See also

[[Tobit]] · [[Probit]] · [IV 2SLS](Causal#iv-2sls)
