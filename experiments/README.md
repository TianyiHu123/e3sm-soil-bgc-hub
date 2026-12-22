# ELM experiment campaigns

This area retains scientific records for coherent ELM campaigns, grouping their sites and ensemble members. Native and EFC treatments keep identifiable records and links for comparison. Use the [common experiment template](../templates/experiment_result.md) plus its applicable purpose-specific section.

**Availability (December 22, 2026):** two campaign packages are prepared locally in the Perlmutter hub checkout for Tianyi’s push and subsequent publication review. Reports, selected figures and compact data are in the hub; raw histories, restarts, cases and builds remain on Perlmutter. This is not yet a published shared-branch result.

| Campaign | Purpose / treatment | Sites and coverage | Record | Availability |
| --- | --- | --- | --- | --- |
| Original native PPE2 | PPE / native ELM | ABBY/JERC/OSBS/SOAP; 1,024 usable members/site, 2018–2024 histories | [Native campaign](ppe2_native/README.md) | Local package; exact original top five and compact evidence retained |
| Fixed-EFC LITR3+SOIL3 PPE2 | PPE / prescribed EFC | Same four sites and original 1,024-member design; 50-year adjustment then 2018–2024 | [EFC campaign](ppe2_efc_l3s3/README.md) | Local package; accepted production manifests and original top five retained |

The shared [best-performance table](ppe2_native/comparison/best_performance.md) compares independently selected members on physical 2019–2024 release_0003 dates. It retains 40 member-treatment records and 80 individual GPP/SR metric rows, with full-ensemble context. Top-five mean EFC GPP RMSE is higher at all four sites; mean SR RMSE is lower at JERC/OSBS/SOAP and higher at ABBY. Poor absolute fits remain visible. Original native OLMT execution-source uncertainty, changed EFC initial states and other limitations are explicit in the records.

## Current publication scope

Coordination's December 21 review of the [native four-site PPE2 calibration package](../calibration/README.md#publication-review) passed. The current contribution packages the existing native and fixed-EFC LITR3+SOIL3 PPE2 model experiments on Perlmutter, initially ABBY, JERC, OSBS and SOAP; the two local records above implement this scope. Identify the two parent campaigns and their actual member/time coverage, link the [native](../surrogates/ppe2_native/release_0001/README.md) and [fixed-EFC](../surrogates/ppe2_efc_l3s3/release_0001/README.md) surrogate releases, and retain compatible model-observation and native/EFC comparisons. These packages do not establish that the calibration's selected parameter vectors have been run in full ELM.

**Agreed observation authority:** use [release_0003](../observations/calibration_releases/README.md) for this four-site publication. Preserve its measurement values, eligibility masks, uncertainty definitions, calendar matching and effective observation depths. Its native surrogate-error and depth-conversion terms retain their original calibration provenance; they do not automatically define an EFC likelihood or EFC stock operator. Record the model-side stock integration used for each experiment and identify any difference from the earlier calibration analysis. A later observation release does not replace this authority automatically.

Existing cases and model outputs supply this stage; new simulations and EFC MCMC are separate work. Nine-site expansion and optimized full-ELM publication follow evidence of actual completion. Tianyi confirmed the Perlmutter hub checkout on December 22: `/pscratch/sd/t/tianyihu/e3sm-soil-bgc-hub`. The local agent verifies its origin, branch and synchronization before committing.

The December 22 scope includes the existing top-five campaign analysis as a best-performance benchmark within each PPE family. Retain the selected members and their metrics in the current native/EFC PPE2 publication, with reusable identities for later comparison against actual optimized full-ELM results.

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

For optimized ELM runs, compare actual ELM output with the frozen source surrogate for the exact parameter solutions actually simulated under compatible forcing, state, target and depth definitions. Identify the observation version used in every comparison. The [nominated EFC analysis commit](https://github.com/TianyiHu123/E3SM_Soil_EFC/commit/91a54a9fa7423bb7753602b31bbcace4aba9b6a2) supplies the existing PPE2 top-five selection and process-relationship evidence. Retain the relevant scientific results with compact backing data; its full script, log and figure collection need not be duplicated.

## PPE2 top-five performance benchmark

The [existing analysis](https://github.com/TianyiHu123/E3SM_Soil_EFC/blob/91a54a9fa7423bb7753602b31bbcace4aba9b6a2/log/07_ppe2_top5_hydrothermal_analysis.md) selects the best joint performers separately within the native and fixed-EFC ensembles at ABBY, JERC, OSBS and SOAP. Its purpose is to compare performance attainable among the sampled PPE members and preserve benchmarks for later optimized full-ELM runs. This analysis belongs within the PPE campaign records; it does not require another experiment type or a duplicate full report.

Preserve the existing selection: each family/site ranks 1,024 eligible members using daily 2019–2024 GPP RMSE, daily SR RMSE and the original joint C/N log-residual score against release_0003. The C/N score is the recorded quadratic log-residual term `rᵀΣ_obs⁻¹r`, using the observation-only covariance at CV 0.3 and each family's preprocessed spinup `TOTSOMC_NEONDEPTH` / `TOTSOMN_NEONDEPTH`. Sum the three 1-based ordinal ranks; break ties by GPP RMSE, SR RMSE, C/N score, then member ID. Additional reporting metrics describe those same selected members and do not silently rerank them. A different criterion, period, mask or stock operator is an identified analysis revision.

| Retained evidence | Content |
| --- | --- |
| Selection and identity | Top five per site/family: 40 member-treatment entries across four sites, with original rank, member/sample-row mapping, physical parameter-vector identity, component scores/ranks, summed rank and source references. Link the complete existing ranking tables and preserve the declared eligibility/selection rule. |
| Individual-member metrics | For every selected member, list GPP and SR predictive R², RMSE, Pearson r, refined Willmott d_r and KGE (2009), plus valid count, units, period and mask identity. Keep existing MAE/bias as supplementary evidence. Display depth-matched C/N/C:N values and the original C/N selection score separately. |
| Native versus EFC best performance | Compare rank 1 and the full top five with readable per-member metrics, representative flux/stock figures and selected process relationships. Explain trade-offs across GPP, SR and stocks. Retain the full-ensemble distribution and median trajectory as context. |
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
| Perlmutter | Raw model outputs, cases and run folders are retained here. The native/fixed-EFC four-site publication packages were prepared locally December 22 after the completed observation, surrogate and native MCMC publications. |

This records Tianyi's availability confirmation. The December 22 campaign records now identify consumed paths, variables, member/time/depth coverage and sources from focused Perlmutter inspection; no exhaustive archive audit or general cross-system byte-equivalence claim is implied. The Puma products retain their role as processed/transferred model evidence, while Perlmutter holds the raw execution evidence.
