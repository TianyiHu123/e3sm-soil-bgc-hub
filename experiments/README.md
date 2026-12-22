# ELM experiment campaigns

This area retains scientific records for coherent ELM campaigns, grouping their sites and ensemble members. Native and EFC treatments keep identifiable records and links for comparison. Use the [common experiment template](../templates/experiment_result.md) plus its applicable purpose-specific section.

**Availability:** no campaign report, case directory or model-output data has been imported. The campaign directions below are the agreed organization and scientific scope, not claims that all runs are finished.

## Current publication scope

Coordination's December 21 review of the [native four-site PPE2 calibration package](../calibration/README.md#publication-review) passed. The next contribution is the existing native and fixed-EFC LITR3+SOIL3 PPE2 model experiments on Perlmutter, initially ABBY, JERC, OSBS and SOAP. Identify the two parent campaigns and their actual member/time coverage, link the [native](../surrogates/ppe2_native/release_0001/README.md) and [fixed-EFC](../surrogates/ppe2_efc_l3s3/release_0001/README.md) surrogate releases, and retain compatible model-observation and native/EFC comparisons. These packages do not establish that the calibration's selected parameter vectors have been run in full ELM.

**Agreed observation authority:** use [release_0003](../observations/calibration_releases/README.md) for this four-site publication. Preserve its measurement values, eligibility masks, uncertainty definitions, calendar matching and effective observation depths. Its native surrogate-error and depth-conversion terms retain their original calibration provenance; they do not automatically define an EFC likelihood or EFC stock operator. Record the model-side stock integration used for each experiment and identify any difference from the earlier calibration analysis. A later observation release does not replace this authority automatically.

Existing cases and model outputs supply this stage; new simulations and EFC MCMC are separate work. Nine-site expansion and optimized full-ELM publication follow evidence of actual completion. The Perlmutter hub checkout still needs to be identified before the local contribution.

## Three experiment purposes

| Purpose | Scientific role | Native and EFC variants |
| --- | --- | --- |
| Control | True reference for evaluating model behavior and subsequent changes; intended coverage is all nine NEON sites | ELM control and ELM control with EFC |
| PPE | Parameter sensitivity and surrogate training; parent ensemble for optimization comparisons | ELM PPE and ELM PPE with EFC |
| Optimized | Full ELM evaluation using selected parameters from the corresponding surrogate/calibration family | Optimized native ELM and optimized EFC ELM, with their own identified solution sets |

While suitable control runs are unavailable, clearly label a PPE median as a temporary reference. Keep the existing four-site PPE2 results identifiable when extending to nine sites, including whether earlier simulations were reused or rerun.

When campaigns are added, use a compact index with **campaign identity, purpose, treatment, sites/period, record link and availability**. Cross-links express scientific relationships; the hub does not require source repositories to be Git submodules.

## Shared scientific content

Use the accepted metric definitions and report GPP/SR observation agreement, soil C/N/C:N, annual GPP/NEE/SR/HR totals and relevant differences, and process relationships. Explain which comparisons answer model-structure, parameter-calibration or combined-effect questions. For PPE, retain individual-member scores and a readable distribution; metrics of the ensemble-median trajectory are a separate quantity.

For optimized ELM runs, compare actual ELM output with the frozen source surrogate for the exact parameter solutions actually simulated under compatible forcing, state, target and depth definitions. Identify the observation version used in every comparison. The [nominated EFC analysis commit](https://github.com/TianyiHu123/E3SM_Soil_EFC/commit/91a54a9fa7423bb7753602b31bbcace4aba9b6a2) is a process-relationship example, not a requirement to duplicate its entire script or log collection.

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
| Perlmutter | Raw model outputs, cases and run folders are retained here. Preparation of the full PPE2 model-experiment packages is now the next publication stage, after the completed observation, surrogate and native MCMC publications. |

This records Tianyi's availability confirmation. Exact paths, consumed variables, member/time/depth coverage and source identities will be recorded from the files used during each package's preparation; no new filesystem audit or cross-system byte-equivalence claim is implied. The Puma products retain their role as processed/transferred model evidence, while Perlmutter holds the raw execution evidence.
