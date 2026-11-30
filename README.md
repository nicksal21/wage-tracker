# Wage & Tax Analytics Tracker

A desktop application for logging freelance work, analyzing earnings, and estimating self-employment taxes. It's built in Python with a SQLite backend, and the analytics are written in SQL so the database does the heavy lifting.

![Dashboard screenshot](docs/dashboard.png)

## Why I built this

I do freelance work paid both hourly and per task, and I wanted a single place to answer questions a spreadsheet made tedious:

- What is my *effective* hourly rate across all work types?
- Which days and task types drive most of my income?
- How much should I set aside for quarterly estimated taxes?

The project became a hands-on exercise in data ingestion, cleaning, validation, and analytical SQL.

## Features

- **Multi-format import:** CSV, Excel (`.xlsx`), and OpenDocument (`.ods`) files, with header detection and row-level warnings
- **Data cleaning on ingest:** normalizes five date formats, strips currency formatting, skips subtotal/summary rows, and derives missing durations and totals
- **Analytics dashboard:** earnings by day, top tasks, hourly-rate distribution, and summary statistics, filterable by daily, weekly, monthly, quarterly, or yearly periods
- **Full-text search:** across task names and notes (SQLite FTS5)
- **Tax estimator:** federal brackets, all 50 states plus DC, self-employment tax, deductions, and a quarterly estimated-payment schedule
- **Streaming CSV export:** for large datasets, without loading everything into memory

## Data model

All entries live in a single `entries` table:

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `task_name` | TEXT | Required |
| `date` | TEXT | Date as entered |
| `date_iso` | TEXT | Normalized `YYYY-MM-DD` (indexed); used for all filtering and sorting |
| `start_time`, `end_time` | TEXT | Optional; when present, the entry is `hourly` |
| `total_minutes` | REAL | Minutes worked (hourly) or task count (per-task) |
| `rate` | REAL | Hourly rate or per-task rate |
| `total` | REAL | Amount earned |
| `mode` | TEXT | `hourly` or `per_task` (indexed) |
| `notes` | TEXT | Free text, searchable |

Supporting objects:

- An **FTS5 virtual table** (`entries_fts`) kept in sync by `INSERT`/`UPDATE`/`DELETE` triggers.
- **Indexes** on `date_iso` and `mode`.
- A **schema migration** that adds `date_iso` to older databases and backfills it from the original `date` column.

## SQL highlights

The analytics are in [`db/aggregates.py`](db/aggregates.py). These examples are simplified slightly to make them easier to read:

**Summary statistics in one pass, using conditional aggregation.** Hourly and per-task work are summarized side by side, and the sums of squares are collected so standard deviation can be computed without a second query:

```sql
SELECT
    COUNT(*)                                                         AS n,
    SUM(CASE WHEN mode = 'hourly'   THEN 1 ELSE 0 END)               AS n_hourly,
    SUM(CASE WHEN mode = 'per_task' THEN 1 ELSE 0 END)               AS n_per_task,
    COALESCE(SUM(total), 0.0)                                        AS earned,
    COALESCE(SUM(CASE WHEN mode = 'hourly' THEN total_minutes END), 0.0) AS hourly_minutes,
    COUNT(DISTINCT date_iso)                                         AS days_worked,
    COALESCE(AVG(CASE WHEN mode = 'hourly' AND rate > 0 THEN rate END), 0.0) AS avg_rate,
    COALESCE(SUM(total * total), 0.0)                                AS sum_sq_earnings
FROM entries
WHERE date_iso BETWEEN ? AND ?;
```

**Median in SQL.** SQLite has no `MEDIAN()`, so the query counts rows and then reads the middle one or two values with `ORDER BY … LIMIT … OFFSET`:

```sql
SELECT total FROM entries
WHERE <filters> AND total IS NOT NULL
ORDER BY total
LIMIT 2 OFFSET (:count / 2 - 1);   -- even count: average the two middle values
```

**Rate distribution histogram.** Hourly rates are grouped into dynamically sized buckets:

