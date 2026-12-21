# Observation data inventory

**Scope and model-input ownership accepted: December 20, 2026. Publication and coordination review completed: December 21, 2026.** All five agreed existing families are published with their original definitions and limitations. The [observation index](README.md) records the review scope; subsequent publication work moves to native and fixed-EFC PPE2 surrogates.

**Intended hub location:** `observations/OBSERVATION_INVENTORY.md`.

This is a compact guide to the observation products we can locate and use. It records the files to retain, where they are stored and how they were derived. Tianyi has confirmed the source/storage information below. The supplied source catalog and linked code were inspected; HPC directories and data payloads were not accessed or copied into the hub during that December 20 inventory. On December 21, 2026, the Puma soil C/N table, script and nine relevant source tables were inspected and the unchanged stock CSV and description were published in the hub; subsequent family inspections are dated in their sections below.

## 1. Observation products in scope

| Product family | Main retained products or descriptions |
| --- | --- |
| **SR extracted using neonSoilFlux** | Final yearly `<SITE>_<YEAR>_hourly_gC_allpos.csv`; monthly extraction and preparation are brief derivation notes |
| **SR processed using NEON_data_process** | Final `<SITE>_cdo_merge.nc`; Bayesian fits, yearly exports and manual time merge are brief derivation notes |
| **NCAR–NEON v4 evaluation data** | Source/version and storage description, with useful processed hourly/annual products; bulk downloaded monthly files remain on HPC by default |
| **Soil C/N sources and integrated stocks** | Source-table description, reusable `NEON_soilC_N_CN.csv`, effective-depth/method information, and selected source tables where useful |
| **Released calibration observations** | Complete identified releases with their existing calendar, selection and uncertainty definitions |

Useful small observation copies can remain with their calibration/experiment result packages and link the source release. Intermediate stages do not each need a separate hub dataset record.

The nine sites are **ABBY, JERC, OSBS, RMNP, SOAP, TALL, TEAK, WREF and YELL**. Tianyi confirms yearly SR input data and merged SR products for all nine. The ABBY SR example covers 2019–2021; actual coverage of each retained product comes from its files. Catalog coverage for evaluation data is recorded separately below.

## 2. SR extracted using neonSoilFlux

**December 21, 2026 payload inspection:** [SR extracted using neonSoilFlux](sr_neonsoilflux/README.md) published in the hub. 40 unchanged yearly CSVs for nine sites, 142,817,503 bytes, with coverage and method description. Existing scientific definitions and historical provenance qualifications are preserved.

