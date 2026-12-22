# Native ELM PPE2: full-chain release_0001

| Identity | Value |
| --- | --- |
| Scientific release | Native ELM PPE2, four sites, family-local `release_0001`; frozen Iter024 release |
| Reporting revision | December 21, 2026 standardized evaluation of the same frozen release; no refit or likelihood revision |
| Intended use | Target-free C/N → GPP → SR inference within the recorded parameter/site/forcing domain; corresponding uncertainty products retained |
| Parent ELM campaign | `NEON_ppe2_vertc`; [four original site configurations](inputs/) and [source manifests](inputs/sources/) |
| Training repository / branch | [https://github.com/TianyiHu123/elm-olmt](https://github.com/TianyiHu123/elm-olmt), `feature/three-stage-surrogate` |
| Training source | Launch HEAD [`0c97bb4e5daa5bc9f749b2811f1faabc745930a7`](https://github.com/TianyiHu123/elm-olmt/commit/0c97bb4e5daa5bc9f749b2811f1faabc745930a7), plus executed iteration-specific uncommitted driver/configuration preserved at [closeout `502c362de12b110fb51e297d208e5cea483d3437`](https://github.com/TianyiHu123/elm-olmt/commit/502c362de12b110fb51e297d208e5cea483d3437); [executed fit manifest](historical/fit_execution_manifest.sha256) |
| Inference / evaluation source | Compatible core at [`a3fef55e40ec356501bf9e5190362e536554c24b`](https://github.com/TianyiHu123/elm-olmt/commit/a3fef55e40ec356501bf9e5190362e536554c24b); new reporting code and invocation below |
| Earlier / related evidence | [Iter024 release evidence](https://github.com/TianyiHu123/elm-olmt/blob/502c362de12b110fb51e297d208e5cea483d3437/development/three_stage_surrogate/summaries/iter024/summary.md), [other PPE2 family](../../ppe2_efc_l3s3/release_0001/README.md), [parent-experiment index](../../../experiments/README.md) |

## Scientific summary

**Question:** Can one frozen three-stage surrogate reproduce its corresponding four-site parent ELM ensemble's terminal soil stocks and transient carbon fluxes, including propagation of predicted upstream errors?

**Method:** Fit terminal C and N regressors, then GPP and SR networks, using all 819 development parameter vectors at ABBY, JERC, OSBS and SOAP. Keep the original 205 final-test vectors untouched by fitting, selection and surrogate-error estimation. Reuse 20 earlier complete-chain development-validation repetitions for split robustness and uncertainty.

**Main result:** The release provides a usable end-to-end chain, with site-specific weaknesses. SOAP daily SR R² is 0.5083, versus 0.5111 hourly; a good pooled score does not establish accurate SOAP behavior. The stock optimizers reached their frozen 800-iteration limit with nonfatal convergence warnings; neither this packaging nor the historical evaluation applies a new performance threshold.

**Use:** This is surrogate fidelity to **parent ELM**, not an observational validation or an assessment of ELM's structural accuracy. Use the exact family, snapshot, split and feature ordering together. The native and EFC models coexist; neither automatically replaces the other.

## Training population and model definition

The [physical parameter matrix](inputs/sobol18_1024.txt), [column names](inputs/sobol18_1024_names.txt) and [native ELM bounds](inputs/parameter_bounds.txt) preserve the numerical input coordinates. The parameter design is the same ordered 1,024 scrambled Sobol vectors (18 physical coordinates, seed 2026) across the four sites. Rows map `g00001` through `g01024` to sample rows 0–1023. [Global split](inputs/global_split.json) preserves the ranked 819 development / 205 protected final-test assignment. The final chain fits all 819, with no held-out campaign-validation members. Adam's internal early-stopping partition is part of the frozen optimizer, not a separate campaign validation set. The [20 repetition assignments](inputs/repeated_split_manifest.json) each use 655 fit / 164 held-out development-validation members; they overlap across repetitions and are not independent experimental replicates.

The native ELM configuration specifies 200 years accelerated decomposition spinup, 200 years final spinup and seven transient years. The retained C/N targets are the terminal native spinup stocks; numerical equilibrium is not established by the surrogate fit. ELM uses CNP/RD/CTC, vertical soil carbon and no fire, with the exact per-site settings preserved below.

The original input snapshot is `/xdisk/chopinsong/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/surrogate_input_data`. Its [manifest](inputs/dataset_snapshot_r0001.json), [parameter design](inputs/parameter_sources.json) and per-site [sources](inputs/sources/) bind the actual transferred pickle files, `spinup_preprocessing` products, generated surfaces, configuration files and 2018–2024 forcing files. Raw histories, cases and builds remain on Perlmutter. These records establish the data consumed by the surrogate; they do not claim a fresh audit of Perlmutter execution or complete parent ELM source reconstruction.

| Stage | Inputs / transformations | Outputs and units | Upstream assumptions |
| --- | --- | --- | --- |
| Terminal C/N (25 features) | 18 parameters, sand and organic surface values, five forcing-climatology descriptors from first five years (2018–2022); separate natural-log targets, train-only scalers; (64,32) ReLU L-BFGS, alpha 5, max_iter 800, seed 42 | TOTSOMC: g C m⁻²; TOTSOMN: g N m⁻²; terminal stock across members | Soil1–soil4 only, first 10 active decomposition layers, integrated using DZSOI to ZISOI[10]; litter/CWD excluded; no NEON depth correction |
| GPP (43 features) | Seven hourly forcing variables; hourly/yearly harmonics; 24/168/720-hour antecedent summaries and 30-day anomalies; parameters, sand/clay/organic, predicted C/N; (64,32) tanh Adam, alpha 0.0001 | Hourly GPP rate, g C m⁻² day⁻¹; raw and `hard_zero_v1` gated outputs | Predicted terminal stocks in training and inference; physical `max(raw,0)` before SR and daily means |
| SR (44 features) | Same GPP features plus predicted gated GPP; (96,48) tanh Adam, alpha 0.01 | Hourly SR rate, g C m⁻² day⁻¹; negative predictions retained | Predicted C/N and GPP; no truth substitution |

Forcing inputs use PRECTmms in mm s⁻¹, FSDS/FLDS in W m⁻², TBOT in K, RH in %, WIND in m s⁻¹ and PSRF in Pa. PCT_SAND/PCT_CLAY are the frozen unitless surface values (preserved without rescaling); ORGANIC is kg m⁻³ with the source assumption 0.58 g C per g organic matter. Harmonics are unitless; rolling means/anomalies retain source units and precipitation sums retain the implemented sum-of-hourly-rate convention, without a new water-depth conversion. Predicted stock and GPP feature units are those of the outputs above.

[Feature names/order](historical/interface/feature_schema.json), [support bounds/constraints](historical/interface/parameter_support.json), [training configuration](historical/provenance/fit_report.json) and [inference contract](historical/interface/inference_contract.json) supply exact details. The eight `k_*` coordinates control litter/soil decomposition and fragmentation rates; six `rf_*` coordinates are transfer fractions; `act25` and `leaf_long` govern photosynthetic activity/longevity; `leafcn` and `frootcn` are tissue C:N ratios. The snapshot metadata records bounds and transforms, but does not encode physical units for every ELM parameter: supply native ELM coordinates without an inferred unit conversion. Rates are sampled logarithmically, transfer/vegetation coordinates linearly, with conditional `k_s4 ≤ min(0.001,k_s3)` and `leafcn+0.5 ≤ frootcn ≤ min(60,49.5)`. Models and embedded scalers preserve their original transformations. New sites, EFC treatments or forcing regimes are untested extrapolations.

All scores below are **end-to-end chained** predictions with the upstream assumptions in this table. Stage-specific results using ELM upstream quantities are not substituted. Historical stock log scores, MAE, bias, gate/negative-SR diagnostics and pooled-across-site results remain supplementary in [historical evaluation](historical/evaluation/).

## Matching and metric definitions

The frozen axis contains 61,320 **noleap** hours labelled from `2018-01-01 00:00:00`. Evaluation uses exactly `[720,61320)`: 60,600 hours per member, excluding the first 720 history hours while retaining the full antecedent forcing prefix. This is labelled January 31, 2018 through December 31, 2024. Complete 24-hour blocks give 2,525 daily mean rates per member; hourly rates are expressed per day and are not hourly accumulated amounts. All matched target/prediction values are finite; no observation mask, additional filtering or leap day is introduced.

The native displays also use the frozen canonical labels and original forcing/target matching without a clock correction. The related native calibration observation package has its own explicit matching contract; a plotted hour here is not a newly validated civil/local-solar clock. The actual forcing history is the retained per-site 2018–2024 monthly inventory.

Use the [shared definitions](../../../templates/README.md#metric-definitions): predictive R², physical RMSE, refined Willmott d_r (2011 online), KGE (2009 standard-deviation ratio), Pearson r. Negative values are retained; undefined results are N/A with the reason from [evaluation metadata](standardized/evaluation.json). These conventions impose no pass threshold.

Flux headline scores pool **all matched member–time pairs within a site/output/resolution**, separately for actual training and protected final test. Each site has 49,631,400 training hourly pairs / 2,067,975 daily pairs, versus 12,423,000 final-test hourly pairs / 517,625 daily pairs. C/N each use 819 or 205 members per site. Repetition scores use 164 held-out members: 9,938,400 hourly / 414,100 daily pairs per site/output/repetition.

The December 21 standardized evaluation adds d_r, KGE and Pearson r while preserving the historical release and likelihood products. C/N uses full retained pairs. Flux R²/RMSE/r/KGE are recovered from the frozen sums; `sum(y*p)=(sum(y²)+sum(p²)−sum((p−y)²))/2`. For d_r, the original snapshot supplies `sum(abs(y−pooled_mean(y)))`; absolute residual sums were already retained. The historical robustness archives quantized ELM flux targets to float32; their daily means were also computed in float32 before float64 scoring. The final-release evaluation retains snapshot-precision ELM targets and float32 prediction daily means. This reporting revision reproduces those distinct conventions rather than combining mismatched sums and targets; the [precision audit](standardized/precision_audit.json) quantifies the difference and verifies reconstruction. New member-cycle means accumulate in float64 after the applicable historical daily mean. No training inference or robustness fitting was repeated. Final-test inference supplies cycles, display pairs and joint grids, and is checked against the frozen pairs/statistics.

## Numerical evidence

Physical final-test predictive R² across sites ranges from 0.809–0.870 for TOTSOMC member; 0.776–0.838 for TOTSOMN member; 0.896–0.923 for GPP hourly; 0.795–0.901 for GPP daily; 0.511–0.794 for SR hourly; 0.508–0.803 for SR daily. These are historical R² values for the same complete matched populations; the standardized five-metric tables retain the site detail. Site-specific performance, rather than a pooled-across-site score, governs interpretation.

See [complete readable training/test tables](metrics.md), [CSV](standardized/training_test_metrics.csv), and [all 20 held-out repetition rows](standardized/robustness_metrics.csv). The [robustness summary](robustness.md) gives median and IQR per metric/site/output/resolution. These boxes describe development-split sensitivity, distinct from observation, structural and posterior uncertainty. No fixed-test member participates in those repetitions.

## Figures and retained data

| Figure / data | Population, axes and reuse limits |
| --- | --- |
| [Stock accuracy](standardized/stock_accuracy.png); [all final-test pairs](standardized/final_test_cn_pairs.csv) | Four site rows, C/N columns; reference ELM on x, surrogate on y, separate physical units; all 205 final-test members per site, dashed 1:1 line |
| [Hourly/daily flux accuracy](standardized/flux_accuracy.png); [display pairs](standardized/flux_display_pairs.csv) | Four site rows, GPP-hourly/GPP-daily/SR-hourly/SR-daily columns; both axes in g C m⁻² day⁻¹. 8,000 deterministic flattened-stride pairs per panel are for display only; scores use the full population |
| [Seasonal diurnal cycles](standardized/diurnal_cycles.png) | Four site rows; GPP then SR, each with DJF/MAM/JJA/SON columns. Frozen hour label 0–23 on x; rate on y; black ELM/orange surrogate medians and 25–75% bands across 205 member cycles |
| [Annual cycles](standardized/annual_cycles.png) | Four site rows and GPP/SR columns; noleap day of year 1–365 on x. First average matched daily means within each member/day-of-year, then median/IQR across members, separately for ELM/surrogate |
| [Member cycles](standardized/member_cycles.npz); [coverage](standardized/cycle_coverage.json) | Keys `SITE_OUTPUT_SOURCE_annual`: (205,365), `_diurnal`: (205,4,24); source ELM/surrogate, output GPP/SR, season DJF/MAM/JJA/SON. `member_ids` fixes row order. Coverage counts per member/bin preserve 6/7-year and partial first-winter support. These means cannot recover individual dates or headline scores |
| [GPP–SR contours](standardized/joint_contours.png); [grids](standardized/joint_grids.npz) | Four site rows, hourly/daily columns; GPP x, SR y, common axes for the two sources within each site/resolution; 150×150 count bins, full min–max union range, all finite final-test pairs retained. Black/orange lines enclose approximately 50/90/99% discrete probability mass; divide counts by their sum, not by bin area. Ties/binning limit contour precision; grids cannot support arbitrary rebinning or temporal regrouping |
| [R² robustness](standardized/robustness_r2.png), [RMSE](standardized/robustness_rmse.png), [d_r](standardized/robustness_d_r.png), [KGE](standardized/robustness_kge_2009.png), [r](standardized/robustness_pearson_r.png) | One figure per metric; terminal C/N and hourly/daily GPP/SR panels, sites on x. Boxes span Q25–Q75 with median; whiskers extend to points within 1.5 IQR, farther repeats shown individually. Twenty held-out repetition scores per box, not 164 member scores |
| [Flux metric statistics](standardized/flux_metric_statistics.csv) | Complete pooled sums plus centered absolute-reference deviations, supporting exactly the five declared metrics for the declared training/test/repetition populations. They do not preserve trajectories, alternate masks or d_r for arbitrary regrouping |
| [Historical evidence](historical/evaluation/) and [uncertainty](historical/uncertainty/) | Unchanged original bytes. Historical parity/heatmaps mix or compare training and test and use their original metrics; the historical joint grid is hourly with quantile-truncated shared axes. They remain supplementary and are not relabelled as the new figure standard |

The robustness boxes confirm persistent SOAP SR weakness: held-out daily R² has median 0.560, spanning 0.423–0.670 across the 20 repetitions. This is consistent with the final-test limitation, rather than a weakness inferred only from one split. Parity and cycle panels answer different questions: seasonal median curves can agree while individual member–time predictions remain weak. Joint contours show how the GPP–SR distribution changes under chained prediction; their source colors identify ELM/surrogate, while the three mass levels are not individually labelled on the lines.

The member bands measure variation across parent ensemble members, not confidence intervals. Comparable visual ranges within a joint panel do not establish an EFC-versus-native performance ranking. Large-stock members can dominate physical RMSE; log and low-stock diagnostics remain explicitly supplementary.

## Reproduce and use

The exact source and copy inventory is in [source_identity.json](source_identity.json). [Verification](verification.json) records current source files, sizes, full-byte hashes and bounded replay. The original [release manifest](historical/release_manifest.json) still inventories external model files: the hub deliberately omits those three pickle payloads. Its historical absolute paths and those in catalogs remain provenance, not portable hub-relative load paths.

Authoritative Puma artifact: `/xdisk/chopinsong/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/surrogate_products/three_stage_abby_jerc_osbs_soap/release_0001`. Original snapshot: `/xdisk/chopinsong/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/surrogate_input_data`. Availability checked December 21, 2026. Model files total **341,930 bytes**, including embedded scalers; the complete original bundle totals **28,531,324 bytes**, measured independently of the external parent catalog. The bundle includes historical evaluation/interface/uncertainty/provenance files; the parent catalog is outside it. No model was moved or replaced.

The loader is `model_ELM.three_stage_general.load_general_release`; the supported environment is [OLMT_puma](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/conda_envs/OLMT_puma.yml). Reporting and the small example use one numerical-library thread, float32 flux output arrays and `member_chunk=2`, matching the historical evaluation route. Supply the exact ordered physical parameters, site and full forcing prefix; C/N and flux targets are joined only after prediction. The example uses two protected members as an explicitly labelled inference demonstration, not for fitting or selection.

Reporting / plotting / example source: [`d392bef5c5f585a16b9e0b7a2ccdbe600bc65cfa`](https://github.com/TianyiHu123/elm-olmt/tree/d392bef5c5f585a16b9e0b7a2ccdbe600bc65cfa/development/three_stage_surrogate/tools/hub_publication), owning branch `feature/three-stage-surrogate`, at `/xdisk/chopinsong/tianyihu/elm-olmt/development/three_stage_surrogate/tools/hub_publication`. GitHub access to this exact commit and its required files was verified December 21, 2026. The published blob identities match the owning checkout. Both training patches reconstruct their stated driver/configuration revisions; the executed export hash and plotting patch reproduce the committed reporting source. The [source/use README](https://github.com/TianyiHu123/elm-olmt/blob/d392bef5c5f585a16b9e0b7a2ccdbe600bc65cfa/development/three_stage_surrogate/tools/hub_publication/README.md) gives export and compact-only plotting commands; the committed native/EFC training patches retain the executed training-driver/configuration differences. The numerical export's exact executed SHA is in [evaluation metadata](standardized/evaluation.json); the committed `plot_compatibility.patch` records the plotting-only difference to the validated final revision.

Run this small example under a Puma Slurm allocation in OLMT_puma (not on the login node). It was validated against this frozen release, and its C/N matches the retained final-test pairs:

```bash
/home/u32/tianyihu/.local/share/mamba/envs/OLMT_puma/bin/python \
  /xdisk/chopinsong/tianyihu/elm-olmt/development/three_stage_surrogate/tools/hub_publication/example.py \
  --repository /xdisk/chopinsong/tianyihu/elm-olmt \
  --snapshot /xdisk/chopinsong/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/surrogate_input_data \
  --release /xdisk/chopinsong/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/surrogate_products/three_stage_abby_jerc_osbs_soap/release_0001 \
  --site ABBY --output /tmp/ppe2_native_example.npz
```

The [retained example arrays](standardized/inference_example.npz) contain two member IDs, 48 frozen hour indices, C/N in their stock units and raw/gated GPP/SR in g C m⁻² day⁻¹. The `/tmp` command output is compute-node scratch; select a persistent output path for later reuse. Compact figure reproduction uses `export_release.py plot --output /absolute/path/to/standardized`, reading only the retained CSV/NPZ files. All ten figures were regenerated by that route; it does not load models or recalculate scores.

## Observation/calibration compatibility and limitations

The reviewed [observation collection](../../../observations/README.md) is the reuse reference. [Calibration observation releases](../../../observations/calibration_releases/README.md) 0001/0002 are PPE1; 0003 is **native PPE2**, with its original model/surrogate-derived uncertainty and depth operators. Reporting metrics here do not replace likelihood terms. Four matching site names do not establish fixed-EFC compatibility. No EFC MCMC result or fully bound EFC calibration-observation package is created; EFC MCMC has not run.

SOAP native calibration GPP is DT-only with heuristic error, while the general evaluation collection has missing SOAP NT products. The full-ensemble depth operator uses all 1,024 members, including the 205 surrogate-test members: surrogate-only test independence does not imply independent combined surrogate/depth validation. Repackaging observations supplies no independent-data claim.

The released uncertainty uses development residuals and remains frozen. Native primary Iter023 products are unchanged; Iter024's signed surrogate/depth diagnostic correction is supplemental. EFC has its own development uncertainty, not a copy of the native estimator outputs. Neither is a new equilibrium, observational or posterior uncertainty estimate. Frozen stock convergence warnings and weaker SOAP SR limit interpretation. Parameter metadata's missing unit annotations and externally held raw ELM execution evidence remain explicit provenance limits.

This reporting revision adds standardized scores and final-test figure arrays to the same frozen scientific baseline. It changes no training data, fitted weights, split, upstream routing, physical GPP gate, uncertainty estimator or calibration binding. A later parent-experiment hub package should add its cross-link here; current original configurations/source identities remain the authority.
