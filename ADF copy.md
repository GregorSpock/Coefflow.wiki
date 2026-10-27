# ADF

**Core module** · **Toolbar tab:** Time Series · **Inputs:** 1 · **Outputs:** 1

Tests whether each field is stationary, and how many times it needs differencing (d) before it is.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A time series table: numeric fields to test, a time column (T), and a group column (G) if it holds several series |
| Out 1 | Tests | One row per field with the ADF and KPSS p values at each level of differencing and the d each test suggests |

## Settings

| Setting | Options | Default |
|---|---|---|
| Test (per field) | Click to test the field | None chosen: every numeric field is tested |
| Roles | **T** (time), **G** (series) | none |
| Trend | On / Off: test for stationarity around a straight-line trend | Off |
| Next series | With G, step through the series | The first series |

## How it works

Each field is tested as it is, and after one and two differences, with two tests that check each other:

| Test | Starts from | p < 0.05 means |
|---|---|---|
| **ADF** (augmented Dickey-Fuller) | The field is **not** stationary | It is stationary |
| **KPSS** | The field **is** stationary | It isn't stationary |

The **suggested d** is the fewest differences at which both tests agree the field is stationary, judged at 5%.

## Notes

- Switch **Trend** on for fields that grow steadily over time, such as prices.
- A field needs at least 10 values to test.
- Use the suggested d for Y in [[ARIMAX]], or difference an X or C field with `diff()` in [[Gen]].

## See also

[ACF/PACF](ACF-PACF) · [[ARIMAX]] · [[Auto ARIMAX]]
