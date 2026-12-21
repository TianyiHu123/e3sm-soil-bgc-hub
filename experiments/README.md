# ELM experiment campaigns

This area retains scientific records for coherent ELM campaigns, grouping their sites and ensemble members. Native and EFC treatments keep identifiable records and links for comparison. Use the [common experiment template](../templates/experiment_result.md) plus its applicable purpose-specific section.

**Availability:** no campaign report, case directory or model-output data has been imported. The campaign directions below are the agreed organization and scientific scope, not claims that all runs are finished.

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
