# Native PPE2 — original four-site campaign, publication r1

**Question:** What observation performance and soil-stock behavior were attained by the existing native PPE2 ensemble, and which sampled joint performers should benchmark later optimized full ELM?

**Finding:** The retained joint-rank selection supplies five identifiable members at each site, but it does not guarantee good flux fits. The [physical native/EFC comparison](comparison/best_performance.md) shows trade-offs: the independently selected EFC top-five mean GPP RMSE is higher at all four sites, while mean SR RMSE is lower at JERC, OSBS and SOAP and higher at ABBY. SOAP rank-1 GPP predictive R² is −80.29 (RMSE 6.889 g C m−2 day−1), despite Pearson r = 0.529: joint ranking does not remove severe absolute bias. These are in-sample selected-subset results, not full-ensemble treatment effects or optimized ELM outcomes.

| Identity | Retained evidence |
| --- | --- |
| Campaign / purpose | `NEON_ppe2_vertc`; native ELM perturbed-parameter ensemble (PPE) |
| Result revision | December 22, 2026 publication r1 of existing runs and December 10 top-five baseline; no reruns or reselection |
| Coverage | ABBY, JERC, OSBS, SOAP; 1,024 members/site, 4,096 member-site records; 2018–2024 historical runs |
| Parent surrogate | [Native family-local release_0001, frozen Iter024](../../surrogates/ppe2_native/release_0001/README.md) |
| Related results | [Fixed-EFC PPE2](../ppe2_efc_l3s3/README.md); [native calibration candidates](../../calibration/ppe2_native_four_site/README.md); [observation release_0003](../../observations/calibration_releases/README.md) |
| Earlier analysis | [Campaign `91a54a9`](https://github.com/TianyiHu123/E3SM_Soil_EFC/tree/91a54a9fa7423bb7753602b31bbcace4aba9b6a2/analysis/ppe2_top5_hydrothermal); original ranks and members retained byte-for-byte |

## Executed setup and usable coverage

The model is [E3SM_Hu](https://github.com/TianyiHu123/E3SM_Hu), branch `v3.1.0-alpha-masterconfig/soil_decomp`, revision `c5c57db25b68d8bc87e28f1ff60e6e849939af67`, corroborated by selected raw history `source_id`/`git_version` tags. Native case SourceMods comprise `CNStateType.F90`, `ColumnDataType.F90` and `DecompCascadeCNMod.F90`; their identities and site case paths are retained in [execution provenance](provenance/execution_identity.json). Model source stays in `/global/homes/t/tianyihu/E3SM_Hu`. The pre-existing untracked `components/gcam/` was left untouched.

Original OLMT ran from `/pscratch/sd/t/tianyihu/elm-olmt`, owning repository [elm-olmt](https://github.com/TianyiHu123/elm-olmt), branch `pmcpu`. Its current clean checkout `813321128e897db139593c517b4975d83036172d` is a reference, **not a proven original execution revision**. This missing historical identity remains a reproducibility limitation. Executed output-root configurations, effective input identities, case SourceMods and raw source tags provide the retained execution evidence; no current HEAD is substituted for missing provenance.

Configurations use CNP / relative-demand nutrient competition / CTC decomposition, vertical soil carbon, no fire, no crop/FATES and no hydraulic stress. The native design is 200-year accelerated-decomposition spinup plus 200-year final spinup, with terminal final state 0201-01-01. Spinup cycles the five meteorological years 2018–2022. Historical startup uses each member's 0201 land state and 2018–2024 meteorology, on a noleap calendar with hourly model steps. Neither duration nor terminal stocks demonstrate equilibrium.

The common [1,024 × 18 physical matrix](../../surrogates/ppe2_native/release_0001/inputs/sobol18_1024.txt), [column order](../../surrogates/ppe2_native/release_0001/inputs/sobol18_1024_names.txt) and [bounds](../../surrogates/ppe2_native/release_0001/inputs/parameter_bounds.txt) are the existing scrambled Sobol design, seed 2026. Decomposition/fragmentation rates are logarithmic coordinates; other coordinates are linear, with the original dependent k_s4 and root/leaf C:N constraints. Parameter indices and PFT assignments remain in the retained configurations/provenance. No design was regenerated. Selected executed parameter files match their exact physical rows.

Atmospheric inputs are site NEON/CTSM 84 monthly files per site, January 2018–December 2024, under `/pscratch/sd/t/tianyihu/E3SM_out/PTCLM/NEON/CTSM_NEON/<SITE>/1x1pt_<SITE>/CLM1PT_data`. Generated surfaces are `surfdata_1x1_NEON_<SITE>_hist_2000_c260408.nc`, with `domain.lnd.1x1pt_<SITE>.nc` in the site root. Paths, byte checksums and effective stream identities are in provenance. ABBY/JERC/OSBS use `clm_params_c211124.nc`; **SOAP uses the separate `parampft1/clm_params_c211124_0.nc` template**. This site distinction also persists in EFC production.

| Site | Planned / present historical members | Usable GPP/SR + terminal stocks | Historical physical period | Exclusions / limits |
| --- | ---: | ---: | --- | --- |
| ABBY | 1,024 / 1,024 | 1,024 | 2018–2024 | Native compact final hour absent; no eligible observation affected |
| JERC | 1,024 / 1,024 | 1,024 | 2018–2024 | Same compact-file limit |
| OSBS | 1,024 / 1,024 | 1,024 | 2018–2024 | Same compact-file limit |
| SOAP | 1,024 / 1,024 | 1,024 | 2018–2024 | Same compact-file limit; site-specific parameter template |

The current focused check confirms native member-directory sets, all 4,096 dated terminal restart paths, all-member GPP/SR values on eligible dates and paired stock products. The earlier 06C1 native inventory independently records complete component checkpoints. It is retained as [historical inventory](provenance/native_06c1_source_inventory.json), not relabelled as a new exhaustive raw-history audit. The configured 37 historical variables are preserved in snapshots; publication extracts GPP/SR for the full ensemble and selected flux/state/stock fields for the top five. The selected raw histories supply complete physical 2019–2024 years.

## Observation evaluation, selection and scientific results

The [shared methods](methods.md) define observation identity, physical intervals, units, calendars, masks, uncertainty and depth matching. They also distinguish this raw-ELM evaluation from the existing surrogate-based calibration. The benchmark uses release_0003 GPP/SR eligible counts of ABBY 329/1083, JERC 448/1715, OSBS 414/952 and SOAP 183/1068 for 2019–2024. All eligible dates are covered. Selected stock depths are 2.00 m at ABBY/JERC/OSBS and 2.13 m at SOAP.

| Site | Native ranks 1–5, first member is rank 1 |
| --- | --- |
| ABBY | **g00637**, g00454, g00506, g00187, g00673 |
| JERC | **g00641**, g00756, g00805, g00375, g00616 |
| OSBS | **g00331**, g00805, g00641, g00375, g00579 |
| SOAP | **g00734**, g00334, g00618, g00448, g00609 |

[Selection tables](selection.md) retain individual component scores/ranks, rank sums, exact row identities, parameter references, terminal C/N/C:N and original C/N score. [Individual flux metrics](metrics.md) give all five accepted metrics and counts for each selected member, with supplementary original MAE/bias. [Ensemble and selected summaries](summary.md) give readable distributions and **separate ensemble-median-trajectory scores**. The pointwise PPE median is a temporary ensemble reference and may not correspond to a simulated member.

[Terminal stock distributions](comparison/spinup_stocks.png) show full-ensemble IQR/P05–P95 context, all five selected members and a rank-1 star. Red dashed lines mark the released observed stock or C:N; no measured stock error bars are implied. Paired raw-model depth integration is retained; it does not use native calibration's fixed site-mean stock fractions. [Annual selected-member tables](annual.md) report GPP/NEE/SR/HR by year and selected population, with the backing daily values. These totals do not establish a closed carbon budget. Annual historical stock curves are separate from terminal selection stocks.

| Site | Flux trajectories | Historical stocks | Temperature / respiration | Moisture / respiration |
| --- | --- | --- | --- | --- |
| ABBY | [GPP/SR](comparison/ABBY_flux.png) | [C/N/C:N](comparison/ABBY_annual_stocks.png) | [TSOI](comparison/ABBY_TSOI_process.png) | [H2OSOI](comparison/ABBY_H2OSOI_process.png) |
| JERC | [GPP/SR](comparison/JERC_flux.png) | [C/N/C:N](comparison/JERC_annual_stocks.png) | [TSOI](comparison/JERC_TSOI_process.png) | [H2OSOI](comparison/JERC_H2OSOI_process.png) |
| OSBS | [GPP/SR](comparison/OSBS_flux.png) | [C/N/C:N](comparison/OSBS_annual_stocks.png) | [TSOI](comparison/OSBS_TSOI_process.png) | [H2OSOI](comparison/OSBS_H2OSOI_process.png) |
| SOAP | [GPP/SR](comparison/SOAP_flux.png) | [C/N/C:N](comparison/SOAP_annual_stocks.png) | [TSOI](comparison/SOAP_TSOI_process.png) | [H2OSOI](comparison/SOAP_H2OSOI_process.png) |

Flux panels show each selected trajectory, full-PPE median/IQR and released observations; stock panels show annual rank 1 with the top-five IQR. Process panels use the independently selected rank-1 pair, whole-column responses and layer-specific daily model covariates. Median/IQR among days within bins describes associations; it is not formal sensitivity, a confidence interval or a matched-parameter structural effect. Exact daily states, bin edges, statistics and counts are retained.

The [rank-1 process summary](comparison/process_summary.md) gives numerical low/high temperature-bin SR medians and counts, alongside the complete curves and daily backing. The [annual contrast table](comparison/best_performance.md#selected-annual-contrast) compares independently selected top-five annual means.

## Interpretation, controls and reuse limits

The original native PPE2 is the parent in this comparison. `NEON_ctrlvertc_efc/06c2_native` is a different 10+7-year native-extension lineage, used upstream to predict fixed EFC inputs; it is not substituted for original PPE2 output. EFC additionally adjusts each native 0201 state for 50 years, then starts its historical simulation from 0251. Separately selected parameters, prescribed member-specific input and different states preclude attributing the best-performance differences to structure alone.

Related true control output exists at ABBY in the campaign's 06B2 OFF/ON cases, identified in [provenance](provenance/related_controls.json). It uses a separate 2019 initialization and control parameters; it is not the four-site PPE-matched control baseline here. No compatible four-site true-control evaluation or selected calibration-vector full-ELM run is established by this package. The native calibration's twelve exports remain surrogate-evaluated candidates. No new ELM runs, refits or MCMC were launched; EFC MCMC remains deferred to Session 1/2 dependencies.

The retained top five are a reusable **in-sample** benchmark, including poor absolute fits where present. Later optimized full ELM should be compared against its matching family's best PPE member and top-five distribution, alongside controls and full-ensemble context, using compatible 2019–2024 observations/masks, forcing/state and stocks. The existing calibration metrics use a different window and cannot be copied directly.

## Evidence and reproduction

[Provenance and commands](provenance.md) identify exact publication scripts, environment, bounded jobs, source inputs and outputs. Publication scripts are retained on **Perlmutter and require HPC access**, at `/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/publication/ppe2_native_efc_four_site_r1/scripts/`. Their content checksums and execution provenance are in [provenance.json](provenance.json); no reusable model/workflow code was moved.

The hub contains readable reports, 40 selected member-treatment records across the two entries, 80 selected GPP/SR metric rows, complete original ranking tables, all-member scores, compact selected daily/stock/state arrays and principal figures with backing data. [Methods](methods.md#compact-evidence-and-reuse) document the NPZ schema. [Verification](verification.json) records numerical and identity checks. Raw histories, restart files, cases and builds remain external on Perlmutter under the original output root and `/global/homes/t/tianyihu/E3SM_Hu/case_run/SOIL_project/NEON_ppe2_vertc/<SITE>`. A path alone does not make that external evidence accessible in ChatGPT.
