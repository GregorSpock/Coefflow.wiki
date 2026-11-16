# Input Data

**Core module** · **Toolbar tab:** Input/Output · **Inputs:** 0 · **Outputs:** 1

Loads a table from a file to start a workflow. Every workflow begins with one or more Input Data modules.

## Ports

| Port | Name | Contents |
|---|---|---|
| Out 1 | Data | The chosen file (or the sample data) without the dropped fields, and with any renamed fields given their new names |

## Settings

| Setting | Options | Default |
|---|---|---|
| Select | Choose a data file of any kind in the table below | The built-in sample data |
| Sheet / Table | For a workbook with several sheets or a database with several tables: click to step through them | The first |
| Keep / Drop (per field) | Whether the field comes out | Kept |
| Rename (per field) | A new name for the field | Its name in the file |
| Keep all / Drop all | Keep or drop every field at once | |
| Reset names | Put back every field's original name | |

The panel previews the first 10 rows of the file.

## Files it reads

| Kind | Endings |
|---|---|
| CSV | `.csv` |
| Text, tab or semicolon separated | `.tsv`, `.tab`, `.txt` |
| Excel | `.xlsx`, `.xlsm`, `.xls` |
| OpenDocument spreadsheet | `.ods` |
| Stata | `.dta` |
| SPSS | `.sav`, `.zsav`, `.por` |
| SAS | `.sas7bdat`, `.xpt` |
| Parquet | `.parquet`, `.pq` |
| Feather | `.feather`, `.arrow` |
| JSON | `.json`, `.jsonl`, `.ndjson` |
| gretl | `.gdt` |
| SQLite database | `.sqlite`, `.sqlite3`, `.db` |

Text files are read whether they are separated by commas, tabs, semicolons or pipes. Stata value labels arrive as text.

SPSS files need the `pyreadstat` package and Parquet and Feather need `pyarrow`, both installed with Coefflow. Old `.xls` files need `xlrd` and `.ods` files `odfpy`; the panel says how to install one if it is missing.

## Sample data

With no file chosen, a built-in panel of 600 rows is used: 20 UK regions by year from 1995 to 2024, with `region`, `year`, `gdp_growth`, `unemployment`, `inflation`, `urban`, `population_k`, `degree_share`, `median_weekly_wage`, `house_price_k`, `bank_rate` and `avg_weekly_hours`. It is a good table to try any model on: `region` is the entity and `year` the time field for panel and time series modules. The [[Sample Workflows]] all use it.

## Notes

- The file is read again whenever it changes on disk, so editing it and clicking **Run** picks up the new data.
- For a query rather than a whole table, use [[Database]]; for series from FRED, the World Bank, the OECD or DBnomics, [[Online Data]].
- Renaming here updates the field's name in every module downstream that uses it.
- Text that holds numbers, such as `1,250` or `45%`, arrives as text. Use [[Convert]] to turn it into numbers.

## See also

[[Output Data]] · [[Database]] · [[Online Data]] · [[Join]] · [[Filter]]
