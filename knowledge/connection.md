# Connecting to the Biotic database (R + tidyverse)

The IMR Biotic database is a **DuckDB** file built by
[BioticExplorerServer](https://github.com/DeepWaterIMR/BioticExplorerServer). Default
location:

```
~/Fiskwise_data/IMR_biotic_BES_database/bioticexplorer.duckdb
```

`~/Fiskwise_data/` is the shared folder for all Fiskwise databases. Databases installed
before it existed sit at `~/IMR_biotic_BES_database/`; the snippet below falls back to that.
Lookup order, shared by BAIT, index-wise, gadget-wise and BioticExplorer: the `BES_DB_PATH`
environment variable (a file, or the folder holding it), then `bes_db_path` in
`~/.bait/config.json`, then the default above, then the legacy location. The older variable
names `BES_DATABASE_PATH` (index-wise) and `BIOTIC_DUCKDB` (gadget-wise) are still read.

On Windows, use an explicit path under `Sys.getenv("USERPROFILE")` rather than `~`, because
R can expand `~` to the Documents folder.

> ⚠️ The old `MonetDB.R` connection pattern (seen in some legacy scripts) is **obsolete**.
> The database migrated to DuckDB in 2025. Always use the `duckdb` driver below.

## Canonical connection (copy this)

```r
library(tidyverse)
library(DBI)
library(duckdb)

home <- if (.Platform$OS.type == "windows") Sys.getenv("USERPROFILE") else path.expand("~")
db_path <- file.path(home, "Fiskwise_data", "IMR_biotic_BES_database", "bioticexplorer.duckdb")
if (!file.exists(db_path)) { # legacy location, before Fiskwise_data
  db_path <- file.path(home, "IMR_biotic_BES_database", "bioticexplorer.duckdb")
}

# Read-only: we never modify the database from BAIT.
con <- DBI::dbConnect(duckdb::duckdb(), dbdir = db_path, read_only = TRUE)

# Core tables — lazy, no data pulled yet:
mission <- dplyr::tbl(con, "mission") # survey / cruise information
stnall  <- dplyr::tbl(con, "stnall")  # station + catch data (mission + fishstation + catchsample)
indall  <- dplyr::tbl(con, "indall")  # individual fish (stnall + individual + preferred age)
ageall  <- dplyr::tbl(con, "ageall")  # all age readings (one row per reading)

# Reference / lookup tables — small, safe to collect() up front:
meta     <- dplyr::tbl(con, "metadata") %>%             # update/schema information
  collect() %>%
  mutate(across(any_of(c("timestart", "timeend")), as.POSIXct))
csindex  <- dplyr::tbl(con, "csindex")                  # cruise-series index (code -> name)
gearlist <- dplyr::tbl(con, "gearindex") %>% collect()  # gear index (code -> name/category)
# taxaindex: taxon/commonname lookup — the PRIMARY source for species names. Present in
# databases compiled after the taxa table was added; guard for older databases (fall back to
# the species list in species-and-surveys.md).
if ("taxaindex" %in% DBI::dbListTables(con))
  taxa <- dplyr::tbl(con, "taxaindex") %>% collect()
```

## Tables available

- **Core** (query lazily, `collect()` the result): `mission`, `stnall`, `indall`, `ageall` —
  see [`data-model.md`](data-model.md).
- **Reference / lookup** (small; `collect()` up front): `metadata` (build/update time plus
  package and database-schema versions), `csindex`
  (cruise-series code → name), `gearindex` (gear code → name/category), and `taxaindex`
  (taxon / `commonname` lookup — see [`species-and-surveys.md`](species-and-surveys.md)).
- **Administrative**: `source_manifest` stores metadata-only API change signals used by
  `updateDatabase()`. It is not needed for scientific queries and appears after the first
  incremental update.
  Inspect what a given database holds with `DBI::dbListTables(con)`.

## Golden rules

1. **Always `read_only = TRUE`.** BAIT reads; it never writes the database.
2. **Build the query lazily, then `collect()` once at the end.** DuckDB does the filtering;
   only the final (small) result is pulled into R memory. **Never `collect()` a whole table**
   — see [`performance.md`](performance.md) for memory-safe querying (and when to warn the user).
3. **Disconnect when done:**
   ```r
   DBI::dbDisconnect(con, shutdown = TRUE)
   ```
4. **Check columns before guessing.** Column sets can evolve:
   ```r
   colnames(stnall)   # works on a lazy tbl
   colnames(indall)
   ```
   Use [`field-glossary.md`](field-glossary.md) to map plain English → column names.
5. **Never write `!x %in% ...` on a lazy table.** It is the one predicate whose meaning
   changes depending on whether it runs before or after `collect()` — see below.

## Lazy → collect pattern

```r
result <- stnall |>
  filter(commonname == "torsk", missiontype %in% c("4", "5")) |>   # filter in DuckDB
  select(startyear, serialnumber, longitudestart, latitudestart, catchweight) |>
  collect()                                                     # pull final result only
```

## Missing values across the `collect()` boundary

A filter written before `collect()` runs in **DuckDB**, under SQL three-valued logic; the same filter written after `collect()` runs in **R**. For most predicates the two agree, but for negated `%in%` they do not, and the same line of code silently returns different data depending on which side of `collect()` it sits on. Moving a `filter()` across `collect()` is therefore not a refactor — it can change the result.

Filtering a column containing one `NA`, comparing DuckDB against R:

| Predicate | Before `collect()` (SQL) | After `collect()` (R) | |
|---|---|---|---|
| `!x %in% c("a")` | `NA` row **dropped** | `NA` row **kept** | ⚠️ differs |
| `x %in% c("a")` | dropped | dropped | same |
| `x != "a"` | dropped | dropped | same |
| `!(x == "a")` | dropped | dropped | same |
| `x > 2` | dropped | dropped | same |
| `is.na(x) \| !x %in% c("a")` | **kept** | **kept** | same |

The cause: R's `%in%` returns `FALSE` for `NA`, so `!FALSE` keeps the row. SQL's `NOT IN` returns `NULL` for `NULL`, and `filter()` keeps only `TRUE`, so the row is discarded. Note that every other predicate above drops missing values on *both* sides — consistent, but frequently not what you want either.

**Rule:** decide explicitly what a missing value means for the field, and say so in the filter.

```r
# WRONG on a lazy tbl - silently discards every station with a NULL stationtype
stnall |> filter(!stationtype %in% c("2", "A", "C", "E"))

# RIGHT - unflagged (NULL) stations are ordinary stations and must be kept
stnall |> filter(is.na(stationtype) | !stationtype %in% c("2", "A", "C", "E"))
```

This matters most for the sparsely populated coded fields, where missing is the *normal* value rather than an error: `stationtype` is `NULL` for about 72% of `stnall` rows, so the naive form throws away 2.2 of 3.1 million stations. See [`quality-codes.md`](quality-codes.md).

Count before and after every filter on a nullable column and reconcile the difference with what you meant to remove:

```r
before <- stnall |> count() |> collect()
after  <- stnall |> filter(is.na(stationtype) | !stationtype %in% c("2", "A", "C", "E")) |>
  count() |> collect()
```

Two more lazy-query habits:

- **Compute dates and other literals in R before the query.** A date-extraction call inside `filter()` (for example `format(Sys.Date(), "%Y")`) can translate to SQL DuckDB rejects. Write `last_year <- as.integer(format(Sys.Date(), "%Y"))` first and filter on `startyear <= last_year`.
- **Bound every `collect()`.** Count the lazy result first and stop if it exceeds a configured limit; a dropped condition then fails fast instead of pulling millions of rows into memory.

**Check that the database is current before an analysis that spans to recent years.** Query `stnall |> summarise(max(startyear))` and compare with the year you expect; an outdated local database truncates a time series without any error (one survey-index project compiled 1981–2020 instead of 1981–2025 and ran a full model-selection round before noticing). Refresh with `biotic-server-setup`.

## Two ways to get data, same shape

- **Database mode** (this file): query the compiled DuckDB. Best for cross-cruise questions.
- **File mode**: parse local NMD Biotic v3 XML with
  `RstoxUtils::processBioticFile()` / `processBioticFiles()`, which return the same
  `$mission`/`$stnall`/`$indall` structure. Their defaults are `lengthUnit = "cm"` and
  `weightUnit = "g"`, while the database stores metres and kilograms: pass
  `lengthUnit = "m", weightUnit = "kg"` so that the database recipes (`round(length * 100, 6)`)
  apply unchanged. `processBioticFiles()` takes a vector of file paths, not a folder. Best
  when you have a few XML files and no database. See [`packages.md`](packages.md).

## Troubleshooting

- **File not found** → the database isn't installed yet. See
  [`../skills/biotic-server-setup/SKILL.md`](../skills/biotic-server-setup/SKILL.md).
- **`duckdb` version mismatch on open** → the DuckDB file format is tied to the `duckdb` R
  package version it was written with. Update the package (`install.packages("duckdb")`) or
  rebuild the database with a matching version.
- **Locked database** → close other R sessions / BioticExplorer instances using the file.
