# NEON soil C/N integrated-stock table

The historical Puma `NEON_soilC_N_CN.csv` is retained unchanged as a reusable site-level soil-stock constraint. This packaging on December 21, 2026 adds no scientific revision or new observation date. The [CSV](NEON_soilC_N_CN.csv) contains nine data rows and five columns (650 bytes): ABBY, JERC, OSBS, RMNP, SOAP, TALL, TEAK, WREF and YELL. No measurement dates or time coverage are supplied in the inspected tables.

| Exact column | Meaning and units |
| --- | --- |
| `siteID` | NEON site identifier |
| `totalSoilC_gC_m2` | Integrated C stock, g C m−2 |
| `totalSoilN_gN_m2` | Integrated N stock, g N m−2 |
| `CN_ratio` | Total C stock divided by total N stock; mass ratio, g C per g N |
| `effectiveDepth_m` | Maximum biogeochemical layer bottom used for full-profile integration, m |

Effective depths are 2.00 m except RMNP (1.60), SOAP (2.13) and TEAK (2.05). These agree with the maximum layer bottoms in the inspected local source tables; they are not a uniform 2 m target or a measure of uncertainty.

## Source and method evidence

The selected source is `/home/u32/tianyihu/CTSM5.3.021/neon_surffiles/NEON_soilC_N_CN.csv` on UA-Puma. It was copied as a file and passed direct byte comparison; the original remains in place. The recorded upstream collection is NCAR–NEON `NEON/surf_files/v1/<SITE>_surfaceData.csv`; see the [soil inventory](../OBSERVATION_INVENTORY.md#7-soil-cn-source-tables-and-integrated-stocks) and [shared source record](../OBSERVATION_INVENTORY.md#5-shared-ncarneon-source-catalog). Local source tables for all nine sites were inspected. They contain horizon depths, concentrations and bulk-density fields, but no unit annotations or sampling dates. Their precise download vintage and equivalence to the upstream or Perlmutter copies have not been established.

The surviving `calc_neon_soilCN.py` in the same Puma directory states concentrations `carbonTot` and `nitrogenTot` in g kg−1 soil, density `bulkDensExclCoarseFrag` in g cm−3 and depths in cm. It converts depth to m, multiplies each row's density by its biogeochemical layer thickness and 1000 to form kg soil m−2, then interpolates that **mass** from bulk-density layer centers to biogeochemical centers. Before interpolation it averages masses at duplicate bulk-density centers and sorts the centers; NumPy interpolation uses endpoint values outside their range. It multiplies the interpolated mass by each concentration and sums row stocks. C:N is the ratio of summed stocks, not the mean of horizon ratios. No separate coarse-fragment correction or use of `estimatedOC` is implemented; the C input is `carbonTot`, so an independently verified organic-only definition is unavailable.

The current setting `TARGET_DEPTH_M = None` integrates the full profile and reports the maximum biogeochemical bottom. Optional depth truncation exists in the script, but its historical use is unknown. The script currently points to `/pscratch/sd/t/tianyihu/CTSM_Hu/neon_surffiles` and discovers all source tables there; it does not explain the nine-site selection in this retained CSV. It was read, never executed, during packaging.

Material method limitations: interpolation acts on thickness-weighted mass rather than density alone. TEAK has repeated biogeochemical horizons (19–43 and 43–67 cm); the current script sums those repeated rows without deduplicating horizons. TALL's retained C:N is unusually low (3.2523). These observations warrant care in interpretation; no values or methods were corrected. The source fields used by the script have no missing entries in these nine local tables, but this does not prove the historical inputs were identical.

The containing checkout is [ESCOMP/CTSM](https://github.com/ESCOMP/CTSM), branch `ctsm5.4.002_test`, inspected HEAD `a00a45929ba7b703d228bbb0aae05042ab57d3eb`. The entire `neon_surffiles/` directory, including the script, is **untracked**. Consequently there is no tracked script revision or established historical generating commit. The current script is only a method reference; neither HEAD nor file timestamps establish how or when this CSV was generated. Its inspected SHA-256 is `9cd8166c8573adda5800a7ff30aac7a1295cf171a795817948f42928b70a05e0`.

## QC, uncertainty and use

All retained numeric entries are finite and populated. The product contains no QC flags, uncertainty columns, replicate counts or uncertainty definition. The current script drops missing density-center/mass pairs, uses pandas sums that skip missing stocks, and emits a missing C:N for zero N; this describes code behavior, not a verified historical QC protocol. It supplies no explicit concentration screening, duplicate-horizon correction or uncertainty propagation. No missing values were filled or sites filtered for this copy.

The [calibration source inventory linked from Section 7](../OBSERVATION_INVENTORY.md#7-soil-cn-source-tables-and-integrated-stocks) records this product as a soil constraint source. Compatibility with a particular [calibration observation release](../OBSERVATION_INVENTORY.md#8-released-calibration-observations-and-supporting-copies) still requires its depth operator, selection and uncertainty definitions; the raw table alone is not a complete calibration release. Source tables and processing code remain on HPC. No equivalence with a Perlmutter copy is asserted.
