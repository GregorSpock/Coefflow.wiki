# Dates

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Turns text into dates and splits them into parts. It reads dates in most forms, such as 2020-03-31, 31/03/2020 (switch Day first on when the day comes first), 2020Q1, 2020M03, a plain year, and gretl's 1990:1 for quarters or 1990:01 for months. For any other form type its format in the box, e.g. %d.%m.%Y.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with fields holding dates, as dates or as text such as 2020-03-31, 31/03/2020, 2020Q1 or 1990:1 |
| Out 1 | Data | The same table with the chosen fields turned into dates, plus a new field for each part asked for (e.g. date_year, date_quarter), the time between the From and To dates, and a time trend counting periods from the earliest T date |

## Settings

| Setting | Options | Default |
|---|---|---|
| Date (per field) | Turn the field into dates in place | off |
| Year, Qtr, Month, Day, Wkday, Week, YQ, YM (per field) | Each adds a new field, named like `date_year`. Wkday 1 is Monday; YQ looks like `2020Q1` and YM like `2020-03` | off |
| From / To | Click From on one date field and To on another for the time between them | none |
| T | A time trend counting periods from the earliest date | none |
| Unit | days / weeks / months / years, for the gap and the trend | days |
| Day first | On for dates like `31/03/2020` | Off |
| Format box | The format of any other form, e.g. `%d.%m.%Y`. Blank works it out | blank |

## How it works

For each field, Date turns it into dates in place. Year, Qtr, Month, Day, Wkday (1 is Monday), Week, YQ (like 2020Q1) and YM (like 2020-03) each add a new field, named like date_year. Click From on one date field and To on another for the time between them, and T on a date or year field for a time trend counting periods from the earliest; Unit sets days, weeks, months or years for both. Values that can't be read become missing, and the note says how many.

## Reading the results

| Result | Meaning |
|---|---|
| Forms it reads | `2020-03-31`, `31/03/2020`, `2020Q1`, `2020M03`, a plain year, and gretl's `1990:1` (quarters) or `1990:01` (months) |
| Values it can't read | Become missing, and the note says how many |

## Example

```
Online Data ──► Dates (Date and Year on period) ──► Line Chart
```

## Notes

- Time series modules need a time field that sorts correctly: text like `2020Q1` sorts, but `Q1 2020` does not, so turn it into a date here first.

## See also

[[Convert]] · [[Gen]] · [[Sort]]
