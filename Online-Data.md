# Online Data

**Core module** · **Toolbar tab:** Input/Output · **Inputs:** 0 · **Outputs:** 1

Downloads economic series straight into a workflow. Click Source to choose FRED (the St Louis Fed), the World Bank, the OECD or DBnomics (which gathers series from many statistics offices and central banks), and type the series codes in the box, separated by commas. Options go after a semicolon: from= and to= limit the dates, and for the World Bank countries= takes ISO codes such as GBR,USA (all countries if left out). Example puts in a code that works.

## Ports

| Port | Name | Contents |
|---|---|---|
| Out 1 | Data | The series downloaded, in long form (one row per series and period with series, name, period and value, plus country for the World Bank) or wide form (one row per period and a column per series) |

## Settings

| Setting | Options | Default |
|---|---|---|
| Source | FRED / World Bank / OECD / DBnomics (click to step) | FRED |
| Shape | **Long**: a row per series and period. **Wide**: a row per period and a column per series | Long |
| Example | Puts in a code that works for the chosen source |  |
| Refresh | Downloads again, rather than keeping the last download |  |
| Codes box | Series codes separated by commas (spaces for the OECD), then options after a semicolon: `from=`, `to=`, and `countries=` for the World Bank | an example |

## How it works

FRED codes are those on each series' page, such as UNRATE or GDPC1. World Bank codes are indicator codes such as NY.GDP.MKTP.KD.ZG (GDP growth). OECD codes are the dataflow and key from the OECD Data Explorer's Developer API box, written dataflow/key, several apart by spaces. DBnomics codes are provider/dataset/series, as on db.nomics.world.

Long shape gives a row per series and period (and country); Wide gives a column per series. A download is kept until its settings change; click Refresh to download again. FRED works without a key, but setting a free API key in the FRED_API_KEY environment variable uses FRED's official API. Only the codes and dates you type are sent.

## Reading the results

| Result | Meaning |
|---|---|
| FRED | The code on each series' page, e.g. `UNRATE, CPIAUCSL; from=2000-01-01` |
| World Bank | Indicator codes, e.g. `NY.GDP.MKTP.KD.ZG; countries=GBR,USA; from=2000`. Every country if `countries=` is left out |
| OECD | The dataflow and key from the OECD Data Explorer's *Developer API* box, written `dataflow/key` |
| DBnomics | `provider/dataset/series`, as on db.nomics.world, e.g. `AMECO/ZUTN/EA19.1.0.0.0.ZUTN` |

## Example

```
Online Data (FRED: UNRATE, CPIAUCSL; Wide) ──► Dates ──► VAR
```

## Notes

- Downloads happen when the workflow runs, not while you type. A download is kept until its settings change; **Refresh** fetches it again.
- Only the codes and dates you type are sent. FRED works without a key; setting a free API key in the `FRED_API_KEY` environment variable uses FRED's official API instead.
- It needs an internet connection. If a source can't be reached, the module turns red and says why.

## See also

[[Input Data]] · [[Database]] · [[Dates]] · [[Pivot]]
