# Split

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 2

Splits one table into two, either by rows or by fields. Out 1 gets what you choose and Out 2 gets the rest.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Data | The chosen rows, or the chosen fields plus the fields kept in both |
| Out 2 | Data | The other rows, or the other fields plus the fields kept in both |

## Settings

| Setting | Options | Default |
|---|---|---|
| Split by | Rows / Fields | Rows |
| Rows to Out 1 (By Rows) | **Share** (a percentage) / **Count** (a number of rows) / **Condition** | Share |
| Amount box | The percentage, count or condition | `80` for Share, `100` for Count |
| Shuffle (By Rows, Share and Count) | On / Off | Off |
| Out 1 / Both (By Fields, per field) | Send the field to Out 1, or to both outputs | Every field to Out 2 |
| Preview | Which output the panel shows | |

## By Rows

- **Share** sends that percentage of the rows to Out 1, e.g. `80`.
- **Count** sends that many rows to Out 1, e.g. `100`.
- **Condition** sends the rows matching a condition to Out 1, e.g. `year >= 2021`. Conditions follow the same rules as in [Filter](Filter#writing-conditions).

Share and Count take rows from the top, or at random with **Shuffle** on. The random pick is the same every run. Both outputs keep the rows in their original order.

## By Fields

Click **Out 1** on each field to send to Out 1; every other field goes to Out 2. Click **Both** on fields such as an ID or year to keep them in both outputs, so the two tables can be joined back together with [[Join]].

## Example: training and test sets

```
Input Data ──► Split (Share 80, Shuffle on) ──Out 1──► OLS ──Out 1──► Forecast In 1
                                           └─Out 2────────────────► Forecast In 2
```

Out 2 still has Y, so [[Forecast]] scores the forecasts against it. Sample workflows 04 and 06 in [[Sample Workflows]] do this with a shuffled share and with a condition.

## See also

[[Filter]] · [[Forecast]] · [[Join]]
