# NCAR–NEON v4 processed evaluation products

Included are the existing QC-filtered hourly carbon-flux NetCDF and annual-summary CSV for ABBY, JERC, OSBS, RMNP, SOAP, TALL, TEAK, WREF and YELL. Selected source: `/xdisk/chopinsong/chopinsong/CTSM_inputdata/lnd/clm2/neon_ncar/NEON/eval_files/v4/statistics/`. All 18 files were copied without reserialization and passed direct byte comparison on December 21, 2026. This is packaging, not a new observation revision.

## Files, variables and coverage

Hourly variables are exactly `NEE`, `GPP_DT`, `GPP_NT`, `ER_DT`, `ER_NT`, all in **g C m−2 s−1**. DT and NT identify daytime and nighttime partition methods; `NEE` is net ecosystem exchange and ER ecosystem respiration, not soil respiration alone. The one-dimensional Gregorian `time` is stored as hours since the site's initial date at 00:00. Actual hourly coordinates are at **:15**, reflecting paired half-hour centers; no rounding or clock shift was applied. The files do not explicitly declare a time zone. Coordinates are strictly increasing, with no duplicates or missing hourly steps; finite-data gaps remain extensive.


| Files | First coordinate | Last coordinate | Hours | Annual rows |
| --- | --- | --- | --- | --- |
| [ABBY hourly](ABBY_neon_eval_hourly.nc) / [annual](ABBY_annual_stats.csv) | 2018-01-01T00:15 | 2024-12-31T23:15 | 61368 | 35 |
| [JERC hourly](JERC_neon_eval_hourly.nc) / [annual](JERC_annual_stats.csv) | 2018-01-01T00:15 | 2024-12-31T23:15 | 61368 | 35 |
| [OSBS hourly](OSBS_neon_eval_hourly.nc) / [annual](OSBS_annual_stats.csv) | 2018-01-01T00:15 | 2024-12-31T23:15 | 61368 | 35 |
| [RMNP hourly](RMNP_neon_eval_hourly.nc) / [annual](RMNP_annual_stats.csv) | 2018-01-01T00:15 | 2024-12-31T23:15 | 61368 | 35 |
| [SOAP hourly](SOAP_neon_eval_hourly.nc) / [annual](SOAP_annual_stats.csv) | 2018-01-01T00:15 | 2024-12-31T23:15 | 61368 | 35 |
| [TALL hourly](TALL_neon_eval_hourly.nc) / [annual](TALL_annual_stats.csv) | 2018-01-01T00:15 | 2024-12-31T23:15 | 61368 | 35 |
| [TEAK hourly](TEAK_neon_eval_hourly.nc) / [annual](TEAK_annual_stats.csv) | 2018-06-01T00:15 | 2024-12-31T23:15 | 57744 | 35 |
| [WREF hourly](WREF_neon_eval_hourly.nc) / [annual](WREF_annual_stats.csv) | 2018-03-01T00:15 | 2024-12-31T23:15 | 59952 | 35 |
| [YELL hourly](YELL_neon_eval_hourly.nc) / [annual](YELL_annual_stats.csv) | 2018-09-01T00:15 | 2024-12-31T23:15 | 55536 | 35 |

Each annual CSV contains `year`, `variable`, `partition`, `units`, `mean`, `median`, `min`, `max`, `q05`, `q25`, `q50`, `q75`, `q95`, `n_valid_days`, `coverage_frac`. All cover 2018–2024 and have 35 rows (five variable/partition combinations × seven years). Units are `gC/m2/day`: statistics describe **daily totals within a year**, not annual sums. Quantiles describe temporal spread among valid daily totals, not measurement-error intervals. `n_valid_days` is a count; `coverage_frac` is valid days divided by days represented by the daily coordinate in that year, rounded to four decimals (not necessarily a complete calendar year for partial first years). NEE has no partition; its literal `NA` CSV label must not be mistaken for a measured missing flux.

