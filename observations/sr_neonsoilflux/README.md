# Yearly SR inputs extracted using neonSoilFlux

These existing hourly, plot-resolved soil-respiration inputs precede Bayesian processing. Included files were copied unchanged from `/xdisk/chopinsong/tianyihu/NEON_data_process/data/<SITE>/<SITE>_<YEAR>_hourly_gC_allpos.csv` on December 21, 2026; preparation is not an observation date. All source/destination byte comparisons passed. No generator, filter or conversion was run.

## Contents and interpretation

Exact columns are `startDateTime`, `site`, `horizontalPosition`, `flux`, `flux_err`, `flux_gC`, `flux_err_gC`. `site` and `horizontalPosition` identify site and plot/chamber. Timestamps carry UTC offsets and span January 1 00:00 through December 31 23:00 in each filename year, including leap days. There are no duplicate timestamp/plot pairs. Plot sets can vary by year (notably TALL); see the table. Blank flux cells are missing, not zero. All finite `flux_gC` entries are positive; this finding does not identify historical filtering.

The consuming exporter labels its unchanged flux scale g C m−2 s−1, supporting that interpretation for `flux_gC` and `flux_err_gC`. The CSV headers themselves do not encode area/time units. Historical conversion provenance and raw `flux`/`flux_err` units are not independently established by the surviving yearly aggregation script, which is unavailable. Treat raw-unit interpretation as unresolved. The `_err` fields are retained, but their statistical meaning (standard deviation, standard error or interval) is unknown; they are not established Bayesian posterior uncertainties. There are no explicit QC flag columns.

Included payload: 40 CSVs, 142,817,503 bytes.

