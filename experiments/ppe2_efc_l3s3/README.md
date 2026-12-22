# Fixed-EFC PPE2 — complete four-site publication r2

**Question:** What performance, seasonal/hourly behavior, soil stocks and carbon fluxes are attained by this existing 1,024-member PPE, and which unchanged joint performers should benchmark later actual optimized full ELM?

**Result revision:** r2 completes the [PPE standard](../PPE_PUBLICATION.md) for this family: independently usable full-ensemble and selected-five packages, daily/hourly metrics and dated trajectories, member-first cycles, and annual historical stocks for every member. It links a separate native/EFC comparison. All runs are reused; no selection, parameter vector, observation value or model input changed. The preceding [r1 baseline](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/tree/fc1366ab3a839f3d5b27cc96fa04d7d45d3aecbf/experiments) and exact r1 scripts remain identifiable.

**Availability:** r2 is published on `main` at [46c3384](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/commit/46c3384b6aeff91ff4e209820e5c66ca3f23ccd5) and passed the [December 22 coordination publication review](../README.md#publication-review). Scientific preparation and verification used the existing Perlmutter outputs; the r1 baseline remains preserved. Tianyi controls subsequent HPC pushes and PR merges.

| Package | Complete inventory in this family |
| --- | --- |
| [Full ensemble](full_ensemble/README.md) | 1,024 individual scores/output/resolution, full-median scores, distribution plots, daily chronology, 24 hourly pages/site, seasonal/diurnal cycles, annual C/N/C:N median/IQR |
| [Selected five](selected_top5/README.md) | Original five IDs/ranks and individual scores/curves, selected-median scores, metric plots, same hourly/seasonal inventory and five annual stock curves with median/IQR |
| [Metrics](metrics.md), [selection](selection.md), [annual data](annual.md) | All values, valid/undefined counts, original component ranks/vectors, complete member/year tables; terminal selection stocks stay separate |
| [Native/EFC comparison](../ppe2_comparison/README.md) | All five rank pairs, five predictors, twelve responses and all ten layers; full/selected annual flux and stock comparisons |

There are **248 family-specific figures** here: 124 for each population, covering all four sites. A comparison figure does not replace any of these products.

## Executed source, setup and coverage

Fixed EFC uses E3SM_Hu branch `v3.1.0-alpha-masterconfig/soil_decomp`, exact revision `c5c57db25b68d8bc87e28f1ff60e6e849939af67`, plus campaign SourceMods `NEON_ctrlvertc_efc/SourceMods/control-efc-l3s3`. Executed OLMT preparation is `elm-olmt` branch `feature/pmcpu-efc`, exact revision `448cc7f6be3cfc8a75319dd406f54c41f86acb36`, at `/pscratch/sd/t/tianyihu/elm-olmt-efc`; current HEAD is not substituted. EFC replaces temperature × moisture for LITR3 and the whole SOIL3 pool while retaining depth/oxygen modifiers and C/N/P accounting. Each original native 0201 state undergoes 50 adjustment years (0201–0250), terminal 0251, then historical startup 2018–2024. This is not demonstrated equilibrium. The separate `06c2_native` 10+7 extension supplies upstream predictor context, not this campaign’s native counterpart.

The owning model repository is [E3SM_Hu](https://github.com/TianyiHu123/E3SM_Hu) at `/global/homes/t/tianyihu/E3SM_Hu`; reusable workflow code stays in [elm-olmt](https://github.com/TianyiHu123/elm-olmt). Campaign analysis/provenance is [E3SM_Soil_EFC](https://github.com/TianyiHu123/E3SM_Soil_EFC), branch `feature/efc-lignin`, original ranking/plotting revision `91a54a9fa7423bb7753602b31bbcace4aba9b6a2`. Raw source tags and retained execution manifests corroborate these identities. The publication script revision is separate and pinned by path/content checksum in [provenance_r2.json](provenance_r2.json).

Configurations use CNP/RD/CTC, vertical soil carbon, no fire/crop/FATES/hydraulic stress. The existing 1,024 × 18 scrambled Sobol design (seed 2026), original dependent k_s4/root–leaf C:N constraints and effective selected parameter files are preserved. [Full matrix, names and bounds](../../surrogates/ppe2_native/release_0001/inputs/) and own `data/<SITE>/selected_parameters.csv` identify the exact physical vectors; row numbers in original selection/execution manifests are 1-based.

Atmospheric inputs are the same site NEON/CTSM 84 monthly files (2018–2024), under `/pscratch/sd/t/tianyihu/E3SM_out/PTCLM/NEON/CTSM_NEON/<SITE>/1x1pt_<SITE>/CLM1PT_data`. Surface/domain are the retained `surfdata_1x1_NEON_<SITE>_hist_2000_c260408.nc` / `domain.lnd.1x1pt_<SITE>.nc`. ABBY/JERC/OSBS use `clm_params_c211124.nc`; SOAP retains `parampft1/clm_params_c211124_0.nc`. Native spinup cycles meteorological 2018–2022; historical model/DATM years match 2018–2024. Exact case/input/SourceMods identities are in this family’s provenance.

EFC prescribed member/stage files remain fixed under `NEON_ctrlvertc_efc/efc-prediction/ensemble/06c3c_joint_v1/operational/attempt1`. Accepted forcing CSVs and per-member execution manifests identify the consumed files. Retrospective site/layer normalization spans all 1,024 members and joint prediction years 2013–2024; the five-year spinup sequence is repeated ten times, and the historical sequence maps to physical 2018–2024. No prediction/normalization is rerun. The per-layer min–max scalar removes absolute layer-abundance differences and is not a calibrated kinetic-rate multiplier.

| Site | Usable original members | Physical r2 coverage/member | Annual member-years | Depth (m) |
| --- | ---: | --- | ---: | ---: |
| ABBY | 1,024 / 1,024 | 2,190 days / 52,560 hours, 2019–2024 | 6,144 | 2.00 |
| JERC | 1,024 / 1,024 | 2,190 days / 52,560 hours, 2019–2024 | 6,144 | 2.00 |
| OSBS | 1,024 / 1,024 | 2,190 days / 52,560 hours, 2019–2024 | 6,144 | 2.00 |
| SOAP | 1,024 / 1,024 | 2,190 days / 52,560 hours, 2019–2024 | 6,144 | 2.13 |

Original histories span 2018–2024; 2018 is retained as process warm-up, while the agreed evaluation/annual plots cover 2019–2024. All 24,576 member-year annual stock/flux records in this family are present. No eligible observation sample is lost to model coverage. All native final hours are recovered from actual retained raw rollover files.

## Observation fit and scientific findings

[Methods](methods.md) specify release_0003, physical interval-aware matching, units/calendars, separate daily/hourly masks, member-first cycles, annual operators and uncertainty limits. The original daily results are reproduced; hourly masks include valid samples from otherwise ineligible full days and therefore answer a different resolution/sample-population question.

| Site / original rank 1 | GPP R² daily | GPP R² hourly | SR R² daily | SR R² hourly |
| --- | ---: | ---: | ---: | ---: |
| ABBY / **g00637** | -6.0581 | -2.1075 | -1.8543 | -1.8205 |
| JERC / **g00805** | 0.7363 | 0.7984 | -3.0438 | -2.5003 |
| OSBS / **g00331** | 0.4528 | 0.7597 | -12.8765 | -11.7187 |
| SOAP / **g00598** | -106.6642 | -46.0726 | -0.3809 | -0.3946 |

The original rank-1 members remain joint GPP/SR/C/N compromises. Positive correlation does not remove bias, and all four rank-1 SR predictive R² values remain negative. SOAP retains very poor GPP agreement. Full-ensemble, selected individual and median-trajectory evidence is available without hiding negative scores or silently excluding members. [Complete selected metrics](selected_top5/metrics.md) and [full-median/distribution tables](full_ensemble/metrics.md) give all five metrics, counts and N/A reasons.

Annual historical stocks summarize all members only after member/year depth integration. C:N uses paired C/N values; fixed released observations are not six annual measurements. [Annual tables/figures](annual.md) preserve full and selected populations, and original terminal selection stocks remain under `data/<SITE>/`. No native calibration-derived fraction/bias/covariance is assigned to these raw-model or EFC operators.

Numerical verification reproduces r1 daily metrics to a maximum absolute difference of **3.13e-13**. Across all members, annual h0 GPP/SR integrals differ from complete hourly integrals by at most **0.000233 g C m−2 year−1**, consistent with the retained output precision; selected all-five-flux checks also pass. These are documented r2 source-resolution differences, not changed stock definitions.

The selected EFC `OSBS g00210` has zero GPP on the evaluation samples: Pearson r/KGE are N/A. Hourly RR reconstructed from matched SR minus eight-component HR retains **26,037 tiny negative residual hours**, minimum `−4.546762966×10⁻⁹ g C m−2 day−1`; none is clipped. The direct annual RR output is retained separately and checked against the compatible interval identity.

## Interpretation and reuse limits

Selection and evaluation use the same released observations: this is an in-sample PPE benchmark. Five ranks and physical parameter vectors are frozen; added descriptors do not rerank. Independently selected native/EFC contrasts combine parameters, formulation, prescribed input and adjustment state and are not pure structure effects. Day-bin IQR in process comparisons is different from the member IQR here.

The [matching surrogate](../../surrogates/ppe2_efc_l3s3/release_0001/README.md) assesses fidelity to its parent ELM, not observation fit. The reviewed [native calibration candidates](../../calibration/ppe2_native_four_site/README.md) remain surrogate-evaluated exports; they do not establish optimized full-ELM simulations and use a different evaluation window/operator. Later actual optimized runs should match family, observations, physical dates/masks, forcing/state and stocks and compare with rank 1, the top five, full ensemble and suitable controls.

Related ABBY 06B2 true controls use separate control parameters/2019 initialization and are not a four-site PPE-matched baseline; the PPE median is a temporary ensemble reference. Historical native OLMT execution-source uncertainty, soil-observation provenance, SOAP uncertainty and equilibrium limitations remain. No ELM simulation, surrogate refit, EFC inference/normalization, observation regeneration or MCMC is part of r2. EFC MCMC remains deferred to Session 1 workflow improvements and Session 2 extraction.

## Accessible evidence and exact reproduction

Own figures and compact data are indexed in [full_ensemble](full_ensemble/README.md), [selected_top5](selected_top5/README.md), [metrics](metrics.md), [selection](selection.md) and [annual products](annual.md). `data/r2/<SITE>/` retains aligned observations/masks, hourly/daily quantiles and selected values, all-member metrics/check statistics, member-cycle curves/counts, complete annual member values and all-layer selected process inputs. [Methods](methods.md#compact-numerical-schema) document shapes and units.

**Exact scripts require HPC access** and remain at `/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/publication/ppe2_native_efc_four_site_r2/scripts/`. [Provenance](provenance_r2.json) records script paths/SHA-256, environment, commands, source/output identities, original source limitations and verification. Full member-by-hour matrices remain in that workspace’s `cache/`; raw histories, cases, builds and restarts remain under `/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc_efc_l3s3`. An HPC path alone does not make those large artifacts accessible in ChatGPT.

The exact r1 record remains at hub commit `fc1366ab3a839f3d5b27cc96fa04d7d45d3aecbf` and its preserved r1 publication workspace. Earlier shared comparison files move to [the sibling r1 archive](../ppe2_comparison/r1/README.md); the current comparison is [r2](../ppe2_comparison/README.md). Original numerical data under `data/<SITE>/` are unchanged.