## Source, processing and QC

Upstream is the [shared NCAR–NEON collection](../OBSERVATION_INVENTORY.md#5-shared-ncarneon-source-catalog), `NEON/eval_files/v4/<SITE>/<SITE>_eval_YYYY-MM.nc`. Bulk monthly downloads remain under the evaluation root on HPC. Catalog month spans in [inventory Section 6](../OBSERVATION_INVENTORY.md#6-ncarneon-evaluation-data--v4) are availability records, not valid measurement coverage.

The surviving `preprocess_neon_stats.py` under that root is not in a discoverable Git checkout; repository, branch and historical generating revision are unknown. Hourly attributes name this script and record QC, supporting it as a method reference. It concatenates monthly data, drops duplicate times, maps -9999 to missing, accepts NEE where `qfNEE == 0` and `NEE_fqc == 0`, and accepts partitioned GPP/ER where accepted NEE is finite and `GPP_fqc == 0`. It takes DT ER from `Reco_DT` and NT ER as `GPP_NT - NEE`. It averages half-hours leniently (one valid constituent suffices), trims incomplete coarsening groups, and converts µmol CO2 m−2 s−1 to g C m−2 s−1 using 12 × 10−6. The historical script revision and monthly download vintage remain unproven.

Its daily rule retains at least 18 valid hourly values, sums rate × 3600, then scales by 24 / valid-hour count. Annual statistics summarize those daily full-day equivalents. The files retain NaN fill values; no QC flag arrays or uncertainty fields survive in the hourly output, only the global QC description. The attribute text `(~NEE valid)` is ambiguous prose; the inspected code requires **nonmissing accepted NEE**. No new DT/NT combination, uncertainty rule, hourly series or summary was generated.

SOAP has **zero finite GPP_NT and ER_NT values**. NT GPP and NT ER can be negative at other sites; these values are preserved. The following counts and valid endpoints distinguish actual data support from the coordinate span (interior gaps remain).

| Site | Variable | Finite hours | Missing hours | First finite coordinate | Last finite coordinate |
| --- | --- | --- | --- | --- | --- |
| ABBY | NEE | 15778 | 45590 | 2018-01-01T02:15 | 2024-09-30T23:15 |
| ABBY | GPP_DT | 15778 | 45590 | 2018-01-01T02:15 | 2024-09-30T23:15 |
| ABBY | GPP_NT | 15778 | 45590 | 2018-01-01T02:15 | 2024-09-30T23:15 |
| ABBY | ER_DT | 15778 | 45590 | 2018-01-01T02:15 | 2024-09-30T23:15 |
| ABBY | ER_NT | 15778 | 45590 | 2018-01-01T02:15 | 2024-09-30T23:15 |
| JERC | NEE | 20299 | 41069 | 2018-01-01T11:15 | 2024-12-31T23:15 |
| JERC | GPP_DT | 20299 | 41069 | 2018-01-01T11:15 | 2024-12-31T23:15 |
| JERC | GPP_NT | 20299 | 41069 | 2018-01-01T11:15 | 2024-12-31T23:15 |
| JERC | ER_DT | 20299 | 41069 | 2018-01-01T11:15 | 2024-12-31T23:15 |
| JERC | ER_NT | 20299 | 41069 | 2018-01-01T11:15 | 2024-12-31T23:15 |
| OSBS | NEE | 16627 | 44741 | 2019-09-15T17:15 | 2024-12-31T23:15 |
| OSBS | GPP_DT | 16627 | 44741 | 2019-09-15T17:15 | 2024-12-31T23:15 |
| OSBS | GPP_NT | 16627 | 44741 | 2019-09-15T17:15 | 2024-12-31T23:15 |
| OSBS | ER_DT | 16627 | 44741 | 2019-09-15T17:15 | 2024-12-31T23:15 |
| OSBS | ER_NT | 16627 | 44741 | 2019-09-15T17:15 | 2024-12-31T23:15 |
| RMNP | NEE | 33300 | 28068 | 2018-01-01T04:15 | 2024-12-30T22:15 |
| RMNP | GPP_DT | 33300 | 28068 | 2018-01-01T04:15 | 2024-12-30T22:15 |
| RMNP | GPP_NT | 33300 | 28068 | 2018-01-01T04:15 | 2024-12-30T22:15 |
| RMNP | ER_DT | 33300 | 28068 | 2018-01-01T04:15 | 2024-12-30T22:15 |
| RMNP | ER_NT | 33300 | 28068 | 2018-01-01T04:15 | 2024-12-30T22:15 |
| SOAP | NEE | 21399 | 39969 | 2018-01-01T03:15 | 2024-12-31T23:15 |
| SOAP | GPP_DT | 21375 | 39993 | 2018-01-01T03:15 | 2024-12-31T23:15 |
| SOAP | GPP_NT | 0 | 61368 | none | none |
| SOAP | ER_DT | 21399 | 39969 | 2018-01-01T03:15 | 2024-12-31T23:15 |
| SOAP | ER_NT | 0 | 61368 | none | none |
| TALL | NEE | 18367 | 43001 | 2018-01-25T03:15 | 2024-12-28T23:15 |
| TALL | GPP_DT | 18367 | 43001 | 2018-01-25T03:15 | 2024-12-28T23:15 |
| TALL | GPP_NT | 18367 | 43001 | 2018-01-25T03:15 | 2024-12-28T23:15 |
| TALL | ER_DT | 18367 | 43001 | 2018-01-25T03:15 | 2024-12-28T23:15 |
| TALL | ER_NT | 18367 | 43001 | 2018-01-25T03:15 | 2024-12-28T23:15 |
| TEAK | NEE | 20265 | 37479 | 2018-07-01T01:15 | 2024-12-31T23:15 |
| TEAK | GPP_DT | 20265 | 37479 | 2018-07-01T01:15 | 2024-12-31T23:15 |
| TEAK | GPP_NT | 20265 | 37479 | 2018-07-01T01:15 | 2024-12-31T23:15 |
| TEAK | ER_DT | 20265 | 37479 | 2018-07-01T01:15 | 2024-12-31T23:15 |
| TEAK | ER_NT | 20265 | 37479 | 2018-07-01T01:15 | 2024-12-31T23:15 |
| WREF | NEE | 13484 | 46468 | 2018-04-21T16:15 | 2024-12-24T02:15 |
| WREF | GPP_DT | 13483 | 46469 | 2018-07-01T00:15 | 2024-12-24T02:15 |
| WREF | GPP_NT | 13484 | 46468 | 2018-04-21T16:15 | 2024-12-24T02:15 |
| WREF | ER_DT | 13484 | 46468 | 2018-04-21T16:15 | 2024-12-24T02:15 |
| WREF | ER_NT | 13484 | 46468 | 2018-04-21T16:15 | 2024-12-24T02:15 |
| YELL | NEE | 12537 | 42999 | 2019-01-09T00:15 | 2024-12-31T23:15 |
| YELL | GPP_DT | 12537 | 42999 | 2019-01-09T00:15 | 2024-12-31T23:15 |
| YELL | GPP_NT | 12537 | 42999 | 2019-01-09T00:15 | 2024-12-31T23:15 |
| YELL | ER_DT | 12537 | 42999 | 2019-01-09T00:15 | 2024-12-31T23:15 |
| YELL | ER_NT | 12537 | 42999 | 2019-01-09T00:15 | 2024-12-31T23:15 |

## Relationships

The [merged SR products](../sr_processed/README.md) sharing the evaluation storage root are user-processed NEON_data_process outputs, not provider evaluation products. These general hourly/annual products also differ from the matched, calendar-transformed and uncertainty-bearing [calibration releases](../README.md); their site lists alone do not establish compatibility. No source-copy equivalence across machines is asserted.
