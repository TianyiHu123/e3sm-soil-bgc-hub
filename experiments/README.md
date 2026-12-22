# ELM experiment campaigns

This area retains scientific records for coherent ELM campaigns, grouping their sites and ensemble members. Native and EFC treatments keep identifiable records and links for comparison. Use the [common experiment template](../templates/experiment_result.md) plus its applicable purpose-specific section. **All PPE campaigns follow the [PPE publication standard](PPE_PUBLICATION.md)**; each campaign records its own scientific settings and actual coverage.

**Availability (December 22, 2026):** native and fixed-EFC publication r1 is published at [fc1366a](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/commit/fc1366ab3a839f3d5b27cc96fa04d7d45d3aecbf). The complete r2 application of the [PPE publication standard](PPE_PUBLICATION.md) is published on `main` at [46c3384](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/commit/46c3384b6aeff91ff4e209820e5c66ca3f23ccd5) and passed the [coordination publication review](#publication-review): two independently usable family packages plus a sibling comparison. It contains 3,312 r2 figures, 32,768 individual-member daily/hourly GPP/SR metric rows, separately evaluated median trajectories, and 49,152 complete annual member-year stock/flux records. Tianyi retains control of HPC pushes and PR merges. Raw histories, restarts, cases and builds remain on Perlmutter.

| Campaign | Purpose / treatment | Sites and coverage | Record | Availability |
| --- | --- | --- | --- | --- |
| Original native PPE2 | PPE / native ELM | ABBY/JERC/OSBS/SOAP; 1,024 usable members/site, 2018–2024 histories | [Native campaign](ppe2_native/README.md) | Published r2 at `46c3384`; December 22 coordination review passed; r1 preserved |
| Fixed-EFC LITR3+SOIL3 PPE2 | PPE / prescribed EFC | Same four sites and original 1,024-member design; 50-year adjustment then 2018–2024 | [EFC campaign](ppe2_efc_l3s3/README.md) | Published r2 at `46c3384`; December 22 coordination review passed; r1 preserved |
| Native–EFC PPE2 comparison | Independently selected rank pairs / annual population contrasts | Four sites; all five pairs, five predictors, twelve responses, ten layers; both annual populations | [Comparison](ppe2_comparison/README.md) | Published r2 at `46c3384`; December 22 coordination review passed; [r1 retained](ppe2_comparison/r1/README.md) |

The [daily/hourly best-performance table](ppe2_comparison/best_performance.md) retains 40 unchanged member-treatment identities and 160 individual GPP/SR metric rows across the two resolutions, plus full-ensemble context and separately labelled median scores. The [original r1 table](ppe2_comparison/r1/best_performance.md) remains intact. Top-five mean EFC daily GPP RMSE is higher at all four sites; mean SR RMSE is lower at JERC/OSBS/SOAP and higher at ABBY. Poor absolute fits and undefined scores remain visible. Original native OLMT execution-source uncertainty, changed EFC initial states and other limitations remain explicit.

## Publication review

**Passed December 22, 2026**, for the r2 scientific package published at [46c3384](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/commit/46c3384b6aeff91ff4e209820e5c66ca3f23ccd5), against the universal [PPE publication standard](PPE_PUBLICATION.md) and the campaign settings below. This closes the agreed four-site model-experiment publication. The r1 baseline and earlier observation, surrogate and native-calibration review outcomes remain intact.

| Independent check | Evidence and result |
| --- | --- |
| Complete inventory and presentation | All 3,312 expected r2 figure paths are present: 496 family figures, 2,800 process figures and 16 annual comparisons. Representative full/selected metric, hourly, cycle, stock, flux and compact five-layer process layouts are readable and distinguish their populations and axes. |
| Metrics and cycles | All 32,832 metric rows (32,768 member rows plus 64 median-trajectory rows) and 320 distribution-summary rows reproduce from retained centered statistics. Direct checks rebuild 56 score rows and 1,844 seasonal/diurnal bins for native ABBY and fixed-EFC OSBS using the released observation values/masks; negative values and undefined-score reasons remain explicit. |
| Annual member evidence | All eight site/family annual files contain 49,152 complete member-years. All 480 flux-summary and 288 stock-summary rows reproduce from member values; paired C:N, depth weights, full/selected populations and HR/RR identities pass. Representative selected hourly integrations agree with annual h0 totals within the documented output precision. |
| Process backing | ABBY rank 1 and OSBS rank 5 binned data reproduce all 1,600 overlapping original count curves; full-period counts total 2,190 days, observed-day counts match eligibility, and finite ordered quantiles follow the minimum-eight-day rule. Entire site/rank/predictor/response/layer inventory is present. |
| Preserved baseline | Git blob identities confirm all 108 r1 family data files, all 29 relocated r1 comparison files and all 149 existing observation files are unchanged. Original member selections and vectors are retained. |

Annual observations are handled by coverage: none of the 48 site/variable/year combinations has 8,760 eligible hours, so no incomplete observed subtotal is labelled as a complete annual total. Fixed soil-stock references remain distinct from annual measurements. Poor absolute fits and the small negative reconstructed RR residuals are retained; publication acceptance does not establish model accuracy, equilibrium, posterior convergence or a pure EFC structural effect.

**Review scope:** all-member metric arithmetic uses published sufficient statistics; direct trajectory/cycle checks sample two site/family packages, and annual-summary checks cover all eight. Raw Perlmutter histories and HPC-only scripts were not re-extracted or executed here. The process review checked binned backing, original counts and representative figures; it did not independently recompute the rolling predictors from the full selected-process arrays. The [recorded HPC verification](ppe2_comparison/verification_r2.json) supplies the broader extraction, source-interval and process-recomputation evidence. This review is distinct from that recorded verification.

The coordination documentation update reconciles published/reviewed availability and makes the human-readable finalization commands agree with their recorded interpreter paths. Scientific arrays, plots, selections and definitions are unchanged. EFC MCMC remains deferred until Session 1 workflow improvements and Session 2 extraction are complete; nine-site expansion and actual optimized full-ELM runs retain separate scopes.

## Current publication scope

### Current PPE2 application of the standard

PPE2 r2 is the first application of the [universal PPE publication standard](PPE_PUBLICATION.md). The [published r1 baseline](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/tree/fc1366ab3a839f3d5b27cc96fa04d7d45d3aecbf/experiments) remains identifiable. The complete r2 inventory is published and passed the December 22 coordination publication review; its independent checks and limits are recorded in the [publication review](#publication-review). The general standard does not imply completion of other campaigns.

| Campaign setting | Current PPE2 requirement |
| --- | --- |
| Families and sites | Original native PPE2 and fixed-EFC LITR3+SOIL3 PPE2; ABBY, JERC, OSBS and SOAP |
| Ensemble and selected population | 1,024 original members per site/family; retain all five original selected members, their physical vectors and ordering under the [recorded joint GPP/SR/C/N criterion](#ppe2-top-five-performance-benchmark) |
| Observation authority and period | [release_0003](../observations/calibration_releases/README.md), physical 2019–2024 evaluation with released daily/hourly eligibility and noleap matching; do not upgrade observations automatically |
| Stock operator | Annual historical h0 means, soil1–soil4 pools and the original partial-layer integration to 2.00 m at ABBY/JERC/OSBS and 2.13 m at SOAP; terminal selection stocks remain distinct |
| Predictors and context | H2OSOI, TSOI, SM_theta_res_Y_esm, SM_tau_Y_esm and A_Y_T; original own-member-state implementation, preceding 365 days excluding the current day; retain 2018 warm-up for 2019 |
| Predictor layers and layout | All ten active layers; compact 2×3 figures for groups 1–5 and 6–10, five panels plus a shared legend/annotation cell |
| Process responses and HR mapping | SR, GPP, whole-column HR, RR; pool fields `CWDC_HR`, `LITR1_HR`, `LITR2_HR`, `LITR3_HR`, `SOIL1_HR`, `SOIL2_HR`, `SOIL3_HR`, `SOIL4_HR`; use compatible direct RR or member/time SR−HR |
| Package locations | Own full-ensemble and selected-five packages in `experiments/ppe2_native/` and `experiments/ppe2_efc_l3s3/`; shared comparisons now reside in sibling `experiments/ppe2_comparison/` with updated links/manifests |
| Comparison population | Five original native/EFC rank pairs per site; annual NEE/GPP/SR/HR/RR comparisons for both full ensembles and selected five in separate panels |
| Stock comparison presentation | Preserve the useful r1 comparison layout with labelled rank-1 lines/top-five IQR; family-specific annual stock packages separately show full/selected median and IQR |
| Working clone and code | `/pscratch/sd/t/tianyihu/e3sm-soil-bgc-hub`; exact publication scripts stay under the experiment output folder with preserved revisions and execution provenance |

The full standard is implemented here: daily/hourly metrics and member-score plots; dated hourly/daily series and member-first cycles; complete annual historical stocks for all members and selected five; all 2,800 rank/predictor/response/layer process figures; and both annual flux populations. The two families each retain 248 own figures (24 hourly pages per site/population), with another 16 annual comparison figures. [Verification](ppe2_comparison/verification_r2.json) records the exact 3,312-figure inventory and independent numerical checks. No requested product is replaced by a representative subset.

Preserve release_0003 measurement values, masks, uncertainty definitions, calendar matching and effective depths. Its native surrogate-error and depth-conversion terms retain their original calibration provenance; they do not automatically define EFC operators. Link the [native](../surrogates/ppe2_native/release_0001/README.md) and [fixed-EFC](../surrogates/ppe2_efc_l3s3/release_0001/README.md) surrogate parents and the reviewed [native calibration](../calibration/README.md#publication-review). Parameter exports alone do not establish optimized full-ELM runs.

Existing cases and model outputs supply this revision. Preserve r1 and identify r2 analysis/script changes; do not rerun ELM, refit models, regenerate observations or change selections during packaging. Nine-site expansion and optimized full-ELM publication require their own completion evidence. EFC MCMC remains deferred to Session 1/2 dependencies.

## Three experiment purposes

| Purpose | Scientific role | Native and EFC variants |
| --- | --- | --- |
| Control | True reference for evaluating model behavior and subsequent changes; intended coverage is all nine NEON sites | ELM control and ELM control with EFC |
| PPE | Ensemble performance, parameter sensitivity and surrogate training; best-member and parent-ensemble benchmarks for optimization comparisons | ELM PPE and ELM PPE with EFC |
| Optimized | Full ELM evaluation using selected parameters from the corresponding surrogate/calibration family | Optimized native ELM and optimized EFC ELM, with their own identified solution sets |

While suitable control runs are unavailable, clearly label a PPE median as a temporary reference. Keep the existing four-site PPE2 results identifiable when extending to nine sites, including whether earlier simulations were reused or rerun.

When campaigns are added, use a compact index with **campaign identity, purpose, treatment, sites/period, record link and availability**. Cross-links express scientific relationships; the hub does not require source repositories to be Git submodules.

## Shared scientific content

Use the accepted metric definitions and report GPP/SR observation agreement, soil C/N/C:N, annual GPP/NEE/SR/HR totals and relevant differences, and process relationships. Explain which comparisons answer model-structure, parameter-calibration or combined-effect questions. For PPE, retain individual-member scores and a readable distribution; metrics of the ensemble-median trajectory are a separate quantity.

For optimized ELM runs, compare actual ELM output with the frozen source surrogate for the exact parameter solutions actually simulated under compatible forcing, state, target and depth definitions. Identify the observation version used in every comparison. The [nominated EFC analysis commit](https://github.com/TianyiHu123/E3SM_Soil_EFC/commit/91a54a9fa7423bb7753602b31bbcace4aba9b6a2) supplies the existing PPE2 top-five selection and process-relationship evidence. Reuse its relevant methods and backing data. For all PPE comparisons, the complete applicable response/predictor/rank/layer inventory in [PPE_PUBLICATION.md](PPE_PUBLICATION.md), bound to the campaign's stated variables and coverage, is required; a representative process subset does not satisfy that inventory. Scripts and routine logs remain external.

## PPE2 top-five performance benchmark

The [existing analysis](https://github.com/TianyiHu123/E3SM_Soil_EFC/blob/91a54a9fa7423bb7753602b31bbcace4aba9b6a2/log/07_ppe2_top5_hydrothermal_analysis.md) selects the best joint performers separately within the native and fixed-EFC ensembles at ABBY, JERC, OSBS and SOAP. Its purpose is to compare performance attainable among the sampled PPE members and preserve benchmarks for later optimized full-ELM runs. Selection and model-specific evaluations belong within each PPE campaign record; cross-family process and annual comparisons have their own sibling comparison folder. They remain part of the same PPE study.

Preserve the existing selection: each family/site ranks 1,024 eligible members using daily 2019–2024 GPP RMSE, daily SR RMSE and the original joint C/N log-residual score against release_0003. The C/N score is the recorded quadratic log-residual term `rᵀΣ_obs⁻¹r`, using the observation-only covariance at CV 0.3 and each family's preprocessed spinup `TOTSOMC_NEONDEPTH` / `TOTSOMN_NEONDEPTH`. Sum the three 1-based ordinal ranks; break ties by GPP RMSE, SR RMSE, C/N score, then member ID. Additional reporting metrics describe those same selected members and do not silently rerank them. A different criterion, period, mask or stock operator is an identified analysis revision.

| Retained evidence | Content |
| --- | --- |
| Selection and identity | Top five per site/family: 40 member-treatment entries across four sites, with original rank, member/sample-row mapping, physical parameter-vector identity, component scores/ranks, summed rank and source references. Link the complete existing ranking tables and preserve the declared eligibility/selection rule. |
| Individual-member metrics | At both daily and hourly resolution, list all five GPP/SR metrics, valid count, units, period and mask identity for every selected member. Supply their metric/flux/cycle/annual-stock plots as specified in r2. Keep MAE/bias supplementary and the original C/N selection score separate. |
| Native versus EFC best performance | Compare all five original rank pairs using the complete agreed process inventory and annual stock/flux products in a separate comparison folder. Retain per-family full-ensemble distributions and median trajectories as context. Explain GPP/SR/stock trade-offs. |
| Future optimized-ELM benchmark | Preserve the selected member identities, parameter vectors and compact daily/stock comparison data. Later compare actual optimized ELM solutions with the best PPE member and top-five distribution in their own model family, using compatible observations, period, masks, forcing/state and stock definitions. Cross-family best-performance comparisons may also be retained with these differences explicit. |

Historical source labels such as `control_member` identify a native PPE member; label that member as native PPE in the hub, separately from the Control experiment purpose.

Independently selected native/EFC members can be compared by rank to answer the best-performance question. Their physical metric differences are meaningful under the declared common evaluation basis; differences between family-local rank sums are not effect sizes. A same-parameter treatment comparison is a separate contrast and requires matched physical vectors and compatible setup. Results selected and evaluated on the same observations describe in-sample performance. A future benchmark must use a compatible evaluation basis; the existing top-five 2019–2024 window must not be silently mixed with a different calibration-reporting window.

## Inputs and storage

Record the actual forcing version/path, generated surface filename, parameter basis, initialization/spinup, model/code revisions and authoritative configuration. Atmospheric forcing and generated model surface files belong to this experimental description. Reuse shared input descriptions where appropriate, while identifying each campaign's actual inputs. [The observation inventory](../observations/OBSERVATION_INVENTORY.md) provides the shared NCAR–NEON catalog, soil-source references, Puma forcing backup and recorded Perlmutter examples.

Keep case/build/run directories, bulk forcing and large histories on HPC. Retain the useful configuration evidence, readable report, key figures and compact analysis data here. Component code stays in its owning repositories. The later EFC orchestration discussion decides procedure ownership; this hub records the experiments and their evidence.

### Publication scripts under experiment outputs

As agreed with Tianyi on December 21, experiment-specific publication scripts may stay under an identified folder such as `<experiment-output>/publication/<result-revision>/scripts/`. Keep the exact executed script copies there and record the Perlmutter absolute path, checksums, environment, commands and input/output identities in the campaign record or its existing provenance file. No hub script copy or separate code repository is required. Preserve the script version supporting each retained result when making later revisions. Repository-managed model/OLMT/EFC source keeps its own exact revision references.

These scripts are available through HPC access; say so in the result. The hub still needs accessible figures, readable numbers and compact data sufficient to check or independently recreate its principal tables and figures. This does not claim that an HPC-only script can be executed directly from a hub checkout.

## PPE2 storage on Puma and Perlmutter

Tianyi confirmed the following storage arrangement on December 21, 2026 for the existing native and EFC PPE2 model experiments:

| System | Retained model evidence and planned use |
| --- | --- |
| UA-Puma | Transferred pickle (`pkl`) files and `spinup_preprocessing` products provide the model data needed for surrogate and calibration package computations. |
| Perlmutter | Raw model outputs, cases and run folders are retained here. The native/fixed-EFC four-site r1 packages are published; the complete r2 expansion is published at `46c3384` and passed coordination review after preparation from the existing outputs here. |

This records Tianyi's availability confirmation. The December 22 campaign records now identify consumed paths, variables, member/time/depth coverage and sources from focused Perlmutter inspection; no exhaustive archive audit or general cross-system byte-equivalence claim is implied. The Puma products retain their role as processed/transferred model evidence, while Perlmutter holds the raw execution evidence.
