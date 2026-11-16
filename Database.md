# Database

**Core module** · **Toolbar tab:** Input/Output · **Inputs:** 0 · **Outputs:** 1

Runs a SQL query and gives back its rows, to start a workflow from a database. Click SQLite file to choose a .sqlite or .db file, which is opened read-only so nothing in it can change, or click Edit: Server URL and type a server's address, such as postgresql://user@host/dbname, which needs the sqlalchemy package and the database's own driver.

## Ports

| Port | Name | Contents |
|---|---|---|
| Out 1 | Data | The rows the SQL query gives back, with a column for each field it selects |

## Settings

| Setting | Options | Default |
|---|---|---|
| SQLite file | Choose a `.sqlite`, `.sqlite3` or `.db` file. It is opened read-only | none |
| Edit: Query / Server URL | Switches the text box between the SQL query and a server's address, e.g. `postgresql://user@host/dbname` | Query |
| Tables | Lists the database's tables in the note and, if the query is empty, starts it from the first table |  |
| Preview | Runs the query for its first 10 rows. Typing alone never runs it |  |

## How it works

A server's password is never saved in the workflow file. Type it in the address (postgresql://user:password@host/dbname) and it is used until Coefflow closes, with the address kept without it; or put it in the COEFFLOW_DB_PASSWORD environment variable, which also works when a workflow is run from the command line.

Type the query in the box, e.g. SELECT region, year, gdp FROM accounts WHERE year >= 2000. Only queries that read data are run: one statement starting with SELECT (or WITH), with nothing that adds, changes or removes data. Tables lists the database's tables and starts the query from the first. Preview runs the query for its first 10 rows; typing alone never runs it. A server's query runs again every time the workflow runs, as its data can change; a SQLite file's only when the file or the query changes.

## Reading the results

| Result | Meaning |
|---|---|
| Only queries that read | One statement starting with `SELECT` (or `WITH`), containing nothing that adds, changes or removes data. Anything else is refused with the reason, whether it is typed or arrives in a workflow someone sent you |
| Passwords | A password typed in the address (`postgresql://user:password@host/dbname`) is used until Coefflow closes and is **never saved** in the workflow file: the address is kept without it. Or put it in the `COEFFLOW_DB_PASSWORD` environment variable, which also works for [[Command Line]] runs |
| When it runs again | A server's query runs every time the workflow runs, as its data can change. A SQLite file's runs again only when the file or the query changes |

## Example

```
Database ──► Group By ──► OLS
```

Query: `SELECT region, year, gdp FROM accounts WHERE year >= 2000`.

## Notes

- Server databases need the `sqlalchemy` package and the database's own driver, e.g. `pip install sqlalchemy psycopg2-binary` for PostgreSQL. SQLite files need nothing extra.
- A field or table named after a blocked word, such as `update`, must be written in quotes: `"update"`.
- A SQLite file can also be opened with [[Input Data]], which reads one whole table.

## See also

[[Input Data]] · [[Online Data]] · [[Command Line]]
