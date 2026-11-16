# Bootstrap

**Core module** · **Toolbar tab:** Tests · **Inputs:** 2 · **Outputs:** 2

Works out standard errors, confidence intervals and p values by refitting a model many times, without leaning on the usual formulas. Connect Out 1 of a regression straight from its module to In 1, and the same data that went into it to In 2. Any model that takes one table works, including those from add-ons.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Model *(model port)* | Out 1 of a regression straight from the module that fitted it (OLS, Logit, Count, Quantile Reg, Fixed Effects, ARIMAX, an add-on model...), so Bootstrap knows which model to fit again and with what settings |
| In 2 | Data | The same table that went into that regression |
| Out 1 | Bootstrap results | One row per term with the original coefficient, its usual std_error, the bootstrap boot_std_error, a percentile interval (lower, upper), the bootstrap p_value and stars. Permutation gives each coefficient's permutation p_value instead |
| Out 2 | Draws | One row per replication with each term's coefficient, for histograms or your own summaries |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **G** (one): Cluster method: the field naming each group to resample whole<br>**T** (one): Block method: the field giving the time order | none |
| Method | Pairs / Cluster / Block / Permutation (click to step) | Pairs |
| Draws | 199 / 499 / 999 / 1999 (click to step) | 499 |
| Interval | 95% / 90% / 99% (click to step) | 95% |
| Block length (0 = automatic) | 0, 2, 4, 5, 8, 10, 12, 20 | 0 |

See [[Using a Module]] for how roles work.

## How it works

Pairs resamples rows with replacement. Cluster resamples whole groups (choose G), for data with groups such as regions. Block resamples runs of consecutive periods, for time series (T gives the order; Block length is automatic at 0). Permutation shuffles Y and refits, giving the chance of a coefficient as large as the real one if Y had nothing to do with the fields.

Out 1 compares the usual standard errors with the bootstrap ones and gives percentile intervals and bootstrap p values; Out 2 has every draw. Use 999 or more draws for results to rely on. The draws are the same every run.

## Reading the results

| Result | Meaning |
|---|---|
| std_error against boot_std_error | The usual standard error beside the bootstrap one. A large gap means the usual formula is not to be trusted here |
| lower, upper | The percentile interval |
| p_value | The bootstrap p value. With Permutation, the chance of a coefficient as large as the real one if Y had nothing to do with the fields |
| Draws (Out 2) | Every replication's coefficients, for a [Histogram](Graphs-Plus#histogram) or your own summaries |

## Example

```
Input Data ──────────────────► Bootstrap In 2
           └─► OLS ──Out 1──► Bootstrap In 1
```

## Notes

- In 1 needs Out 1 of a regression **straight from the module that fitted it**, and In 2 the same table that went into it.
- **Pairs** resamples rows; **Cluster** whole groups; **Block** runs of consecutive periods, for time series; **Permutation** shuffles Y.
- Use 999 or more draws for results to rely on. The draws are the same every run.
- It refits the model once per draw, so a slow model with many draws takes a while, and **Stop** only takes effect once the module finishes.

## See also

[[Wald Test]] · [[Diagnostics]] · [[Quantile Reg]]
