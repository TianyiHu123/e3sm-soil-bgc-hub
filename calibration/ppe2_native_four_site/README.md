# Native PPE2 four-site calibration candidates

**Result:** completed Iter015 production, December 7, 2026; publication analysis December 21, 2026. These are explored calibration candidates for ABBY, JERC, OSBS and SOAP. They are useful parameter checkpoints for subsequent ELM testing. They do not establish a converged posterior, credible intervals, a certified global MAP solution or improved full-ELM performance.

| Identity | Bound source |
| --- | --- |
| Parent | [Native experiment and retained PPE benchmark](../../experiments/ppe2_native/README.md), `NEON_ppe2_vertc`, all 1,024 members/site; transferred Puma snapshot and `spinup_preprocessing` provenance in the [native surrogate package](../../surrogates/ppe2_native/release_0001/README.md) |
| Surrogate | Native four-site `release_0001`, frozen Iter024; Iter023 development-only surrogate-error products |
| Observations | [Calibration release_0003](../../observations/calibration_releases/README.md), including its existing uncertainty, bias and depth operator; stock CV 0.30 |
| Production source | `TianyiHu123/elm-olmt`, branch `feature/mcmc-optimization`; approved launch base `792ea611185d9e680625df09f63ac9c8c193d34c` plus frozen submitted source. Closeout [`b12308822574510f58a534e90975b0abc892c6b4`](https://github.com/TianyiHu123/elm-olmt/commit/b12308822574510f58a534e90975b0abc892c6b4); see [source identity](source_identity.json) for execution-package differences |
| Original scientific assessment | [Completed summary](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/summaries/iter015/summary.md) and [full report](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/iterations/iter015.md); Iter014 supplies [integration context](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/summaries/iter014/PPE2_INTEGRATION_VALIDATION.md), not the production result |
| Frozen configuration | [production_config.json](production_config.json), original bytes; no historical setting revised |
| Reporting source | [`ada25ba9dd6995d9936c3a4c368a863108de5e50`](https://github.com/TianyiHu123/elm-olmt/tree/ada25ba9dd6995d9936c3a4c368a863108de5e50/development/mcmc_optimization/tools/hub_publication), same owning branch; **published on GitHub**, with remote source and executed-source reconstruction verified December 21 |
| Full ELM follow-up | No selected-vector ELM rerun in this result. The [existing PPE benchmark](../../experiments/ppe2_native/comparison/best_performance.md) uses physical 2019–2024 dates and its original raw-model stock operator; later optimized full ELM requires compatible evaluation |

## Question, evidence and use

Can the existing native PPE2 prior and frozen coupled surrogate supply site-specific candidates that jointly fit GPP, SR, soil C and soil N? Four independent site calibrations explored two actual targets, L1 and W8. Each site/target used six populations of 64 walkers for 2,048 steps: **48 chains and 6,291,456 production proposals**. No production chain was extended for publication.

The historical balance criterion finds reasonable joint candidates at JERC and apparently favorable surrogate fits at OSBS. ABBY and SOAP retain poor SR fits. OSBS's low-SR tail remains scientifically unresolved. The calibration therefore supplies candidates for testing, with explicit exploration and surrogate-domain limits.

| Site | Primary balanced candidate | Historical standardized GPP / SR / C / N errors | Scientific finding |
| --- | --- | --- | --- |
| ABBY | `abby_c05437` | 0.583 / 1.901 / 0.881 / 1.108 | SR bias −2.626 g C m−2 day−1; underestimate remains |
| JERC | `jerc_c05028` | 0.528 / 0.551 / 0.032 / 0.134 | Best joint stock agreement among these primary candidates |
| OSBS | `osbs_c05000` | 0.431 / 0.363 / 0.158 / 0.391 | 100% of observed SR lies below the historical development-ensemble P05; tail ELM accuracy unestablished |
| SOAP | `soap_c00432` | 0.434 / 4.796 / 0.114 / 0.379 | GPP/SR biases −0.097 / −6.282 g C m−2 day−1; poor SR fit |

Those historical errors are selector inputs, not predictive R² or the new five reporting metrics. PPE1 comparisons improved 0/4 ABBY and 3/4 JERC standardized errors, but changed priors, surrogate releases and other dependencies prevent a causal prior-space interpretation. None of 36 historical directed transfer vectors beat the receiving site's primary in all four errors. These statements inherit the completed scientific assessment; this publication does not rerun its synthesis.

## Likelihood, coordinates and numerical contract

The 18-dimensional physical prior uses log-uniform rates (`k_l1` through `k_frag`) and uniform remaining independent coordinates. PPE2 has conditional `k_s4 ∈ [8e−5, min(1e−3,k_s3)]` with its conditional log-uniform normalization. Root C:N is uniform on `[max(40,leafcn+0.5),49.5]`; leaf C:N lies within its recorded [15,40] design interval. Other bounds are retained in the native surrogate's [parameter inputs](../../surrogates/ppe2_native/release_0001/inputs/parameter_bounds.txt). The sampler uses conditional prior-unit coordinates transformed by logit, with the analytic physical Jacobian. The registered `ppe2_prior_unit_logit_boundary_v1` map rejects endpoint/support failures and performs no clipping, reflection or resampling.

For each flux, marginal variance is released daily observation sigma squared plus fixed Iter023 surrogate RMSE squared. Flux surrogate bias remains report-only. **L1** uses fixed gap-aware AR(1) errors: standardized residual innovations use `a_i = rho^(day_i−day_(i−1))`, innovation variance `1−a_i²`, the first marginal term and the complete Gaussian normalization/log determinant. It is not adjacency in an index compressed across missing days. The frozen site routing files retain screening evidence and the exact rho values. **W8** uses independent normalized Gaussian daily flux terms and eight times the normalized joint log-C/N term; L1 uses the joint term once.

| L1 fixed correlation | GPP rho | SR rho |
| --- | ---: | ---: |
| ABBY | 0.7846717594 | 0.9205927470 |
| JERC | 0.7361955767 | 0.9366354952 |
| OSBS | 0.8717505478 | 0.8971578438 |
| SOAP | 0.9095842137 | 0.9661947249 |

The joint C/N residual is `log(observed) − log(depth_fraction × predicted_full_stock) + total_log_bias_correction`. Its retained 2×2 covariance adds surrogate, depth and observation covariance under the original zero cross-source-covariance assumption. Stock CV 0.30 gives observation log variance `log(1+0.30²)`; this is an assumption, not a measured NEON stock error. The observation-space stock displays use the same depth fractions, without applying a display-only bias correction to physical stock values.

Historical inference uses `general-coupled-canonical-member-batch-v1`: four numerical-library threads, **outer member chunk 16 with canonical one-member GPP/SR calls**, predicted upstream states, original precision and transformations. Daily GPP/SR match the noleap forcing indices, with a 720-hour history prefix and inference `[720,61320)`. The newer surrogate publication's one-thread/chunk-2/float32 reporting route does not redefine these production numerics. This package makes no new surrogate calls; it checks the previously verified full-period selected trajectories against the production cache.

GPP and SR have separate dates and masks. Full eligible days have exactly 24 matched hours. GPP uses the released pre-aggregation physical hard-zero gate; missing values are not zeros. Both fluxes use g C m−2 day−1. In plots the noleap day is measured from 2018-01-01. SR's displayed band is **released daily observation ±sigma**, where daily sigma is `sqrt(mean(hourly_sigma²))`; it is neither a standard error, confidence interval nor combined likelihood band. SOAP DT-only GPP error `max(0.10|DT|,0.05)` is heuristic. The existing depth operator uses all 1,024 members, including 205 protected surrogate-test members; those 205 are not independent evaluation data for the combined surrogate/depth operator.

## Historical selections and model exports

Candidates come from all walkers at steps 1025, 1153, 1281, 1409, 1537, 1665, 1793 and 1921, plus at most 16 distinct best physical-score states/chain. The original inventory has 6,336 origins/site; exact-vector deduplication retains every origin. Unique counts are ABBY 6,284, JERC 6,229, OSBS 6,128 and SOAP 6,328. High-score additions can originate outside the continuous late window; their recorded step/target must be preserved.

The four common errors are marginal standardized GPP/SR RMSE and absolute log-stock ratios standardized by each marginal total log-stock standard deviation. Pareto eligibility means no other candidate dominates all four. Tied per-error percentile ranks produce a balance score equal to the worst rank and a mean-rank secondary score. The primary is the site-Pareto candidate ordered by balance, mean rank, then original candidate index. For export alternatives, the implementation orders the entire site inventory by balance then ID, takes `ceil(N/10)`, intersects with the site Pareto set and greedily maximizes minimum RMS prior-unit distance to earlier selected rows, breaking ties by balance then ID. No candidate is reselected using the five reporting metrics.

| Site | Row 1: primary | Row 2: alternative | Row 3: alternative | Exact vectors, origins and original exports |
| --- | --- | --- | --- | --- |
| ABBY | abby_c05437 | abby_c02063 | abby_c00326 | [Readable parameters](ABBY/parameters.csv), [origin/selection](ABBY/selected.json), [machine exports](ABBY/exports/) |
| JERC | jerc_c05028 | jerc_c03769 | jerc_c03796 | [Readable parameters](JERC/parameters.csv), [origin/selection](JERC/selected.json), [machine exports](JERC/exports/) |
| OSBS | osbs_c05000 | osbs_c04617 | osbs_c03637 | [Readable parameters](OSBS/parameters.csv), [origin/selection](OSBS/selected.json), [machine exports](OSBS/exports/) |
| SOAP | soap_c00432 | soap_c04084 | soap_c00113 | [Readable parameters](SOAP/parameters.csv), [origin/selection](SOAP/selected.json), [machine exports](SOAP/exports/) |

These are three solutions/site, without a three-distinct-seed requirement. Each `clm_params_opt.nc` is the balanced winner; `selected_parameters.txt` contains the three rows above. All original export files are copied byte-for-byte, including exact template identities and historical round-trip validation. No NetCDF was regenerated. The readable CSV retains physical values, unit coordinates, transforms and original NetCDF units/descriptions (`act25` has an empty source units attribute); exact origins identify run, seed, walker, step and target. The same row-1 primary is used for GPP and SR scatter.

| Solution | Target / population | Seed | Step | Walker | Candidate origin role |
| --- | --- | ---: | --- | ---: | --- |
| abby_c05437 | W8 / 4 | 152104 | 1409 | 16 | scheduled snapshot |
| abby_c02063 | L1 / 3 | 152003 | 1735 | 33 | additional best-score state |
| abby_c00326 | L1 / 0 | 152000 | 1665 | 9 | scheduled snapshot |
| jerc_c05028 | W8 / 3 | 153103 | 1665 | 9 | scheduled snapshot |
| jerc_c03769 | W8 / 1 | 153101 | 1153 | 38 | scheduled snapshot |
| jerc_c03796 | W8 / 1 | 153101 | 1281 | 3 | scheduled snapshot |
| osbs_c05000 | W8 / 3 | 154103 | 1793, 1921 | 1 | scheduled snapshot |
| osbs_c04617 | W8 / 2 | 154102 | 1700 | 22 | additional best-score state |
| osbs_c03637 | W8 / 0 | 154100 | 1163 | 21 | additional best-score state |
| soap_c00432 | L1 / 0 | 155000 | 1793 | 48 | scheduled snapshot |
| soap_c04084 | W8 / 1 | 155101 | 1793 | 10 | scheduled snapshot |
| soap_c00113 | L1 / 0 | 155000 | 1153 | 49 | scheduled snapshot |

## Score traces and retained ranges

Figures show the walker-median **physical-parameter log target**, from backend blob `log_physical_posterior`, at every step. Compact traces also retain walker Q25/Q75. The physical target is normalized log prior plus the declared flux and weighted joint-stock log likelihoods, in natural logarithms; W8 weights its normalized stock term by eight. It excludes the sampling-coordinate Jacobian. Scores from different targets have different definitions/normalizations and are shown separately, never pooled as one posterior.

The already documented diagnostic interval is **steps 1025–2048 inclusive**, all 64 walkers, 65,536 stored states per run; six populations per site/target give 393,216 states. Every stored state in that continuous interval contributes to sampled extrema before scientific filtering. Repeated identical coordinates may be mapped once, which preserves extrema and the full population count. L1 and W8 ranges remain separate. This interval is distinct from the eight sparse candidate snapshots and additional best-score origins. `trace_ranges.json` records each run's physical and conditional prior-unit minima/maxima, path, seed and checked backend identity.

**Late-window samples; no plateau established.** This is a historical descriptive interval, not a new plateau detector or convergence threshold. All walkers moved, but cross-population disagreement and boundary occupancy persist. The historical ledgers counted 4,824 unit-saturation and 2,763 physical-mapping rejection events; causal effects on exploration remain unresolved. Zero qualified descriptive families at ABBY/JERC/OSBS and two at SOAP are not a convergence assessment. Selected vectors remain visible even if outside a displayed late range, with their origins retained.

## Six figure groups and compact backing

Each site directory contains the same six figures. The model curves are **surrogate predictions** for the original selected vectors. Parent ELM is a temporary ensemble reference, not an optimized ELM rerun or suitable control experiment.

| Group | Files and population | Interpretation |
| --- | --- | --- |
| 1. Score tracking | `01_scores.png`, `traces.npz`, `trace_ranges.json` | Separate L1/W8 panels; one median curve per population/seed, every production step; grey shading identifies the historical continuous late window |
| 2. Flux heatmaps | `02_metrics.png`, [metrics.csv](metrics.csv) | Three actual solutions × GPP/SR × five accepted metrics, observation as reference, separate eligible masks; values and colorbars retained |
| 3. Flux time series | `03_flux.png`, `plot_data.npz` | All 1,024 parent members' pointwise median and **Q25–Q75 IQR**, GPP dots, gap-safe SR line and released observation ±sigma, three labelled selected curves |
| 4. Stocks | `04_stocks.png`, `plot_data.npz`, `stocks.csv` | Full-parent vertical boxes Q25/Q50/Q75 with P05/P95 whiskers, dashed matched-depth observation and selected dots; C:N derived per paired C/N before summaries |
| 5. Scatter | `05_scatter.png`, `plot_data.npz` | Ensemble-median trajectory and the same primary surrogate candidate versus observations on identical variable-specific matched dates; shared limits within panels |
| 6. Parameter ranges | `06_parameters.png`, `trace_ranges.json`, `parameters.csv` | Realized ELM extrema versus continuous late-window sampled extrema separately for each target and selected points in common conditional prior-unit coordinates; exact physical ranges retained |

| Figure | ABBY | JERC | OSBS | SOAP |
| --- | --- | --- | --- | --- |
| Scores | [ABBY](ABBY/01_scores.png) | [JERC](JERC/01_scores.png) | [OSBS](OSBS/01_scores.png) | [SOAP](SOAP/01_scores.png) |
| Metrics | [ABBY](ABBY/02_metrics.png) | [JERC](JERC/02_metrics.png) | [OSBS](OSBS/02_metrics.png) | [SOAP](SOAP/02_metrics.png) |
| Flux series | [ABBY](ABBY/03_flux.png) | [JERC](JERC/03_flux.png) | [OSBS](OSBS/03_flux.png) | [SOAP](SOAP/03_flux.png) |
| Stocks | [ABBY](ABBY/04_stocks.png) | [JERC](JERC/04_stocks.png) | [OSBS](OSBS/04_stocks.png) | [SOAP](SOAP/04_stocks.png) |
| Scatter | [ABBY](ABBY/05_scatter.png) | [JERC](JERC/05_scatter.png) | [OSBS](OSBS/05_scatter.png) | [SOAP](SOAP/05_scatter.png) |
| Parameters | [ABBY](ABBY/06_parameters.png) | [JERC](JERC/06_parameters.png) | [OSBS](OSBS/06_parameters.png) | [SOAP](SOAP/06_parameters.png) |

Parent arrays use ordered members `g00001`–`g01024` (row 0–1023), preserving the common Sobol design. The parent parameter ranges are realized 1,024-member extrema, not the prior's design endpoints. Conditional unit coordinates express k_s4 relative to each state's k_s3-dependent interval, and root C:N relative to its leaf-C:N-dependent interval; they are comparable prior coordinates, not a single unconditional linear physical axis. Values are never clipped for display. Historical 819-member P05/P95 envelopes and candidate-only ranges have not been relabelled.

## Numerical observation fit

[metrics.csv](metrics.csv) retains full-precision daily predictive R², RMSE, refined Willmott d_r, KGE-2009 and Pearson r for each solution and the ensemble-median trajectory. The [shared definitions](../../templates/README.md#metric-definitions) use observation as reference. Valid negative scores remain negative. Undefined R² for constant observations, undefined r for either constant series, undefined KGE for zero observation mean/variance or constant predictions, and d_r when both A and B are zero are N/A, rather than forced scores. No undefined cases occur in these retained flux comparisons. Sample counts are ABBY 333/1083, JERC 463/2046, OSBS 414/952 and SOAP 252/1068 GPP/SR days.

| Site / primary | Variable | n | R² | RMSE (g C m−2 day−1) | d_r | KGE-2009 | Pearson r |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ABBY / abby_c05437 | GPP | 333 | 0.562 | 1.762 | 0.713 | 0.780 | 0.807 |
| ABBY / abby_c05437 | SR | 1083 | -0.989 | 3.649 | 0.354 | -0.080 | 0.228 |
| JERC / jerc_c05028 | GPP | 463 | 0.726 | 1.729 | 0.755 | 0.703 | 0.861 |
| JERC / jerc_c05028 | SR | 2046 | 0.326 | 0.657 | 0.588 | 0.429 | 0.574 |
| OSBS / osbs_c05000 | GPP | 414 | 0.440 | 1.140 | 0.645 | 0.727 | 0.731 |
| OSBS / osbs_c05000 | SR | 952 | 0.234 | 0.359 | 0.544 | 0.546 | 0.575 |
| SOAP / soap_c00432 | GPP | 252 | 0.112 | 0.723 | 0.577 | 0.340 | 0.433 |
| SOAP / soap_c00432 | SR | 1068 | -1.188 | 8.504 | 0.231 | -0.587 | 0.089 |

## Reproduction, direct checks and limits

The report-only utility reads the original product manifests, selected prediction caches, byte-preserved exports and December 10 supplemental full-period trajectories. Those supplemental trajectories already passed four-thread historical cache parity; this publication repeats parity checks on every selected eligible GPP/SR date with the frozen `1e−5 + 1e−10*abs(reference)` criterion, before extracting parent comparisons. No surrogate evaluation, sampler, initializer, candidate selector or original full validation pipeline is rerun.

[verification.json](verification.json) records the report source hash and cache differences. [source_identity.json](source_identity.json) pins code, frozen execution manifests and exact differences. `files.json` records the package file identities, excluding itself. Each `plot_data.npz` retains full selected daily predictions, matched observations/sigmas/source-hour indices and eligibility masks, parent Q25/Q50/Q75, all 1,024 paired depth-matched stocks, original parameter vectors/unit coordinates and selected stock values. Full observation and uncertainty fields remain accessible through the linked hub release.

Direct checks passed: original surrogate/observation/snapshot bindings and consumed snapshot bytes; all four copied export bundles; twelve selected vectors and thirteen preserved origin records; production identities/proposals for all 48 runs; checked hashes of every active backend; full-parent count/finite arrays and daily alignment; selected full-period versus production-cache predictions; original cache RMSE versus report RMSE; and independent algebra for all five metrics on all 24 selected-flux rows. [compact_validation.json](compact_validation.json) retains NetCDF units/descriptions and export-value checks. [production_identity.json](production_identity.json) retains run/target/configuration evidence. The 24 figures were produced from compact data, with representative images from all six groups visually inspected. Two bounded report-only jobs completed: extraction 25132118 (2m16s, peak 4,002,276 KiB) and compact verification/rendering 25132145 (37s, peak 718,924 KiB), each four CPUs and standard 20 GB. Raw logs are external to this hub.

With the published reporting code and its environment available in the owning repository, use:

```bash
python development/mcmc_optimization/tools/hub_publication/export_native.py plot --output /path/to/hub/calibration/ppe2_native_four_site
```

Coordination verified remote availability of reporting commit `ada25ba` and reconstruction of its executed numerical source on December 21. The earlier surrogate reporting commit `d392bef` is also accessible and verified. The plotting command uses the compact retained data with the owning checkout/environment; the complete validation additionally requires its original HPC inputs. See the [publication review](../README.md#publication-review) for the independent review scope.

The compact-only plotting command in the owning source reproduces the main figures without loading models or chains. Exact metrics reproduce from retained matched arrays, stocks from paired values and ranges from declared extrema. Summaries cannot recover arbitrary new dates, chain statistics, likelihood changes or posterior credible intervals. Full chains, prediction caches and raw parent outputs remain on Puma at the original production root `/xdisk/chopinsong/tianyihu/E3SM_out/SOIL_project/mcmc_optimization/iter015_ppe2_four_site_production_calibration`; each run path/backend hash is in its site's range evidence. The frozen snapshot and source paths are in the configuration. Availability was checked December 21 for consumed evidence; large external artifacts are not ChatGPT-accessible merely because their paths are listed.

Historical production acceptance, independent review, NetCDF template round-trip and 6,291,456-proposal accounting are inherited from the completed result, with targeted identity checks here. Publication does not independently repeat that full validation. New numerical evidence is restricted to report-only summaries, metrics and displays of the same completed result. Poor ABBY/SOAP SR fit, unresolved OSBS low-SR accuracy, cross-population disagreement, boundary occupancy, SOAP heuristic error and stock/depth caveats remain. EFC MCMC is deferred until Session 2 extraction and Session 1 workflow improvements are complete; this package supplies no EFC binding or sampling authority.
