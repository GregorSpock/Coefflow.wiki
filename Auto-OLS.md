# Auto OLS

**Core module** · **Toolbar tab:** Base Reg. · **Inputs:** 1 · **Outputs:** 2

OLS that picks the controls for you. Choose Y and the X variables; every other variable is tried as a control unless you skip it, and the set of controls with the highest **adjusted R squared** is kept.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A numeric Y, numeric or text X columns, and optionally a field to cluster by. Every other column is a candidate control unless skipped. Text columns enter as dummies |
| Out 1 | Coefficients | One row per term with role, variable, coefficient, std_error, t_stat, p_value and stars for the best set of controls |
| Out 2 | Fitted data | The rows used, plus `fitted` and `residual` columns |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (any), **Skip** (leave out of the search) | Every other field is a candidate |
| Skip all / Skip none | Skip every candidate (then switch the wanted ones back on), or none | |
| Cluster | A field to cluster the standard errors by | none: robust (HC1) |

## How it works

1. Y is fitted on the X variables plus **every combination** of the candidates, smallest sets first.
2. The set with the highest adjusted R squared wins. A larger set only wins if it strictly beats a smaller one.
3. A text candidate's dummies go in or out together.
4. The final model uses robust (HC1) standard errors, or clustered ones if a cluster field is chosen.

The panel shows the adjusted R squared, N and how many models were tried.

## Notes

- There can be **at most 12 candidates** (4,096 models). With more, the run stops and asks you to skip some.
- Picking controls by fit is a data-mining step: the p values of the final model don't allow for the search. Treat it as exploratory, and skip anything that is an outcome of X (a "bad control").
- Out 1 goes into [[Forecast]] like OLS's.
- If the chosen X and controls are perfectly collinear, the run stops and names the fields involved, as in [[OLS]].

## See also

[[OLS]] · [[Forecast]]