| Description | Current information |
| --- | --- |
| **Purpose and contents** | Hourly, plot-resolved SR estimates before Bayesian processing, assembled into yearly CSVs from monthly neonSoilFlux outputs. The hub retains these prepared yearly files. |
| **Extraction repository and machine** | [TianyiHu123/neonSoilFlux](https://github.com/TianyiHu123/neonSoilFlux), run on **Perlmutter**. |
| **Source monthly files — stage A** | `/global/common/software/m4803/neon_sr/sites/<SITE>/`; includes `<SITE>_<YYYY-MM>_all_flux_Marshall.csv` and `<SITE>_<YYYY-MM>_all_flux_MQ.csv`, with diagnostic figures and logs. |
| **Final yearly files — stage B** | On **UA-Puma**: `/xdisk/chopinsong/tianyihu/NEON_data_process/data/<SITE>/<SITE>_<YEAR>_hourly_gC_allpos.csv`. |
| **How derived** | Monthly extracted flux data were assembled into yearly hourly CSVs for the Bayesian processor. Tianyi's original all-sites extraction scripts are lost, and the aggregation script is currently unavailable. |
| **Method qualification** | **Tianyi believes the yearly inputs use the Marshall diffusivity results; this is unconfirmed.** The source directory contains both Marshall and MQ variants. Preserve this qualification in the dataset description. |
| **File/use guide** | The processor reads `startDateTime`, `horizontalPosition` and `flux_gC`. Preserve the existing values and column names. Add actual time coverage and units from the files when preparing the hub copy; no new conversion or filtering is part of this inventory update. |

**Known ABBY examples:**

```text
/xdisk/chopinsong/tianyihu/NEON_data_process/data/ABBY/ABBY_2019_hourly_gC_allpos.csv
/xdisk/chopinsong/tianyihu/NEON_data_process/data/ABBY/ABBY_2020_hourly_gC_allpos.csv
/xdisk/chopinsong/tianyihu/NEON_data_process/data/ABBY/ABBY_2021_hourly_gC_allpos.csv
```

**What stays on HPC:** monthly Marshall/MQ extracts, extraction plots and logs. Their location and the short derivation above are sufficient for this hub entry; they do not need separate inventory records or hub copies.

**Repository reference:** the current [site/month runner](https://github.com/TianyiHu123/neonSoilFlux/blob/2bb027512113ece42362d64a3ff5c6bee0a4c655/scripts/run_neon_site_month.R) writes both Marshall and MQ CSVs. This supports the filename meanings, but does not recover the historical all-sites wrapper or establish which variant fed the yearly files. The [Bayesian input loader](https://github.com/TianyiHu123/NEON_data_process/blob/ca258cfdd0ed2fa37f8dc7e8eea374d65b76e48a/main/data_io.py) establishes the yearly filename and working columns.

## 3. SR processed using NEON_data_process

**December 21, 2026 payload inspection:** [SR processed using NEON_data_process](sr_processed/README.md) published in the hub. Nine unchanged merged NetCDFs, 6,823,329 bytes; both recorded source copies byte-identical. Existing scientific definitions and historical provenance qualifications are preserved.

| Description | Current information |
| --- | --- |
| **Purpose and contents** | Site-level SR reconstructed with the Bayesian state-space model, exported by year and then combined along time. The hub retains the final merged NetCDF for each site. |
| **Processing repository and machine** | [TianyiHu123/NEON_data_process, uapuma](https://github.com/TianyiHu123/NEON_data_process/tree/uapuma), run on **UA-Puma**. |
| **Inputs** | The nine-site yearly CSVs in Section 2. |
| **Fit outputs — stage C** | `/xdisk/chopinsong/tianyihu/NEON_data_process/results/<SITE>/<YEAR>/<SITE>_<YEAR>_posterior.nc` and `<SITE>_<YEAR>_arviz_summary.csv`, with fit figures in the same site/year directory. |
| **Yearly processed outputs — stage D** | `/xdisk/chopinsong/tianyihu/NEON_data_process/results/<SITE>/<SITE>_<YEAR>.csv` and `.nc`, with filtered figures. |
| **Final merged product** | `/xdisk/chopinsong/tianyihu/NEON_data_process/results/<SITE>/<SITE>_cdo_merge.nc`. |
| **Downstream copy** | `/xdisk/chopinsong/chopinsong/CTSM_inputdata/lnd/clm2/neon_ncar/NEON/eval_files/v4/<SITE>/<SITE>_cdo_merge.nc`. Tianyi confirms all nine sites are present in this collection. |
| **How derived** | Yearly inputs → state-space fit → filtered site/year SR export → **Tianyi's manual CDO combination along the time axis**. |
| **QC and uncertainty** | Preserve the existing missing values and any `SR_err` field. Describe the retained export variant and error meaning using the files and known processing record. The current exporter uses gC m−2 s−1; in `plotmean`, `SR_err` represents spread among plot-level estimates, while `noplot` exports SR without that field. Current code is a method reference, not proof of the exact revision used for every historical file. |
| **File/use guide** | Retain one identified merged file per site, recording which HPC location supplied it. The two storage locations do not require two hub copies. If their contents differ, identify which version the hub entry represents. |

**What stays on HPC:** full posteriors, ArviZ summaries, fitting/filtered figures, yearly processed CSV/NetCDF intermediates and logs. Their paths and role are retained above; they are not additional hub datasets.

Code references: [fit outputs](https://github.com/TianyiHu123/NEON_data_process/blob/ca258cfdd0ed2fa37f8dc7e8eea374d65b76e48a/Data_process.py), [processed SR exporter](https://github.com/TianyiHu123/NEON_data_process/blob/ca258cfdd0ed2fa37f8dc7e8eea374d65b76e48a/Output_filtered_flx.py). The actual directories, nine-site holdings and manual CDO operation are supplied by Tianyi.

## 4. Short provenance notes to preserve

- Original all-sites neonSoilFlux extraction scripts: **lost**.
- Monthly-to-yearly aggregation script: **currently unavailable**.
- Marshall as the source of the yearly CSVs: **Tianyi's recollection, unconfirmed**.
- Exact historical processing revisions and full source-year lists: add them if readily available; do not make recovering unavailable history a prerequisite for recording and retaining the existing products.

These are limitations of the surviving provenance, not instructions to rerun or reconstruct the datasets. Future agents should preserve existing product identity and label any later regeneration separately.

## 5. Shared NCAR–NEON source catalog

The shared source is [NEON's neon-ncar collection](https://storage.neonscience.org/neon-ncar/). Its [listing.csv](https://storage.neonscience.org/neon-ncar/listing.csv) catalogs available objects; Tianyi supplied a snapshot on December 20. The columns are `object`, `last_modified` and `etag`. It covers several collections, including observations, atmospheric inputs, soil sources and simulation/restart products. Catalog membership alone does not make an object an observation.

The pinned [CESM input-data configuration](https://github.com/ESMCI/ccs_config_cesm/blob/33bbdd887dc83fa8e0e2166ad790daf6dca64fba/config_inputdata.xml) declares the NEON server and `../listing.csv`. In current CTSM, [run_tower.py](https://github.com/ESCOMP/CTSM/blob/7b0e19092e2decddf5b6b2729c706ee0e3e3199f/python/ctsm/site_and_regional/run_tower.py) reads the catalog to discover site/version/date availability and restart names; [tower_site.py](https://github.com/ESCOMP/CTSM/blob/7b0e19092e2decddf5b6b2729c706ee0e3e3199f/python/ctsm/site_and_regional/tower_site.py) invokes the case input-data check/download machinery separately. This establishes the source-discovery mechanism, not the historical CTSM revision used for every local download.

Keep this source reference once. Each retained product records the collection/version it actually uses; the hub does not need another full per-object catalog or copies of every item listed online.

## 6. NCAR–NEON evaluation data — v4

**December 21, 2026 payload inspection:** [NCAR–NEON v4 evaluation data](ncar_neon_v4/README.md) published in the hub. Nine hourly NetCDFs and nine annual CSVs, 26,153,716 bytes, unchanged; variable-specific valid coverage documented. Existing scientific definitions and historical provenance qualifications are preserved.

| Description | Confirmed information |
| --- | --- |
| **Purpose and source** | Evaluation products downloaded from [NEON/eval_files/v4](https://storage.neonscience.org/neon-ncar/NEON/eval_files/v4/), including GPP, NEE, ecosystem respiration and related evaluation variables |
| **Downloaded monthly files** | `/xdisk/chopinsong/chopinsong/CTSM_inputdata/lnd/clm2/neon_ncar/NEON/eval_files/v4/<SITE>/<SITE>_eval_YYYY-MM.nc` |
| **Processed hourly product** | Under the same root: `statistics/<SITE>_neon_eval_hourly.nc` |
| **Annual summaries** | Under the same root: `statistics/<SITE>_annual_stats.csv` |
| **Processing reference** | `preprocess_neon_stats.py` under that evaluation root; source paths and identities also appear in the [four-site calibration source inventory](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/summaries/iter013/PPE2_INTEGRATION_READINESS.md) |
| **Hub treatment** | Describe the source and retained processing; retain useful processed products. Bulk monthly downloads remain on HPC by default. Calibration-specific reconstructions remain identified within their releases. |

Tianyi confirmed the monthly/site-directory and processed-data organization. The monthly files are provider evaluation products, which already include processing and partitioned estimates. Preserve the actual variable units, QC flags and missing values when preparing a hub entry.

**Monthly evaluation files in the supplied catalog snapshot:**

| Sites | First–last listed month | Files per site |
| --- | --- | ---: |
| ABBY, JERC, OSBS, RMNP, SOAP, TALL | January 2018–December 2024 | 84 |
| TEAK | June 2018–December 2024 | 79 |
| WREF | March 2018–December 2024 | 82 |
| YELL | September 2018–December 2024 | 76 |

These are online catalog entries, not a local download audit or counts of valid measurements. The processed/calibration products can have additional gaps and selection rules. The same monthly spans are listed for each site's v4 atmospheric forcing in this snapshot.

## 7. Soil C/N source tables and integrated stocks

The [retained soil C/N table and method description](soil_cn/README.md) were prepared from the verified Puma source on December 21, 2026: nine rows, five columns, 650 bytes, direct byte comparison passed. This is packaging of the historical product, not regeneration.

| Item | Location or role |
| --- | --- |
| **Upstream source tables** | The supplied catalog lists `https://storage.neonscience.org/neon-ncar/NEON/surf_files/v1/<SITE>_surfaceData.csv` |
| **Puma soil root** | `/home/u32/tianyihu/CTSM5.3.021/neon_surffiles` |
| **Perlmutter soil-input root** | `/pscratch/sd/t/tianyihu/CTSM_Hu/neon_surffiles` |
| **Site source files** | `<SITE>_surfaceData.csv` under the corresponding soil root |
| **Integrated-stock product on Puma** | `NEON_soilC_N_CN.csv`, containing site ID, C stock, N stock, C:N and effective depth |
| **Recorded processing script on Puma** | `calc_neon_soilCN.py` in the same directory; inspected and untracked in ESCOMP/CTSM, branch `ctsm5.4.002_test`, HEAD `a00a45929ba7b703d228bbb0aae05042ab57d3eb`; historical generating revision unknown |
| **Hub availability** | [CSV](soil_cn/NEON_soilC_N_CN.csv) and [description](soil_cn/README.md) published in the hub from the exact Puma root above. Upstream tables and code remain on HPC; source vintage and Perlmutter equivalence unverified. See the description for units, repeated TEAK horizons and method limitations. |

These soil-source CSVs belong with observations because they supply observed soil properties/stock constraints. A generated model surface NetCDF is a model input and is covered by the accepted experiment-record boundary below. Reuse the soil source record across both uses.

Source references: [calibration source inventory](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/summaries/iter013/PPE2_INTEGRATION_READINESS.md) and [EFC soil-input documentation](https://github.com/TianyiHu123/efc-model-refactor/blob/832920312e1fb3ef3f76f123ac1c4eabaeb4084b/README.md).

## 8. Released calibration observations and supporting copies

**December 21, 2026 payload inspection:** [Calibration observation releases](calibration_releases/README.md) published in the hub. Complete release_0001, release_0002 and release_0003 trees, including uncertainty/operator arrays and companion metadata; byte comparisons and original manifests passed. Existing scientific definitions and historical provenance qualifications are preserved.

Keep the existing agreement to retain complete identified calibration observation releases:

| Release | Sites |
| --- | --- |
| `release_0001` | ABBY, JERC |
| `release_0002` | ABBY, JERC |
| `release_0003` | ABBY, JERC, OSBS, SOAP |

**Puma publication root:** `/xdisk/chopinsong/tianyihu/E3SM_out/SOIL_project/mcmc_optimization/observation_products`.

A recorded Perlmutter `release_0002` copy is at `/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/observation_products/release_0002`; its identity against the Puma copy remains unverified. These releases include their own observation selection/aggregation and compatible model uncertainty/depth information. [Release integration record](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/summaries/iter014/PPE2_INTEGRATION_VALIDATION.md).

Small observation copies in `F02_plotting_data.npz` and the supplied ELM diagnostic archive remain supporting data for their owning scientific results. They link back to the observation source/release and do not create another independent observation version.

## 9. Atmospheric forcing and model surface files — accepted placement

**Accepted:** record forcing and generated surface inputs with the model experiments, using the existing experiment configuration as the detailed source. Keep only the shared source reference/cross-link in the observations area. A shared input description may be reused by campaigns that use the same inputs; each campaign still identifies its actual version and configured paths.

The reason is scientific role: forcing and surface inputs help define the simulation being evaluated. The observations area supplies the evaluation/calibration targets. The underlying soil-source CSV can be referenced by both.

**Source and confirmed backup:**

- Atmospheric source pattern in the supplied catalog: `https://storage.neonscience.org/neon-ncar/NEON/atm/cdeps/v4/<SITE>/<SITE>_atm_YYYY-MM.nc`.
- Tianyi confirms the UA-Puma backup: `/xdisk/chopinsong/chopinsong/CTSM_inputdata/atm/cdeps/NEON/v4/<SITE>/`.
- Tianyi confirms use of this shared NEON source for forcing/surface inputs across the project sites. Configured model inputs may include preparation beyond the downloaded source files.

**Perlmutter examples recovered from existing experiment configurations:**

| Site | Configured atmospheric `metdir` | Configured surface filename in that directory |
| --- | --- | --- |
| ABBY | `/pscratch/sd/t/tianyihu/E3SM_out/PTCLM/NEON/CTSM_NEON/ABBY` | `surfdata_1x1_NEON_ABBY_hist_2000_c260408.nc` |
| JERC | `/pscratch/sd/t/tianyihu/E3SM_out/PTCLM/NEON/CTSM_NEON/JERC` | `surfdata_1x1_NEON_JERC_hist_2000_c260408.nc` |

Sources: [ABBY PPE2 EFC configuration](https://github.com/TianyiHu123/E3SM_Soil_EFC/blob/91a54a9fa7423bb7753602b31bbcace4aba9b6a2/configs/ABBY_ppe2_vertc_efc_l3s3.cfg), [JERC PPE2 EFC configuration](https://github.com/TianyiHu123/E3SM_Soil_EFC/blob/91a54a9fa7423bb7753602b31bbcace4aba9b6a2/configs/JERC_ppe2_vertc_efc_l3s3.cfg). These are recorded case inputs for two sites, not a current filesystem audit or proof that all nine sites use the same filename pattern. They do not establish byte equivalence with the Puma backup or the generation history of the surface NetCDFs.

An experiment's input description needs only the source/version, actual forcing path and surface filename, relevant preparation/time alignment, and a link to the authoritative configuration. Bulk forcing and surface files remain on HPC. Detailed input-generation questions belong with experiment preparation/orchestration.

## 10. Preparing hub entries

For each retained observation family, copy the agreed useful final files and provide one short README stating purpose, sites/time coverage, actual variables/units, source locations, derivation and material provenance limitations. Existing calibration releases keep their own descriptions. No additional report or per-intermediate registry is needed.

The observation source inventory and forcing/surface ownership are accepted. Observation products belong in the observations area; atmospheric forcing and generated surface inputs are documented with model experiments, with shared-source cross-references. The December 20 inventory itself transferred no payload. All five agreed existing families were subsequently published and passed coordination's publication review on December 21. Their source inspections and remaining limitations are recorded in the dated sections above. Future additions and scientific revisions continue incrementally through the agreed contribution process.
