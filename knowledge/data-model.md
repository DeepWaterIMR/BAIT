# The Biotic data model (what the agent needs to know)

NMD Biotic v3 is a **nested hierarchy**. BioticExplorerServer flattens it into a few wide,
joinable tables in DuckDB. You mostly work with **three**: `mission`, `stnall`, `indall`.

## The raw hierarchy

```
mission            one cruise / survey trip
└─ fishstation     one haul / station (position, time, gear, depths)
   └─ catchsample  one species-portion of a station's catch (commonname, weights, counts)
      └─ individual one measured fish (length, weight, sex, maturity)
         └─ agedetermination  one age reading of that fish (age, readability)
```

(There are more elements — `prey`, `tag`, `copepodedevstage`, etc. — but the above is the
backbone for almost every query.)

## The flattened tables you query

| Table | Made from | One row = | Use for |
|---|---|---|---|
| `mission` | mission | one cruise | cruise/survey overviews |
| `stnall` | mission + fishstation + catchsample | one species-portion of one station | catches, maps, CPUE, distribution |
| `indall` | stnall + individual + preferred agedetermination | one measured fish | length, weight, sex, maturity, age, life-history |
| `ageall` | + all age readings | one age reading | age-reading comparisons (if present) |

`stnall` and `indall` already contain the upstream columns (cruise, position, gear,
species…), so you rarely need manual joins.

> Built by `RstoxUtils::processBioticFile()` (same logic the server uses). The native mission
> key is `missiontype, startyear, platform, missionnumber`; `serialnumber` identifies a
> fishstation within it, followed by `catchsampleid` and `specimenid` lower in the hierarchy.
> BES also supplies the convenience field `missionid`, which is unique within one database build only. See
> [`sampling-units.md`](sampling-units.md) before constructing joins or haul summaries.

## High-value columns (verified against `coreDataList` + the XSD)

**`mission`** — `missiontype`, `missiontypename`, `startyear`, `platform`, `platformname`,
`missionnumber`, `callsignal`, `cruise`, `missionstartdate`, `missionstopdate`, `purpose`

**`stnall`** (mission + station + catch) — adds:
`serialnumber` (station id), `station`, `stationstartdate`, `stationstarttime`,
`longitudestart`, `latitudestart`, `bottomdepthstart`, `fishingdepthmin`, `gear`,
`distance`, `commonname`, `catchcategory`, `catchpartnumber`, `catchweight`, `catchcount`,
`lengthsampleweight`, `lengthsamplecount`. The DuckDB build also typically carries
geographic lookups such as `icesarea` — confirm with `colnames(stnall)`.

**`indall`** (stnall + individual + age) — adds:
`specimenid`, `sex`, `maturationstage`, `specialstage`, `length`, `individualweight`,
`age`, `readability`, `preferredagereading` (the preferred reading only).

**`ageall`** (indall + every age reading) — adds `agedeterminationid` and `numberofreads`
(readings per fish). Databases built with BioticExplorerServer before 0.8.15 counted
`numberofreads` over fish from different catch samples; rebuild before relying on it.

## ⚠️ Units & gotchas (get these right)

- **`length` is in METRES** (per the XSD). A 92 cm cod has `length = 0.92`. Present in cm
  with `round(length * 100, 6)`, never bare `length * 100`: the metre values are not exact in
  binary, so `0.58 * 100` is `57.99999999999999` and `floor()`, `cut()`, `hist()` or `>=` put the
  fish in the bin below. This hits 29, 57, 58, 113–116 cm and more (about 5 % of ling and tusk
  lengths) and leaves a spike next to an empty bin in length distributions. Rounding to 6
  decimals removes the error without changing any real length. Sort "largest" by `length`.
- **`individualweight` is in KILOGRAMS**; `catchweight` is in kg.
- **`indall` repeats the catchsample fields on every fish.** `catchweight`, `catchcount` and
  the station fields are copied to each individual row, so `sum(catchweight)` over `indall`
  multiplies the catch by the number of fish measured. Sum catches in `stnall`, or take
  `distinct()` catchsample rows from `indall` first.
- **Swept-area units:** `distance` is towed distance in **nautical miles**, while trawl
  spreads (`wingspread`, `trawldoorspread` in native Biotic; not in `stnall`, so often a
  nominal survey value) are in **metres**. Convert one before multiplying
  (1 nmi = 1852 m), and state the unit of the density (kg per km² or per nmi²).
- **`commonname` is in Norwegian** (`"torsk"`, `"brosme"`, `"lange"`, …). See
  [`species-and-surveys.md`](species-and-surveys.md) and [`field-glossary.md`](field-glossary.md).
- **`missiontype`** distinguishes survey vs. commercial data — research surveys are
  `missiontype %in% c("4", "5")`. See [`species-and-surveys.md`](species-and-surveys.md).
- **Coordinates** are `longitudestart` / `latitudestart` (decimal degrees). Filter out
  `NA` and obviously bad values (e.g. `latitudestart > 0`) before mapping.
- **Empty-catch stations** can have `commonname = NA` (stations retained without catch).
- **Codes** (gear, area, maturity stage…) are foreign keys into **NMDreference**; the
  glossary flags these. Resolve them with the in-database lookup tables (`gearindex`,
  `csindex`, `taxaindex`; see below) — read these from the database, don't call BES functions.

## Lookup / reference tables in the database

Besides the core tables, the DuckDB carries small reference tables you can `collect()` up
front (inspect what's present with `DBI::dbListTables(con)`):

| Table | Maps |
|---|---|
| `csindex` | cruise-series code → name |
| `gearindex` | gear code → name / category |
| `taxaindex` | taxon (`tsn`) → name + synonyms; **primary source for species names** |
| `codeindex` | simple coded fields; BES 0.8.5+ includes central `samplequality` and `gearcondition` lookups |
| `metadata` | latest build/update times, package version, schema version, update mode |
| `source_manifest` | administrative change signals used by `updateDatabase()`; not scientific data |

The lookup tables and metadata are written into DuckDB by **BioticExplorerServer**—query
them from the database; don't call BES fetch functions from BAIT. `source_manifest` is
created on the first incremental update.
`taxaindex` is present in databases compiled after the taxa table was added; if it's absent
in an older database, fall back to the species list in
[`species-and-surveys.md`](species-and-surveys.md).

The full, generated field dictionary is [`field-glossary.md`](field-glossary.md).