```sql
SELECT CAST(rate / :bucket AS INTEGER) * :bucket AS bucket,
       COUNT(*)                                AS cnt
FROM entries
WHERE mode = 'hourly' AND rate > 0
GROUP BY bucket
ORDER BY bucket;
```

**Data-integrity repair.** Any stored totals that no longer match `minutes × rate` are recalculated:

```sql
UPDATE entries
   SET total = ROUND(CASE WHEN mode = 'hourly'
                          THEN total_minutes / 60.0 * rate
                          ELSE total_minutes * rate END, 2)
 WHERE ABS(total - ROUND(CASE WHEN mode = 'hourly'
                              THEN total_minutes / 60.0 * rate
                              ELSE total_minutes * rate END, 2)) > 0.005;
```

All user-supplied values are passed as **parameterized queries**, and sort columns are checked against an allow-list.

## Data quality and validation

Import logic is in [`io.py`](io.py):

| Check | Behavior |
|---|---|
| Header row | Detected and skipped |
| Subtotal / "Total" / `=SUM` rows | Detected and skipped |
| Rows missing a task name or date | Skipped |
| Unreadable dates | Skipped, with a row-numbered warning shown to the user |
| Date formats | `MM/DD/YY`, `MM/DD/YYYY`, `YYYY-MM-DD`, `MM-DD-YYYY`, `MM-DD-YY` normalized |
| Currency strings (`$1,250.00`) | Parsed to numbers |
| Missing duration | Calculated from start/end times, including shifts that cross midnight |
| Missing total | Calculated from duration × rate |

Inserts run in batches of 500 inside one transaction and **roll back** completely if any batch fails. On startup, the full-text index is checked against the main table's row count and rebuilt if they differ.

## Tax estimation

[`taxes.py`](taxes.py) applies:

- 2024 federal marginal brackets for all four filing statuses
- State income tax for all 50 states plus DC (none, flat, or graduated)
- Self-employment tax (Social Security up to the wage base, Medicare, and Additional Medicare), with the deduction for half of SE tax
- Standard or custom deductions, plus business expenses, health insurance, retirement contributions, and home office
- A quarterly estimated-payment schedule with due dates and status

> **These are estimates based on 2024 tax data. They're for planning only, not tax advice.**

## Project structure

```
wage-tracker/
├── main.py              # Entry point
├── config.py            # Settings (theme, tax profile), saved as JSON
├── io.py                # Import (CSV/XLSX/ODS) and streaming CSV export
├── taxes.py             # Federal, state, and self-employment tax engine
├── dashboard.py         # Period → date-range helpers
├── db/
│   ├── connection.py
│   ├── schema.py        # Table, indexes, migration, FTS5 + triggers
│   ├── filters.py       # Date/time parsing, WHERE-clause builder
│   ├── aggregates.py    # Analytical SQL
│   └── repository.py    # Database access layer (CRUD, queries, bulk insert)
└── ui/                  # CustomTkinter interface: Dashboard, Entries, Taxes, Settings
```

## Getting started

**Requirements:** Python 3.10+

```bash
git clone https://github.com/nicksal21/wage-tracker.git
cd wage-tracker
pip install customtkinter matplotlib openpyxl odfpy
python main.py
```

`openpyxl` and `odfpy` are only needed for Excel and ODS imports.

Data and settings are stored locally in `./.freelance_tracker/`, which git ignores.

### Import file format

Columns are read by position. A header row is optional.

| A | B | C | D | E | F | G | H–I | J |
|---|---|---|---|---|---|---|---|---|
| Task Name | Date | Start Time | End Time | Total Minutes | Rate | Total | *(ignored)* | Notes |

Rows with both a start and end time are treated as **hourly**. All other rows are **per-task**, and column E holds the task count.

## Roadmap

- [ ] Add a sample dataset (`sample_data.csv`) so the app can be tried without personal data
- [ ] Add window-function queries (running totals, 7-day moving averages)
- [ ] Move the median calculation to a single window-function query
- [ ] Add unit tests for import parsing and tax calculations
- [ ] Update tax tables for the current year
