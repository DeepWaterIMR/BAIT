---
name: biotic-connect
description: Connect to the IMR Biotic DuckDB database from R using tidyverse, or read NMD Biotic v3 XML files. Use whenever a task needs database access set up before querying, mapping, or analysing Biotic data.
license: MIT
---

<!-- pack-resources:start -->
**Pack resources:** the `BAIT` root is `~/.bait/config.json` → `bait_path`, else `~/.fiskwise/config.json` →
`components.BAIT.path`, else the checkout containing this skill. Paths such as `knowledge/`
and `project-template/` are relative to that root, never `../../` from a skills folder; resolve
links that leave this skill's folder against the source skill there. Use absolute paths.
<!-- pack-resources:end -->


# Connect to the Biotic data (R + tidyverse)

Full reference: [`../../knowledge/connection.md`](../../knowledge/connection.md). The
essentials:

## Database mode (the usual case)

```r
library(tidyverse); library(DBI); library(duckdb)

home <- if (.Platform$OS.type == "windows") Sys.getenv("USERPROFILE") else path.expand("~")
db_path <- file.path(home, "Fiskwise_data", "IMR_biotic_BES_database", "bioticexplorer.duckdb")
if (!file.exists(db_path)) { # legacy location, before Fiskwise_data
  db_path <- file.path(home, "IMR_biotic_BES_database", "bioticexplorer.duckdb")
}

con <- DBI::dbConnect(duckdb::duckdb(),
                      dbdir = db_path,
                      read_only = TRUE)

mission <- dplyr::tbl(con, "mission") # survey information
stnall  <- dplyr::tbl(con, "stnall") # station data
indall  <- dplyr::tbl(con, "indall") # individual fish data
ageall <- dplyr::tbl(con, "ageall") # age data
meta <- dplyr::tbl(con, "metadata") %>% # update/schema information
  collect() %>%
  mutate(across(any_of(c("timestart", "timeend")), as.POSIXct))
csindex <- dplyr::tbl(con, "csindex") # cruise series index
gearlist <- dplyr::tbl(con, "gearindex") %>% collect() # gear index
```

**Rules:** always `read_only = TRUE`; build queries **lazily**; `collect()` only the final
result; `DBI::dbDisconnect(con, shutdown = TRUE)` when done. Never `collect()` a whole table.

> **Database location:** the `BES_DB_PATH` environment variable wins when set. Otherwise, if
> BAIT was installed with `bait-install`, the database path is recorded in
> `~/.bait/config.json` (`bes_db_path`) — prefer it over the default above, since the user may
> have chosen a different location. On Windows, avoid R's `~` expansion for the
> default path because it can point to Documents rather than the user profile directory —
> `BioticExplorerServer::findDatabase()` checks both locations if that package is installed.

## Integrity check (once per session, after connecting)

```r
n_escaped <- DBI::dbGetQuery(con, "
  SELECT count(*) AS n FROM stnall
  WHERE regexp_matches(commonname, '<[89a-f][0-9a-f]>')")$n
```

`n_escaped > 0` → the database has text-encoding corruption (`bl<c3><a5>kveite` instead of
`blåkveite`), and species/platform filters will silently miss years. Stop and follow
[`../../knowledge/data-quality.md`](../../knowledge/data-quality.md#text-encoding-corruption):
tell the user, offer the repair, and draft a bug report if the repair is not possible.

## File mode (no database; a few XML files)

```r
# lengthUnit/weightUnit default to "cm"/"g"; set "m"/"kg" to match the database
d <- RstoxUtils::processBioticFile("path/to/file.xml", lengthUnit = "m", weightUnit = "kg")
# several files: processBioticFiles(list.files(dir, "\\.xml$", full.names = TRUE),
#                                   lengthUnit = "m", weightUnit = "kg")
d$stnall; d$indall; d$mission   # same tables and units as the database
```

## If the database is missing

`file.exists()` is FALSE → it isn't installed. Send the user to
[`../biotic-server-setup/SKILL.md`](../biotic-server-setup/SKILL.md).

## Next

- Translate a question into a query → [`../biotic-query/SKILL.md`](../biotic-query/SKILL.md)
- Tables & columns → [`../../knowledge/data-model.md`](../../knowledge/data-model.md),
  [`../../knowledge/field-glossary.md`](../../knowledge/field-glossary.md)
- Keep the privacy guidance in mind →
  [`../biotic-privacy/SKILL.md`](../biotic-privacy/SKILL.md)
  Routine local queries should not block on a fresh training-toggle confirmation if
  onboarding already covered it.
