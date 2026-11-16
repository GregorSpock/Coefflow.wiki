# Tobit

**Core module** · **Toolbar tab:** More Reg. · **Inputs:** 1 · **Outputs:** 2

Regression for a Y that piles up at a limit, such as hours worked (many at 0) or test scores at a maximum. Type the limits in the box as lower, upper with either left blank: 0, for Y censored below at 0, or 0, 100 for both. min and max stand for the lowest and highest Y.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric Y that piles up at a limit (such as hours worked, with many at 0), and numeric or text X and C fields |
| Out 1 | Coefficients *(model port)* | One row per term with role, variable, coefficient (the effect on the uncensored, latent Y), std_error, z_stat, p_value, stars and marginal_effect (the average effect on the expected observed Y), then sigma |
| Out 2 | Fitted data | The rows used, plus xb (the latent prediction), expected (E[Y], allowing for the limits), prob_uncensored and residual |

## Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one): the dependent variable<br>**X** (any): independent variables<br>**C** (any): controls | none |
| Errors | Ordinary / Robust (click to step) | Ordinary |
| Text box | Limits: lower, upper (blank for none), e.g. 0, or 0, 100 | `0,` |

See [[Using a Module]] for how roles work.

## How it works

The coefficients are effects on the uncensored (latent) Y; marginal_effect is the average effect on the Y actually seen, which is smaller. sigma is the spread of the latent Y. Robust errors are sandwich errors. Out 2 has each row's xb, expected value allowing for the limits, and chance of being between them.

## Reading the results

| Result | Meaning |
|---|---|
| coefficient | The effect on the uncensored (latent) Y |
| marginal_effect | The average effect on the Y actually seen, which is smaller |
| sigma | The spread of the latent Y |
| `xb`, `expected`, `prob_uncensored` (Out 2) | Each row's latent prediction, its expected value allowing for the limits, and its chance of lying between them |

## Example

Limits `0,` for a Y censored below at 0, such as hours worked. `0, 100` for both ends. `min` and `max` stand for the lowest and highest Y.

## Notes

- With nothing censored, Tobit gives the same coefficients as [[OLS]].

## See also

[[OLS]] · [[Heckman]] · [[Count]] · [[Forecast]]
