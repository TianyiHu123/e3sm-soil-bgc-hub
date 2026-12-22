# Fixed-EFC LITR3+SOIL3 PPE2 — four-site campaign, publication r1

**Question:** What performance is attained by the existing fixed-EFC PPE2 ensemble, and how do its best sampled joint performers compare with original native PPE2 and serve future optimized-ELM benchmarks?

**Finding:** Among each family's independently selected top five, EFC mean GPP RMSE is higher at all four sites; mean SR RMSE is lower at JERC, OSBS and SOAP and higher at ABBY. [Physical comparisons](../ppe2_native/comparison/best_performance.md) quantify these trade-offs. Selection combines two flux errors and soil C/N agreement; a low joint ordinal rank sum does not ensure a good absolute fit. SOAP EFC rank-1 GPP predictive R² is −106.66 (RMSE 7.928 g C m−2 day−1; r = 0.492). This is in-sample selected-subset performance, not an isolated EFC structural effect.

| Identity | Retained evidence |
| --- | --- |
| Campaign / purpose | `NEON_ppe2_vertc_efc_l3s3`; fixed prescribed EFC, LITR3+SOIL3 perturbed-parameter ensemble (PPE) |
| Result revision | December 22, 2026 publication r1; existing accepted 06D runs, December 10 top-five baseline; no rerun or reselection |
| Coverage | ABBY, JERC, OSBS, SOAP; 1,024 original members/site, 4,096 member-site records, 8,192 accepted spinup/historical member-stage runs |
| Parent / counterpart | [Original native PPE2](../ppe2_native/README.md), not the separate `06c2_native` extension |
| Parent surrogate | [Fixed-EFC family-local release_0001, frozen Iter025](../../surrogates/ppe2_efc_l3s3/release_0001/README.md) |
| Observations | [release_0003](../../observations/calibration_releases/README.md), same manifest and physical evaluation masks as native |
| Earlier analysis | [Campaign `91a54a9`](https://github.com/TianyiHu123/E3SM_Soil_EFC/tree/91a54a9fa7423bb7753602b31bbcace4aba9b6a2/analysis/ppe2_top5_hydrothermal); original ranks and members retained |

## Executed setup and usable coverage

The accepted source is [E3SM_Hu](https://github.com/TianyiHu123/E3SM_Hu), branch `v3.1.0-alpha-masterconfig/soil_decomp`, revision `c5c57db25b68d8bc87e28f1ff60e6e849939af67`. Executed preparation manifests bind [OLMT](https://github.com/TianyiHu123/elm-olmt), branch `feature/pmcpu-efc`, revision `448cc7f6be3cfc8a75319dd406f54c41f86acb36`, at `/pscratch/sd/t/tianyihu/elm-olmt-efc`. Its newer current HEAD is not execution evidence. Campaign-specific provenance is owned by [E3SM_Soil_EFC](https://github.com/TianyiHu123/E3SM_Soil_EFC), branch `feature/efc-lignin`; retained top-five analysis revision is `91a54a9fa7423bb7753602b31bbcace4aba9b6a2`. Exact preparation/helper revisions, configuration, executable and source/input checksums remain in [shared execution provenance](../ppe2_native/provenance/execution_identity.json) and the retained site manifests.

Campaign SourceMods at `NEON_ctrlvertc_efc/SourceMods/control-efc-l3s3` replace the temperature × moisture decomposition multiplier for **LITR3 and the whole SOIL3 pool**, retaining depth and oxygen modifiers and C/N/P accounting. The case snapshots contain `CNStateType.F90`, `ColumnDataType.F90`, `DecompCascadeCNMod.F90`, `EcosystemDynMod.F90` and `EfcLigninForcingMod.F90`. Their hashes match accepted preparation manifests. These modifications are not part of bare model commit c5c57db.

The 1,024 × 18 physical sample design is the same as [native PPE2](../../surrogates/ppe2_native/release_0001/inputs/), with original IDs and exact selected effective parameter-file checks. All four site configurations use CNP/RD/CTC, vertical carbon, no fire/crop/FATES/hydraulic stress, the same site meteorological/surface/domain inputs and site-specific parameter templates as native. SOAP retains `parampft1/clm_params_c211124_0.nc`; other sites use `clm_params_c211124.nc`.

Each member branches from its own original native final 0201 checkpoint. The fixed 50-year EFC adjustment covers model years 0201–0250, ending at 0251; its annual h0 coverage is 50 intervals/member. Historical startup then uses that adjusted land state for 2018–2024. This is an adjustment protocol, **not demonstrated equilibrium**, and differs from the original native historical initialization.

Prescribed EFC files come from `NEON_ctrlvertc_efc/efc-prediction/ensemble/06c3c_joint_v1/operational/attempt1/<SITE>/members/gNNNNN/`. Accepted forcing CSVs and per-member execution manifests identify the actual consumed spinup/historical files. Predictions use the separate native 10+7 extension as input; the site/layer reference spans all 1,024 members and joint predictor years 2013–2024. The five-year spinup sequence is repeated ten times on 0201–0250; the full historical sequence is copied to physical 2018–2024 dates. No new inference or normalization was performed. The unitless per-layer min–max scalar removes absolute layer-abundance differences and is not a calibrated kinetic-rate multiplier. Its sequence stays fixed as EFC model state evolves.

| Site | Planned / accepted members | Usable GPP/SR + terminal stocks | Accepted historical coverage | Publication scope |
| --- | ---: | ---: | --- | --- |
| ABBY | 1,024 / 1,024 | 1,024 | 61,320 physical hours/member, 37 products | Full GPP/SR context; selected five detailed fluxes/states/stocks |
| JERC | 1,024 / 1,024 | 1,024 | Same, 2018–2024 | Same |
| OSBS | 1,024 / 1,024 | 1,024 | Same, 2018–2024 | Same |
| SOAP | 1,024 / 1,024 | 1,024 | Same, 2018–2024 | Same |

The accepted [production summary](../ppe2_native/provenance/efc_production_summary.json) records 151,552 historical per-variable products and 204,800 annual adjustment intervals. The current extraction verifies site inventory/CN hashes against it, all-member sample-row mappings and eligible GPP/SR values, plus selected raw histories and terminal stocks. Each selected member's copied execution JSON identifies sample row, source checkpoint, 0251 terminal restart, historical run directory, consumed EFC input and actual product coverage. This targeted publication does not repeat the campaign's full original raw archive/rate validation. The accepted rate reconstruction was bounded to two historical members/site; the full hourly spinup-rate authority remains the 06C4 pilot.

## Observations, selection and scientific results

The [shared methods](../ppe2_native/methods.md) give the exact release identity, eligible counts, time bounds, units, uncertainty and stock definitions. EFC compact physical NetCDFs contain complete 2018–2024 grids. Their transfer pickles deliberately have a different legacy rollover convention; no blanket one-hour shift is applied. Evaluation uses physical daily 2019–2024 and the existing independent GPP/SR masks, without replacing the native calibration's earlier window or likelihood terms.

Terminal selection stocks integrate soil1–soil4, ten active layers and partial boundary layers to 2.00 m (ABBY/JERC/OSBS) or 2.13 m (SOAP). C:N is calculated per member. No native surrogate-error covariance, calibration bias or fixed native depth fraction is assigned to EFC. The original selection's log-stock score uses observation-only CV 0.30, an assumed uncertainty rather than measured precision.

| Site | EFC ranks 1–5, first member is rank 1 |
| --- | --- |
| ABBY | **g00637**, g00506, g00454, g00287, g00673 |
| JERC | **g00805**, g00641, g00324, g00756, g00331 |
| OSBS | **g00331**, g00375, g00641, g00805, g00210 |
| SOAP | **g00598**, g00334, g00403, g00314, g00524 |

[Selection tables](selection.md) retain all three component scores/ranks, rank sums, original member/sample-row identity, parameter references and terminal C/N/C:N. OSBS rank-5 g00210 has constant GPP on eligible dates; its Pearson r and KGE are N/A, with the reason retained. [Individual top-five flux metrics](metrics.md) supply predictive R², RMSE, Pearson r, refined Willmott d_r and KGE (2009), counts and supplementary MAE/bias. [Ensemble/selected summaries](summary.md) separate score distributions from the pointwise full-ensemble median trajectory; it is a temporary PPE reference. [Annual tables](annual.md) retain all selected-member complete 2019–2024 GPP/NEE/SR/HR totals; these are not a closed carbon budget.

| Site | GPP/SR trajectories | Historical C/N/C:N | Temperature / moisture response | Active prescribed input |
| --- | --- | --- | --- | --- |
| ABBY | [Flux](../ppe2_native/comparison/ABBY_flux.png) | [Stocks](../ppe2_native/comparison/ABBY_annual_stocks.png) | [TSOI](../ppe2_native/comparison/ABBY_TSOI_process.png), [H2OSOI](../ppe2_native/comparison/ABBY_H2OSOI_process.png) | [EFC–SOIL3_HR](../ppe2_native/comparison/ABBY_efc_process.png) |
| JERC | [Flux](../ppe2_native/comparison/JERC_flux.png) | [Stocks](../ppe2_native/comparison/JERC_annual_stocks.png) | [TSOI](../ppe2_native/comparison/JERC_TSOI_process.png), [H2OSOI](../ppe2_native/comparison/JERC_H2OSOI_process.png) | [EFC–SOIL3_HR](../ppe2_native/comparison/JERC_efc_process.png) |
| OSBS | [Flux](../ppe2_native/comparison/OSBS_flux.png) | [Stocks](../ppe2_native/comparison/OSBS_annual_stocks.png) | [TSOI](../ppe2_native/comparison/OSBS_TSOI_process.png), [H2OSOI](../ppe2_native/comparison/OSBS_H2OSOI_process.png) | [EFC–SOIL3_HR](../ppe2_native/comparison/OSBS_efc_process.png) |
| SOAP | [Flux](../ppe2_native/comparison/SOAP_flux.png) | [Stocks](../ppe2_native/comparison/SOAP_annual_stocks.png) | [TSOI](../ppe2_native/comparison/SOAP_TSOI_process.png), [H2OSOI](../ppe2_native/comparison/SOAP_H2OSOI_process.png) | [EFC–SOIL3_HR](../ppe2_native/comparison/SOAP_efc_process.png) |

[Spinup stock distributions](../ppe2_native/comparison/spinup_stocks.png) use all paired members, with selected points; historical figures use annual h0 means separately. Process points are rank-1 daily-bin medians/IQR among days at predictor layers 1 and 6; the flux responses are whole-column. Prescribed EFC is an active input, whereas model TSOI/H2OSOI are diagnostic covariates. The active-input figure is a newly identified descriptor; the temperature/moisture subset retains the original bin rule. [Backing bins](../ppe2_native/comparison/process_bins.csv), daily states and prescribed inputs support reconstruction. Associations and ensemble spread do not establish formal sensitivity.

The [rank-1 process summary](../ppe2_native/comparison/process_summary.md) gives numerical low/high temperature-bin SR medians and counts, alongside the complete curves and daily backing. The [annual contrast table](../ppe2_native/comparison/best_performance.md#selected-annual-contrast) compares independently selected top-five annual means.

## Interpretation and limits

Independent best-member comparisons answer attainable sampled performance under each family's setup. They combine parameter selection, prescribed input, 50-year adjustment and changed historical states. Even identical sampled vectors would not by themselves isolate model structure. Family-local rank sums are not cross-family effect sizes, and the same observation data drive selection and evaluation.

Related true ABBY 06B2 controls are [identified separately](../ppe2_native/provenance/related_controls.json); they are not a matched four-site PPE baseline. No optimized full-ELM solution output is established in this retained evidence. Native calibration parameter exports alone are not run evidence; no optimized simulation, refit, new normalization or MCMC is part of publication. EFC MCMC remains deferred until Session 2 extraction and Session 1 workflow improvements are complete.

Preserve these five-member identities, vectors, physical daily arrays, observation masks and stock operators for later actual optimized EFC full ELM, comparing against rank 1, the top-five distribution, full-ensemble context and suitable controls. Changed periods, forcing, states or operators require an identified comparison revision. Existing surrogate/calibration metrics cannot be silently reused for this different observation-fit question.

## Accessible and external evidence

Readable reports, complete ranking tables, per-member metrics, compact selected flux/state/stock/input arrays and principal figures are present in the hub. The [compact schema](../ppe2_native/methods.md#compact-evidence-and-reuse) and [provenance/commands](../ppe2_native/provenance.md) explain reuse; [shared provenance.json](../ppe2_native/provenance.json) pins exact scripts, dependencies, environment and input/output identities. Scripts remain under `/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/publication/ppe2_native_efc_four_site_r1/scripts/` and **require HPC access**. No new reusable code repository is introduced.

Raw histories, restart files, builds and active cases remain on Perlmutter in `/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc_efc_l3s3`; cases are under `cases/<SITE>` and members under `<SITE>/UQ/<case>/gNNNNN`. Those external paths do not make the large artifacts directly available to ChatGPT. Full-ensemble NEE/HR annual totals are not supplied; their raw inputs and the large original hydrothermal collection remain external; the focused retained arrays support the reported main tables and figures. Original native OLMT execution-source uncertainty remains a lineage limitation; EFC preparation binds its own exact executed revision.
