# Probit

**Core module** · **Toolbar tab:** Base Reg. · **Inputs:** 1 · **Outputs:** 2

Probit regression for a 0/1 outcome: P(Y = 1) = Φ(Xb), with Φ the standard normal distribution. It is set up exactly like [[Logit]].

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A 0/1 Y column, numeric or text X and C columns (text ones enter as dummies), and optionally a field to cluster by |
| Out 1 | Coefficients | One row per term with coefficient, std_error, z_stat, p_value, stars, **marginal_effect** and marginal_p |
| Out 2 | Fitted data | The rows used, plus `probability` (that Y is 1) and `predicted` (0/1) columns |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one, 0/1), **X** (any), **C** (any) | none |
| Robust | On / Off | Off |
| Cluster | A field to cluster the standard errors by | none |

## Notes

- Probit coefficients are **not** odds ratios, so the marginal effects are usually the easier numbers to read.
- Logit and probit nearly always agree on signs, significance and marginal effects; logit coefficients are roughly 1.6 times the probit ones.
- Out 1 goes into [[Forecast]].

## See also

[[Logit]] · [Oprobit](Ordered#oprobit) · [[Forecast]]
