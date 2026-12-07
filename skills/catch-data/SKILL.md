---
name: catch-data
description: Norwegian commercial catch data with RstoxUtils (sales notes since 2005 via the IMR API and older Excel files, ERS logbooks, FDIR codes). Use for landings, catch series, catches by gear or nation, logbook effort, or a catch input for spict-wise or gadget-wise.
license: MIT
---

<!-- pack-resources:start -->
**Pack resources:** the `BAIT` root is `~/.bait/config.json` → `bait_path`, else `~/.fiskwise/config.json` →
`components.BAIT.path`, else the checkout containing this skill. Paths such as `knowledge/`
and `project-template/` are relative to that root, never `../../` from a skills folder; resolve
links that leave this skill's folder against the source skill there. Use absolute paths.
<!-- pack-resources:end -->


# Norwegian catch data

[RstoxUtils](https://deepwaterimr.github.io/RstoxUtils/) reads the two Norwegian commercial
catch sources. Check function arguments in the installed package (`args()`, `?downloadLandings`)
and its articles on [sales notes](https://deepwaterimr.github.io/RstoxUtils/articles/LandingsData.html),
[ERS](https://deepwaterimr.github.io/RstoxUtils/articles/ERSdata.html) and
[codes](https://deepwaterimr.github.io/RstoxUtils/articles/CodeDefinitions.html). It needs
RstoxData (StoX, from GitHub) and BioticExplorerServer; follow `r-package-setup` and saved
install consent. RstoxUtils ≥ 0.6.1 works through `RstoxUtils::`; older versions need
`library(RstoxUtils)` first.

## Choose the source

| Need | Source | Function |
|---|---|---|
| Landings 2005 onward | IMR landings API (intranet) | `downloadLandings(species, years)` → `$summary` plus the sales-note tables (e.g. `$Produkt`) |
| Landings before 2005 | Annual Excel files on the IMR server | `readSluttseddelXLS(species, dataDir, years)` |
| Haul-level catch, position, depth, gear, effort (vessels ≥ 15 m) | FDIR ERS open data | `downloadERS(dest, years)` then `extractERS(path, species)` |
| Species, gear and area codes | Bundled FDIR code list | `FDIRcodes`; refresh with `readFdirCodes()` |

Species names are FDIR Norwegian names (`"Snabeluer"`, `"Blåkveite"`); look them up in
`FDIRcodes$speciesCodes` rather than from memory. Download only the years needed: all years
is slow and large. Run long downloads detached with a log.

## Settle before using the numbers

- **Units.** Sales-note `weight` is round weight (rundvekt) in kg; ERS `weight` is kg. Convert
  once, where the assessment requires (spict-wise works in tonnes).
- **Coverage.** Sales notes are landings at Norwegian facilities, by vessel nation. Other
  nations' catches come from ICES or working-group statistics (ices-wise `ices-catches`). ERS covers vessels ≥ 15 m only.
- **Splice.** Where the Excel series meets the API series (2005), compare overlapping totals
  and record the rule.
- **Area.** The sales-note `summary` has FDIR main area (`main_area`) and location
  (`sub_area`) but no ICES area. Never select by area label text: the raw
  `Fangstdata$Områdegruppering_bokmål` carries an ICES label ("ICES-avsnitt …") for catch years
  2005–2018 only, and FAO/NEAFC region names from 2019, so a label filter silently drops 2019
  onward. Get ICES areas in this order:
  1. An area-grouping code column. ERS has `Områdegruppering start (kode)` in every year, an
     FAO 27 code (`27_2_A_2` is ICES 27.2.a.2); check whether the sales-note tables carry the
     matching code column and use it if it is filled for all years.
  2. Otherwise map main area × location to ICES once: the dominant ICES area by landed weight
     in the years that carry the label, applied to all years. List unmapped pairs and their
     weight, and check annual totals by ICES area against official national landings (ICES
     catch statistics).

  Write the mapping and its check into the data report.
- **Checks.** No missing years (`setdiff(min(year):max(year), year)`); annual totals against the
  last working-group report; gear and nation splits plausible. FDIR text labels change case
  and trailing spaces between years (`"under 11 m"`, `"Under 11 m"`): normalise with
  `tolower(trimws())` before grouping, and prefer the numeric `vessel_length` in `summary`
  over the raw `Lengdegruppe_bokmål`.
- **ERS depth.** FDIR's open ERS files for 2024 onward (as published in 2026) report no sea
  depth; RstoxUtils ≥ 0.6.1 returns `NA` and warns, older versions return 0. Do not use
  depth from those years.

## Confidentiality

Sales notes and ERS records identify vessels, buyers and fishing positions. Keep raw extracts
in the project's ignored `data/source/`, never in a repository or a prompt to an external
service. Share annual totals and aggregates by gear, area or nation; follow
[`biotic-privacy`](../biotic-privacy/SKILL.md) for provider settings and sharing decisions.

## Outputs the assessment packs read

| Consumer | File | Shape |
|---|---|---|
| spict-wise | `data/output/<stock>_catches.rds` | `year` (integer), `total` (tonnes), no missing years |
| spict-wise | `data/output/<stock>_landings.rds` | One row per year, one column per country or fleet, plus `Other` |
| spict-wise | `data/output/<stock>_gear.rds` (optional) | `year`, `gear`, `tonnes` |
| gadget-wise (IMR format) | `data/source/landings.csv` | `year`, `fleet`, `tonnes`; `prepare_catches()` writes `catches_<Fleet>.csv` |

See spict-wise `knowledge/catch-data.md` and gadget-wise `knowledge/layouts.md` for how each
consumer uses them. Record sources, years, filters, the splice rule and the extraction date in
the project's memory or data report.
