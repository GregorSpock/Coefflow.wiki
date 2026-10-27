# Input Data

**Core module** · **Toolbar tab:** Input/Output · **Inputs:** 0 · **Outputs:** 1

Loads a table from a CSV or Excel file to start a workflow. Every workflow begins with one or more Input Data modules.

## Ports

| Port | Name | Contents |
|---|---|---|
| Out 1 | Data | The chosen file (or the sample data) without the dropped fields, and with any renamed fields given their new names |

## Settings

| Setting | Options | Default |
|---|---|---|
| Select | Choose a `.csv` or `.xlsx` file | The built-in sample data |
| Keep / Drop (per field) | Whether the field comes out | Kept |
| Rename (per field) | A new name for the field | Its name in the file |
| Keep all / Drop all | Keep or drop every field at once | |
| Reset names | Put back every field's original name | |

The panel previews the first 10 rows of the file.

## Sample data

With no file chosen, a built-in panel of 600 rows is used: 20 UK regions by year from 1995 to 2024, with `region`, `year`, `gdp_growth`, `unemployment`, `inflation`, `urban`, `population_k`, `degree_share`, `median_weekly_wage`, `house_price_k`, `bank_rate` and `avg_weekly_hours`. It is a good table to try any model on: `region` is the entity and `year` the time field for panel and time series modules. The [[Sample Workflows]] all use it.

## Notes

- A file ending in `.xlsx` is read as Excel (its first sheet); anything else is read as CSV.
- Renaming here updates the field's name in every module downstream that uses it.
- Text that holds numbers, such as `1,250` or `45%`, arrives as text. Use [[Convert]] to turn it into numbers.

## See also

[[Output Data]] · [[Join]] · [[Filter]]
