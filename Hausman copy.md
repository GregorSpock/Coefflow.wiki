# Hausman

**Core module** · **Toolbar tab:** Cross Sect. · **Inputs:** 2 · **Outputs:** 1

Tests whether to use fixed or random effects.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Fixed effects | Out 1 of [[Fixed Effects]], connected directly |
| In 2 | Random effects | Out 1 of [[Random Effects]] for the same Y and X, connected directly |
| Out 1 | Test | One row per coefficient both models share, with the fixed and random effects estimates, their difference and its standard error. The chi-squared statistic, degrees of freedom and p value are shown above |

## Settings

None.

## Reading the result

Fixed effects is right whether or not the entity effects are related to the X variables; random effects is only right if they aren't.

| p value | Conclusion |
|---|---|
| Below 0.05 | The coefficients differ by more than chance: random effects is biased, use **fixed effects** |
| 0.05 or above | No evidence against random effects: it is fine and gives smaller standard errors |

## Example

```
Input Data ──► Fixed Effects ──Out 1──► Hausman In 1
           └─► Random Effects ─Out 1──► Hausman In 2
```

## Notes

- Fit both models with the **same data and variables**; the panel warns if they differ.
- The test assumes ordinary standard errors, so switch **Robust** and **Cluster** off on both models.
- Out 1 lists each coefficient in both models, so you can see which ones drive the result.

## See also

[[Fixed Effects]] · [[Random Effects]] · Sample workflow 07 in [[Sample Workflows]]
