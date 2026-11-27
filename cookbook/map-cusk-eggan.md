---
title: Map cusk caught on the EggaN surveys
questions:
  - "Make a map of cusk caught on the EggaN surveys."
  - "Where was brosme caught on the continental slope survey?"
tables: [mission, stnall, csindex]
packages: [tidyverse, duckdb, ggOceanMaps]
tags: [map, query]
---

# Map cusk caught on the EggaN surveys

**Answers:** a station map of cusk (`brosme`) catches from the EggaN cruise series (the
northern continental-slope survey).

## Approach

"EggaN" is a **cruise series**, code 16 in the `csindex` table (code ↔ name). The `cruiseseriescode` column is a comma-separated list, so match the code
anywhere in it. Filter `stnall` to that series and to `commonname == "brosme"`, drop bad
coordinates, then map with `ggOceanMaps`.

## Code

```r
library(tidyverse); library(DBI); library(duckdb); library(ggOceanMaps)

home <- if (.Platform$OS.type == "windows") Sys.getenv("USERPROFILE") else path.expand("~")
db_path <- file.path(home, "Fiskwise_data", "IMR_biotic_BES_database", "bioticexplorer.duckdb")
if (!file.exists(db_path)) { # legacy location, before Fiskwise_data
  db_path <- file.path(home, "IMR_biotic_BES_database", "bioticexplorer.duckdb")
}

con <- dbConnect(duckdb::duckdb(), dbdir = db_path, read_only = TRUE)
stnall  <- tbl(con, "stnall")
csindex <- tbl(con, "csindex")   # cruise-series lookup (loaded as standard in biotic-connect)

# 1. EggaN is cruise series 16. Do not search the names for "continental": that also
#    matches EggaS (25), and the names say "autumn"/"spring", not north/south.
#    See the nickname registry in knowledge/species-and-surveys.md.
csFilt <- "16"
csindex |> distinct(cruiseseriescode, name) |> filter(cruiseseriescode == csFilt) |>
  collect()   # sanity-check the name before relying on the code

# 2. comma-separated -> match the code anywhere in the list
filtExp <- paste(sapply(csFilt, function(k) paste0(
  "cruiseseriescode %like% '", k, ",%' | cruiseseriescode %like% '%,", k,
  "' | cruiseseriescode %like% '%,", k, ",%' | cruiseseriescode %in% c('", k, "')")),
  collapse = " | ")

# 3. filter to series + species + valid positions
sp <- stnall |>
  filter(!!!rlang::parse_exprs(filtExp)) |>
  filter(commonname == "brosme",
         !is.na(longitudestart), !is.na(latitudestart), latitudestart > 0) |>
  collect()

# 4. map
basemap(data = sp, bathymetry = TRUE) +
  ggspatial::geom_spatial_point(
    data = sp, aes(longitudestart, latitudestart, size = catchweight),
    color = "firebrick", alpha = 0.6) +
  labs(title = "Cusk (brosme) on EggaN", size = "Catch (kg)")

dbDisconnect(con, shutdown = TRUE)
```

## Expected output

A `ggOceanMaps` map of the Norwegian Sea / Barents Sea slope with points along the shelf
break, sized by catch weight. Row count ~ tens–hundreds of stations depending on years.

## Notes & caveats

- EggaN is code 16 and EggaS code 25. Both names contain "continental slope" and differ only
  by season ("autumn" vs "spring"), so select by code, not by name.
- For an interactive version use `leaflet` (see `../skills/biotic-maps/SKILL.md`).
- **Privacy:** slope-survey positions are usually fine to map internally, but check before
  sharing externally; don't commit the rendered figure.

## Related

- Skill: `../skills/biotic-maps/SKILL.md`, `../skills/biotic-query/SKILL.md`
- Knowledge: `../knowledge/species-and-surveys.md`
