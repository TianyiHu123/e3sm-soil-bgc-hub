# Four-site PPE2 publication methods — December 22 r1

This publication adds observation-fit descriptors and compact evidence to the existing December 10 top-five analysis at campaign commit `91a54a9fa7423bb7753602b31bbcace4aba9b6a2`. It preserves that analysis's selected members, scores, ranks, stock operators and 2019–2024 evaluation window. All simulations are reused. The additional standard metrics, annual tables, compact exports and focused figures are identified as publication r1; they do not replace the baseline analysis or the separate native calibration evaluation.

## Observation authority and physical matching

The authority is [calibration observation release_0003](../../observations/calibration_releases/README.md), not a later release. The Perlmutter and hub `release_manifest.json` both have SHA-256 `599b3151e07e8904d3dcdeed698be559186011d97d005772b2f7e5f979474f60`; every file in the hub release was also compared with its Perlmutter counterpart. No discrepancy was found. The observation release's supplied hourly/daily values, eligible masks, uncertainty and source membership are retained unchanged.

Use daily `GPP_gated` and `SR` on their independent eligible dates. The evaluation restricts canonical noleap day indices to `[365,2555)`, physical January 1, 2019 through December 31, 2024. Gregorian leap days are absent; each matched day contains its released 24 source hours. The compact NPZ retains the complete released source-day axes, eligibility, sigmas and source-hour membership. The full original observation files, including source timestamps and hourly flags, remain accessible in the linked hub release.

| Site | All release GPP / SR eligible days | Benchmark GPP / SR eligible days | Effective stock depth (m) |
| --- | ---: | ---: | ---: |
| ABBY | 333 / 1083 | 329 / 1083 | 2.00 |
| JERC | 463 / 2046 | 448 / 1715 | 2.00 |
| OSBS | 414 / 952 | 414 / 952 | 2.00 |
| SOAP | 252 / 1068 | 183 / 1068 | 2.13 |

The benchmark counts are checked against the original ranking summaries during extraction. Differences from full-release counts arise from the declared 2019 start, not a replacement observation selection. No selected observation day is lost to model coverage. The final 2024 day has no eligible GPP or SR observation at these sites.

Hourly model fluxes have units g C m−2 s−1. Daily amounts use the sum of 24 interval-mean rates multiplied by 3,600 s; numerical daily values have units g C m−2 day−1. Observation hourly values are rates expressed per day, and their released daily means already have the matching daily units. Model fluxes are neither gated nor gap-filled for publication.

Native compact `GPP.nc`/`SR.nc` contain 61,320 values with first bounds `[-1/24,0]` days since 2018-01-01 and final bounds `[2555−2/24,2555−1/24]`. A native physical day starts one stored index after its nominal day label. EFC compact files instead have bounds `[0,1/24]` through `[2555−1/24,2555]`; their first stored index is the first physical hour. These layouts are detected from actual bounds in the original ranking reader. The native final daily value is incomplete and remains NaN in full-ensemble context; no missing hour is filled. These checks do not prescribe a universal clock shift.

For all 40 selected records, the raw h1 files include the 2025 rollover record. Concatenating 2018–2025 h1 records and dropping the single leading 2017 interval supplies all 61,320 physical historical hours, including the final hour. Selected daily output on eligible dates reproduces the original rankings and figure RMSE/MAE/bias. The EFC transfer pickle is a different representation: it deliberately retains native ordering with nominal taxis one hour later than physical interval starts. No pickle is used for this publication's model-observation matching. The earlier surrogate/calibration analyses retain their own frozen index conventions and evaluation windows.

## Uncertainty and stocks

Observation flux sigmas are the released daily values: `sqrt(mean(hourly_sigma²))`, not a standard error. SOAP DT-only GPP retains its heuristic relative-error rule. Native surrogate error, depth-approximation covariance and total calibration uncertainty are distinct from observation error and are not added here. No EFC likelihood or new uncertainty model is defined.

