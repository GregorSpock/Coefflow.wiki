# Diagnostics

**Core module** · **Toolbar tab:** Tests · **Inputs:** 2 · **Outputs:** 3

Checks a linear regression after it is fitted. Connect Out 1 of OLS or Auto OLS to In 1 and its fitted data (Out 2) to In 2.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Model *(model port)* | The coefficient table (Out 1) of OLS or Auto OLS |
| In 2 | Fitted data | The same model's fitted data (Out 2), with the rows it was fitted on in time order for the time series tests |
| Out 1 | Tests | One row per test with what it assumes, the statistic, its degrees of freedom, the p value and what the result means |
| Out 2 | VIF | The variance inflation factor and tolerance of each regressor, flagged above 5 and 10 |
| Out 3 | Influence | The fitted rows with each one's leverage, studentized residual, Cook's distance and DFFITS, flagged against the usual cut-offs |

## Settings

| Setting | Options | Default |
|---|---|---|
| On / Off (per test) | Click On beside a test to leave it out | all on |
| Lags | How many lags the Breusch-Godfrey and ARCH-LM tests look at: 1 / 2 / 4 / 8 / 12 (click to step) | 1 |
| Chow break | A condition for the rows after the break, e.g. `year >= 2008`. Blank skips the Chow test | blank |
| Show | Tests / Residuals vs fitted / Normal Q-Q / CUSUM / Leverage (click to step) | Tests |

## How it works

It runs the Jarque-Bera test of normal errors, the Breusch-Pagan and White tests for heteroscedasticity, Ramsey's RESET test of the functional form, the Breusch-Godfrey and ARCH-LM tests for autocorrelation and volatility clustering (Lags sets how many lags they look at), the Durbin-Watson statistic, the CUSUM test of stable coefficients, and the Chow test for a structural break at the condition typed in the box, such as year >= 2008. Click On beside a test to leave it out. Each result says in plain words what it means for the model and what to do, and the note sums up the problems found.

Out 2 gives each regressor's variance inflation factor (VIF), flagged above 5 and 10, for collinearity. Out 3 gives every row's leverage, studentized residual, Cook's distance and DFFITS, flagged when unusual or influential. Show moves between the tests and plots of the residuals against the fitted values, a normal Q-Q plot, the CUSUM path with its 5% bounds, and leverage against the studentized residuals. The time series tests take the rows in the order they arrive.

## Reading the results

| Result | Meaning |
|---|---|
| Jarque-Bera | Normal errors. Matters for small samples |
| Breusch-Pagan, White | Heteroscedasticity. If found, use Robust errors in [[OLS]] |
| RESET | Functional form. If rejected, try logs, squares or interactions |
| Breusch-Godfrey, Durbin-Watson | Autocorrelation. If found, use HAC errors in [[OLS]] or model the dynamics with [[ARIMAX]] |
| ARCH-LM | Volatility clustering. If found, see [[GARCH]] |
| CUSUM, Chow | Stable coefficients, and a break at the condition given |
| VIF (Out 2) | Collinearity. Flagged above 5 and 10 |
| Influence (Out 3) | Leverage, studentized residual, Cook's distance and DFFITS for every row, flagged when unusual |

## Example

```
Input Data ──► OLS ──Out 1──► Diagnostics In 1
                   └─Out 2──► Diagnostics In 2
```

Sample workflow 09 in [[Sample Workflows]] does this.

## Notes

- It takes linear models: [[OLS]] and [[Auto OLS]].
- In 1 needs the model **connected directly**, and In 2 the same model's fitted data.
- The time series tests take the rows in the order they arrive, so sort by time upstream.
- Each result says in plain words what it means and what to do, and the note sums up the problems found.

## See also

[[OLS]] · [[Wald Test]] · [[Durbin-Watson]] · [[Scatter]]
