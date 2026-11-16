# Dynamic Panel

**Core module** · **Toolbar tab:** Cross Sect. · **Inputs:** 1 · **Outputs:** 2

Panel regressions with last period's Y as a regressor, by the generalised method of moments (GMM). Fixed effects are biased when Y's own past is a regressor, so Difference GMM (Arellano-Bond) uses deeper lags of Y as instruments for the differenced equation, and System GMM (Blundell-Bond) adds the levels equation, which helps when Y is very persistent.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A panel in long form: one row per entity (E) and period (T), a numeric Y, numeric X fields taken as exogenous, and numeric N fields that may be endogenous (affected by this period's shock) |
| Out 1 | Coefficients *(model port)* | One row per term with role, variable (L1.y is last period's Y), coefficient, std_error (robust; Windmeijer-corrected for two-step), z_stat, p_value and stars |
| Out 2 | Tests | The Arellano-Bond tests for first and second order autocorrelation in the differenced errors, Hansen's (and for difference GMM Sargan's) test of the overidentifying restrictions, a Wald test of all coefficients, and counts of entities, rows and instruments, each with a plain-words result |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one): the dependent variable<br>**X** (any): fields taken as exogenous<br>**N** (any): fields that may be endogenous, instrumented by their own lags like Y<br>**E** (one): the entity field<br>**T** (one): the time field | none |
| GMM | Difference (Arellano-Bond) / System (Blundell-Bond) (click to step) | Difference (Arellano-Bond) |
| Steps | Two-step / One-step (click to step) | Two-step |
| Collapse | Off / On (click to step) | Off |
| Time effects | Off / On (click to step) | On |
| Lags of Y | 1, 2, 3 | 1 |
| Deepest instrument lag (0 = all) | 0, 2, 3, 4, 5, 6, 8 | 0 |

See [[Using a Module]] for how roles work.

## How it works

Give Y, the entity (E) and time (T) fields, X fields that are exogenous, and N fields that may be endogenous (instrumented by their own lags, like Y). Two-step estimates have Windmeijer-corrected standard errors. Collapse and the deepest instrument lag keep the number of instruments down; more instruments than entities weakens the tests.

Out 2 has the tests that check the model: AR(2) should not be significant (if it is, the instruments are invalid), and Hansen's p should be neither small (instruments rejected) nor very close to 1 (too many instruments).

## Reading the results

| Result | Meaning |
|---|---|
| `L1.y` | Last period's Y. Its coefficient is how persistent Y is |
| AR(1) | Expected to be significant |
| AR(2) | Should **not** be significant. If it is, the instruments are invalid |
| Hansen p | Should be neither small (instruments rejected) nor very close to 1 (too many instruments) |
| Instruments | More instruments than entities weakens the tests: switch Collapse on or set the deepest instrument lag |

## Example

```
Input Data ──► Dynamic Panel (Y, E = region, T = year) ──Out 2──► Output Data
```

## Notes

- Fixed effects are biased when Y's own past is a regressor, which is what this module is for.
- System GMM helps when Y is very persistent.
- Two-step standard errors are Windmeijer-corrected.

## See also

[[Fixed Effects]] · [[Random Effects]] · [IV 2SLS](Causal#iv-2sls)