The original selection uses each family's terminal `TOTSOMC_NEONDEPTH` and `TOTSOMN_NEONDEPTH`: native final-spinup 0201 and EFC adjustment-terminal 0251. Sum soil1–soil4 organic C/N concentrations, excluding litter and coarse woody debris, in the single active vegetated soil column. Integrate the first ten decomposition layers using `DZSOI` from history node depths and the ELM partial-layer rule to the observation depth. Full-profile counterparts integrate to `ZISOI[10]`, approximately 3.802 m. The grid and member-specific fractions are retained in each `benchmark.npz`; selected restart integrals were checked directly against preprocessing.

For node depths `z`, the first thickness is `(z[0]+z[1])/2`, interior thicknesses are `(z[j+1]−z[j−1])/2`; interfaces are midpoint depths. Integrate whole layers above the target and only the intersected thickness of the boundary layer. All reported observation depths fall within the ten active layers. Stocks have units g C m−2 / g N m−2. Compute C:N as C/N **within each member**, then summarize ratios; do not divide ensemble summaries.

Historical annual stock figures use annual h0 mean soil1–soil4 concentrations integrated to the same physical depth, with the original annual-stock operator. They represent 2019–2024 averaging years, not terminal-spinup selection values. Exact grids and partial-layer weights are in extraction provenance. No annual stock plot silently substitutes for selection stocks.

The [native calibration](../../calibration/ppe2_native_four_site/README.md) predicts full-profile stocks with its surrogate and applies fixed site-mean depth fractions plus its original likelihood bias/covariance terms. Here the raw-model depth integral varies by member; physical stocks are not bias-corrected for display. Those evaluations remain separate identified analyses. Stock CV 0.30 below is an assumed observational uncertainty for ranking, not established measurement precision; no unlabelled stock error bars are drawn. Released soil-method and historical observation-source limitations remain those of the linked products; no observation was rebuilt or independently revalidated.

## Selection and reporting metrics

Preserve the original three 1-based ordinal ranks per family/site: daily GPP RMSE, daily SR RMSE and joint log-stock score `rᵀΣ_obs⁻¹r`, where `r=log(observed C,N)−log(model depth-matched C,N)`. The observation-only covariance at CV 0.30 is diagonal with variance `log(1+0.3²)`; no surrogate or depth-estimator term or bias is included. Sum the three ranks. Final ties resolve by GPP RMSE, SR RMSE, C/N score, member ID. All eight original eligibility pools contain 1,024 members and zero exclusions. Complete original ranking CSV/JSON bytes are retained in the corresponding site directories.

`sample_row` in the original top-five and EFC execution manifests is **1-based**; NumPy array row is `sample_row−1`. `g00001` is row 1 / array row 0. This explicit distinction preserves both the source labels and the surrogate packages' array indexing. Exact selected vectors, the common full matrix and parameter-file checks bind the mapping. Historical labels `control_member` or `Control gNNNNN` in the campaign mean a native PPE member, not a separate Control-purpose experiment.