| File (full calendar year) | Rows | Plot IDs | Missing flux_gC |
| --- | --- | --- | --- |
| [ABBY/ABBY_2019_hourly_gC_allpos.csv](ABBY/ABBY_2019_hourly_gC_allpos.csv) | 35040 | 2,3,4,5 | 1464 |
| [ABBY/ABBY_2020_hourly_gC_allpos.csv](ABBY/ABBY_2020_hourly_gC_allpos.csv) | 35136 | 2,3,4,5 | 12815 |
| [ABBY/ABBY_2021_hourly_gC_allpos.csv](ABBY/ABBY_2021_hourly_gC_allpos.csv) | 35040 | 2,3,4,5 | 2883 |
| [JERC/JERC_2018_hourly_gC_allpos.csv](JERC/JERC_2018_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 14603 |
| [JERC/JERC_2019_hourly_gC_allpos.csv](JERC/JERC_2019_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 6088 |
| [JERC/JERC_2020_hourly_gC_allpos.csv](JERC/JERC_2020_hourly_gC_allpos.csv) | 43920 | 1,2,3,4,5 | 4764 |
| [JERC/JERC_2021_hourly_gC_allpos.csv](JERC/JERC_2021_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 6356 |
| [JERC/JERC_2022_hourly_gC_allpos.csv](JERC/JERC_2022_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 6556 |
| [JERC/JERC_2023_hourly_gC_allpos.csv](JERC/JERC_2023_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 17427 |
| [OSBS/OSBS_2019_hourly_gC_allpos.csv](OSBS/OSBS_2019_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 6128 |
| [OSBS/OSBS_2020_hourly_gC_allpos.csv](OSBS/OSBS_2020_hourly_gC_allpos.csv) | 43920 | 1,2,3,4,5 | 12152 |
| [OSBS/OSBS_2021_hourly_gC_allpos.csv](OSBS/OSBS_2021_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 4402 |
| [RMNP/RMNP_2018_hourly_gC_allpos.csv](RMNP/RMNP_2018_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 30957 |
| [RMNP/RMNP_2019_hourly_gC_allpos.csv](RMNP/RMNP_2019_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 20776 |
| [RMNP/RMNP_2020_hourly_gC_allpos.csv](RMNP/RMNP_2020_hourly_gC_allpos.csv) | 43920 | 1,2,3,4,5 | 13922 |
| [RMNP/RMNP_2021_hourly_gC_allpos.csv](RMNP/RMNP_2021_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 28248 |
| [RMNP/RMNP_2022_hourly_gC_allpos.csv](RMNP/RMNP_2022_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 17183 |
| [RMNP/RMNP_2023_hourly_gC_allpos.csv](RMNP/RMNP_2023_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 20423 |
| [SOAP/SOAP_2019_hourly_gC_allpos.csv](SOAP/SOAP_2019_hourly_gC_allpos.csv) | 35040 | 1,2,3,5 | 12826 |
| [SOAP/SOAP_2020_hourly_gC_allpos.csv](SOAP/SOAP_2020_hourly_gC_allpos.csv) | 35136 | 1,2,3,5 | 5615 |
| [SOAP/SOAP_2021_hourly_gC_allpos.csv](SOAP/SOAP_2021_hourly_gC_allpos.csv) | 35040 | 1,2,3,5 | 4341 |
| [TALL/TALL_2018_hourly_gC_allpos.csv](TALL/TALL_2018_hourly_gC_allpos.csv) | 26280 | 1,3,5 | 6529 |
| [TALL/TALL_2019_hourly_gC_allpos.csv](TALL/TALL_2019_hourly_gC_allpos.csv) | 26280 | 1,3,5 | 6599 |
| [TALL/TALL_2020_hourly_gC_allpos.csv](TALL/TALL_2020_hourly_gC_allpos.csv) | 26352 | 1,3,5 | 8339 |
| [TALL/TALL_2021_hourly_gC_allpos.csv](TALL/TALL_2021_hourly_gC_allpos.csv) | 26280 | 1,3,5 | 9150 |
| [TALL/TALL_2022_hourly_gC_allpos.csv](TALL/TALL_2022_hourly_gC_allpos.csv) | 35040 | 1,3,4,5 | 11672 |
| [TALL/TALL_2023_hourly_gC_allpos.csv](TALL/TALL_2023_hourly_gC_allpos.csv) | 35040 | 1,3,4,5 | 20093 |
| [TEAK/TEAK_2018_hourly_gC_allpos.csv](TEAK/TEAK_2018_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 27853 |
| [TEAK/TEAK_2019_hourly_gC_allpos.csv](TEAK/TEAK_2019_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 19377 |
| [TEAK/TEAK_2020_hourly_gC_allpos.csv](TEAK/TEAK_2020_hourly_gC_allpos.csv) | 43920 | 1,2,3,4,5 | 15925 |
| [TEAK/TEAK_2021_hourly_gC_allpos.csv](TEAK/TEAK_2021_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 12708 |
| [TEAK/TEAK_2022_hourly_gC_allpos.csv](TEAK/TEAK_2022_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 24862 |
| [WREF/WREF_2019_hourly_gC_allpos.csv](WREF/WREF_2019_hourly_gC_allpos.csv) | 26280 | 3,4,5 | 6942 |
| [WREF/WREF_2020_hourly_gC_allpos.csv](WREF/WREF_2020_hourly_gC_allpos.csv) | 26352 | 3,4,5 | 8035 |
| [WREF/WREF_2021_hourly_gC_allpos.csv](WREF/WREF_2021_hourly_gC_allpos.csv) | 26280 | 3,4,5 | 4488 |
| [YELL/YELL_2019_hourly_gC_allpos.csv](YELL/YELL_2019_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 26136 |
| [YELL/YELL_2020_hourly_gC_allpos.csv](YELL/YELL_2020_hourly_gC_allpos.csv) | 43920 | 1,2,3,4,5 | 27948 |
| [YELL/YELL_2021_hourly_gC_allpos.csv](YELL/YELL_2021_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 30597 |
| [YELL/YELL_2022_hourly_gC_allpos.csv](YELL/YELL_2022_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 23172 |
| [YELL/YELL_2023_hourly_gC_allpos.csv](YELL/YELL_2023_hourly_gC_allpos.csv) | 43800 | 1,2,3,4,5 | 37693 |

## Derivation and provenance limits

As recorded in [inventory Section 2](../OBSERVATION_INVENTORY.md#2-sr-extracted-using-neonsoilflux), monthly neonSoilFlux outputs on Perlmutter under `/global/common/software/m4803/neon_sr/sites/<SITE>/` were assembled into these yearly inputs. **The original all-sites extraction wrapper is lost; the monthly-to-yearly aggregation script is unavailable; Tianyi recalls Marshall diffusivity, but that is unconfirmed.** Monthly storage contains both Marshall and MQ variants. Neither `allpos` nor the filename establishes filtering or units. Monthly extracts, plots and logs remain on HPC.

The inspected consumer is [TianyiHu123/NEON_data_process](https://github.com/TianyiHu123/NEON_data_process), branch `uapuma`, clean HEAD `ca258cfdd0ed2fa37f8dc7e8eea374d65b76e48a`. `main/data_io.py` parses timestamps as UTC, coerces invalid/nonfinite flux to missing, masks nonpositive flux, averages within plot/hour and constructs a complete hourly × plot grid with missing values retained. These are current consuming-code behaviors, not proof of the historical yearly preparation or an instruction applied during copying. Its `Output_filtered_flx.py` supplies the flux-unit reference. The extraction repository is [neonSoilFlux](https://github.com/TianyiHu123/neonSoilFlux); the inventory retains its pinned monthly-runner reference, not a proven historical generating commit.

The [processed SR family](../README.md) records the separate Bayesian reconstruction and merged outputs. These yearly inputs are neither the final site-level SR product nor a complete calibration observation release.
