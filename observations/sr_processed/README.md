# Processed and merged soil respiration

Nine existing site-level Bayesian SR products are included unchanged. The selected source for every file is `/xdisk/chopinsong/tianyihu/NEON_data_process/results/<SITE>/<SITE>_cdo_merge.nc`. Each was directly compared with the recorded downstream copy at `/xdisk/chopinsong/chopinsong/CTSM_inputdata/lnd/clm2/neon_ncar/NEON/eval_files/v4/<SITE>/<SITE>_cdo_merge.nc`: all nine are byte-identical. Source/destination comparisons also passed. Inspection and packaging: December 21, 2026; no regeneration or scientific revision.

## Coverage and variables

Each file has one `time` dimension, an `SR` rate in **g C m−2 s−1**, and optionally `SR_err` in the same units. Time is Gregorian, encoded as hours since January 1 of the first year listed; coordinates run 00:00 on the first date to 23:00 on the last. The files do not explicitly encode a time zone; the current input loader uses UTC. All timestamps are strictly increasing without duplicates; the hourly coordinate grids have no missing hours. NaN `_FillValue`/`missing_value` entries mark missing fluxes. Full coordinate coverage is not full valid coverage.


| Site/file | Coordinate dates | Hours | Finite SR | Missing SR | SR_err |
| --- | --- | --- | --- | --- | --- |
| [ABBY](ABBY_cdo_merge.nc) | 2019-01-01 to 2021-12-31 | 26304 | 26288 | 16 | yes |
| [JERC](JERC_cdo_merge.nc) | 2018-01-01 to 2023-12-31 | 52584 | 51906 | 678 | no |
| [OSBS](OSBS_cdo_merge.nc) | 2019-01-01 to 2021-12-31 | 26304 | 26075 | 229 | yes |
| [RMNP](RMNP_cdo_merge.nc) | 2019-01-01 to 2023-12-31 | 43824 | 35025 | 8799 | no |
| [SOAP](SOAP_cdo_merge.nc) | 2019-01-01 to 2021-12-31 | 26304 | 26215 | 89 | yes |
| [TALL](TALL_cdo_merge.nc) | 2018-01-01 to 2023-12-31 | 52584 | 51075 | 1509 | no |
| [TEAK](TEAK_cdo_merge.nc) | 2019-01-01 to 2022-12-31 | 35064 | 35047 | 17 | yes |
| [WREF](WREF_cdo_merge.nc) | 2019-01-01 to 2021-12-31 | 26304 | 26291 | 13 | yes |
| [YELL](YELL_cdo_merge.nc) | 2019-01-01 to 2022-12-31 | 35064 | 35035 | 29 | yes |

RMNP has yearly inputs beginning in 2018 but its retained merge begins in 2019; TEAK inputs begin in 2018 but its merge begins in 2019, and YELL inputs extend through 2023 but its merge ends in 2022. These existing selections are preserved. Missing SR ranges from 13 hours (WREF) to 8,799 (RMNP); no gaps were filled. All finite SR values are positive. No explicit QC flags are provided.

## Derivation and uncertainty

[Yearly plot-resolved inputs](../sr_neonsoilflux/README.md) were processed with NEON_data_process's Bayesian state-space model (seasonal, AR(1), plot and hour effects), exported by year, and **manually combined along time by Tianyi with CDO**. Retained NetCDF `history` attributes explicitly list `cdo mergetime` and the yearly filenames. These products are user-processed SR even though their downstream storage shares the provider evaluation root.

Inspected method reference: [TianyiHu123/NEON_data_process](https://github.com/TianyiHu123/NEON_data_process), branch `uapuma`, clean HEAD `ca258cfdd0ed2fa37f8dc7e8eea374d65b76e48a`, especially `Output_filtered_flx.py`. Its exporter combines IQR-filtered and peak-filtered posterior mean estimates; configured year exclusions can set entire years missing. The `plotmean` branch averages plot-level estimates and computes `SR_err` as their population standard deviation (`nanstd`, no standard-error reduction); `noplot` emits SR alone. The six files with SR_err are consistent with that branch, but file attributes give only units, and the exact historical generating revision/export options are unrecorded. Thus plot spread is the supported current-code interpretation, not a proven historical uncertainty definition or posterior credible interval. JERC, RMNP and TALL contain no SR_err; no replacement error was added.

The [inventory](../OBSERVATION_INVENTORY.md#3-sr-processed-using-neon_data_process) retains upstream extraction qualifications and fit-output locations. Full posteriors, ArviZ summaries, yearly intermediates, plots and logs remain on HPC. These merged products are reusable observations, not substitutes for the selection, uncertainty and calendar rules of the [calibration releases](../README.md).