For every member/output, the [hub metric definitions](../../templates/README.md#metric-definitions) use observation as reference: predictive R², RMSE, Pearson r, refined Willmott d_r and KGE (2009, standard-deviation ratio). The new R²/r/d_r/KGE descriptors do not alter selection. MAE and bias remain supplementary. Statistics use the same paired mask; negative scores are preserved. Undefined values are N/A with their denominator/constant-series reason in the accompanying table. Full-member score distributions, the five individual selected scores and the scores of the pointwise 1,024-member median trajectory are distinct. Neither a median score nor a top-five mean is a median-trajectory score.

Ranking and evaluation use the same observations, so these are **in-sample performance** benchmarks. Rank 1 is the smallest joint rank sum, not a global optimizer or necessarily the best member for a single flux. Cross-family comparisons match ordinal positions among independently selected members; compare physical scores, not rank sums. No same-parameter treatment effect is estimated here. The sampled parameter design is common, but selections, adjustment states and prescribed EFC inputs differ.

## Annual totals and process relationships

Annual GPP, NEE, SR and HR cover **the selected five members per site/family**, for each complete physical noleap year 2019–2024 (8,760 hours). Sum all physical daily integrals, independently of observation eligibility. No missing hour or excluded observation date is filled. Positive GPP denotes assimilation; positive SR/HR denotes release to atmosphere; ELM NEE is positive toward atmosphere (ER−GPP). Selected daily arrays retain NEE, SR, GPP, whole-column HR and its LITR3/SOIL3 components.

Aggregate HR is absent from these h1 streams. Whole-column HR is reconstructed hourly as `CWDC_HR + LITR1_HR + LITR2_HR + LITR3_HR + SOIL1_HR + SOIL2_HR + SOIL3_HR + SOIL4_HR`, then integrated. LITR3_HR and SOIL3_HR are whole-column components; they are not layer-resolved HR. These four annual totals do not close a carbon budget. Full-ensemble annual NEE/HR tables are not retained in this focused package.

The selected process figures show independently selected **rank-1 members only**. Daily mean model `TSOI` (°C) or `H2OSOI` (volume fraction, source mm³/mm³ = m³ m−3) at layers 1 and 6 groups whole-column SR/HR. These are diagnostic covariates, not isolated treatment effects. Bin edges pool the two members' predictor values: Freedman–Diaconis count clipped to 5–10, or five bins for zero IQR. Bins use left-inclusive/right-exclusive membership, including the final right edge. Counts include all finite matched days; a curve point requires at least eight. Points/bars show median and Q25–Q75 **among days in a bin**, not member uncertainty or confidence intervals. The exact edges, statistics and counts are in `comparison/process_bins.csv`, and the daily states/responses remain in the site NPZ.

A second, newly derived process figure groups whole-column SOIL3_HR by its selected EFC member's prescribed daily EFC-lignin input at layers 1 and 6. That unitless input is active for LITR3/SOIL3; the layer-specific predictor does not make the response layer resolved. Inputs are retrospective site/layer min–max normalization over the joint 2013–2024 prediction period and all 1,024 native-extension members. The resulting daily sequence is fixed during EFC execution; it is not recomputed from EFC states. Absolute abundance differences across layers are removed. This is not a physically calibrated kinetic multiplier.

These publication figures are a focused subset/re-rendering of the original analysis plus the explicitly new active-input diagnostic. The original rolling annual drydown-feature plots remain externally retained at `91a54a9`; their complete figure collection is not imported. Ensemble spread and binned associations do not constitute formal parameter sensitivity.

## Compact evidence and reuse

Each family/site `benchmark.npz` contains:

- `day`: canonical physical noleap day indices 365–2554, and ordered member numbers 1–1024; `selected_member_number` follows original ranks 1–5.
- `GPP_obs`, `SR_obs`, finite masks; `released_*` retain full source-day axes, eligibility, source-hour index membership and observation sigmas. The full linked release provides hourly observations and timestamps.
- `GPP_ensemble_on_mask` / `SR_ensemble_on_mask`: `(eligible days,1024)` model values, supporting independent reconstruction of every member score; `*_ensemble_quantiles`: `(Q25,Q50,Q75,2190 days)` and `*_ensemble_n` retain daily population coverage. They do not recover every unobserved full-ensemble day.
- `selected_GPP/SR/NEE/HR/LITR3_HR/SOIL3_HR`: `(5,2190)` daily integrals; `selected_H2OSOI/TSOI`: `(5,2190,10)` daily state means, stored TSOI in K; `selected_annual_C/N`: `(5,6)` annual historical stocks.
- Full and observation-depth terminal C/N, member-specific depth fractions, C:N, layer grid, selected physical parameters and ordered parameter names. Full-ensemble stocks retain paired member values.

EFC sites additionally retain `prescribed_efc.npz` with `(5,2190,10)` unitless input values, day/member axes and JSON input identities. CSV files supply readable scores, selection, physical vectors, terminal stocks and annual selected totals. Shared comparison tables and figures are linked from both reports. These arrays support the principal retained tables and figures without raw HPC access; arbitrary new hourly/process/full-ensemble annual analyses need a focused export.

Future actual optimized full-ELM results should compare with their own family's rank-1 PPE member, top-five distribution, full ensemble and suitable true controls. Reuse release_0003, physical 2019–2024 dates/masks, forcing, state and stock operators; identify a new comparison revision for changed definitions. The calibration report's different window and surrogate-evaluated candidates cannot be copied directly into this benchmark.
