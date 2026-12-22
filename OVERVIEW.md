# Project overview

**Updated: December 21, 2026.** Hub publication was checked on this date. The accepted organization decisions and earlier scientific evidence remain grounded in the [organization checkpoint](https://chatgpt.com/library?file_id=libfile_e92f1e7aea488191a28b136f230e04bd&account_id=personal) and the dated source records below. The Puma checkout and observation sources were inspected in the December 21 contributions. All five agreed observation families are now published, and coordination's publication review passed on December 21; see the [observation index](observations/README.md) for the review scope. Historical source and scientific-use limitations remain explicit.

## Scientific objective

Connect NEON observations, empirical microbial environmental-response information, ELM experiments, surrogates and parameter calibration to assess soil-respiration and soil-carbon behavior. Keep the evidence for model-structure changes distinguishable from the evidence for parameter optimization.

## Present state and next steps

| Topic | Present state and evidence | Limitation or open question | Next step |
| --- | --- | --- | --- |
| Hub setup | The agreed structure and all five observation families are published on `main` in [e3sm-soil-bgc-hub](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/tree/main). Verified Puma clone: `/xdisk/chopinsong/tianyihu/e3sm-soil-bgc-hub`; origin `git@github.com:TianyiHu123/e3sm-soil-bgc-hub`, shared branch `main` | Perlmutter clone location and synchronization remain unverified | Continue the publication sequence below; verify the Perlmutter working clone before preparing model-experiment packages there |
| Observations | All five agreed families in the [inventory](observations/OBSERVATION_INVENTORY.md) are published: [soil C/N](observations/soil_cn/README.md), [yearly SR inputs](observations/sr_neonsoilflux/README.md), [merged SR](observations/sr_processed/README.md), [v4 evaluation products](observations/ncar_neon_v4/README.md), and [complete calibration releases 0001–0003](observations/calibration_releases/README.md). Coordination publication review passed December 21 | Historical provenance, coverage, uncertainty and compatibility limits remain explicit. Calibration release_0003 is native PPE2; EFC compatibility is unestablished | Observation publication is complete for the agreed existing scope. Preserve the identified versions and use their documented definitions in later packages |
| Surrogate baselines | [Native PPE2](surrogates/ppe2_native/release_0001/README.md) and [fixed-EFC PPE2](surrogates/ppe2_efc_l3s3/release_0001/README.md) reports and compact data are published: four sites, frozen family-local release_0001, 819 training / 205 protected test and 20 development-validation repetitions. Coordination's December 21 numerical and documented-definition checks passed; see the [review scope](surrogates/README.md#publication-review) | Reporting/plotting source commit `d392bef` remains unavailable on GitHub, so full publication acceptance is pending. SOAP daily SR R² is 0.508 native / 0.446 EFC; stock convergence warnings remain. These scores assess ELM fidelity | Tianyi publishes the existing owning-code commit; verify the exact source and reconcile availability. The next result package is native four-site PPE2 MCMC |
| Calibration | The next package is the existing native PPE2 four-site [Iter015 candidate result](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/summaries/iter015/summary.md), with native surrogate release_0001 and observation release_0003; see the [calibration index](calibration/README.md) | No calibration result package is yet in the hub. Iter015 reports candidates with scientific limits, not converged posterior draws or full-ELM improvement. EFC MCMC is deferred until Session 2 extraction and Session 1 workflow improvements are complete | Prepare the native ABBY/JERC/OSBS/SOAP package on Puma, preserving its three selected solutions/site, original numerical policy, uncertainty, retained-population evidence and full 1,024-member parent comparisons |
| ELM experiments | [Control, PPE and optimized purposes](experiments/README.md) and their native/EFC comparisons are defined. The native/EFC PPE2 storage split is recorded in the [experiment index](experiments/README.md#ppe2-storage-on-puma-and-perlmutter), based on Tianyi's December 21 confirmation | Nine-site controls and expanded PPE campaigns are plans in this record; actual completion must be established from their owning evidence | After the native PPE2 MCMC package, switch to Perlmutter to prepare existing native/EFC PPE2 model-experiment packages with exact configurations, actual coverage and compatible observation comparisons |
| Retained writing | The [documents area](documents/README.md) supports stable filenames and useful parallel coauthor versions | No manuscript, presentation or synthesis file has been imported into the hub | Add selected outputs with lasting value and links to the results they use |

**Current publication order, agreed December 21:** observations are complete. Native and fixed-EFC PPE2 surrogate reports/data are published and their numerical review passed; close the remaining reporting-code publication item before recording full surrogate acceptance. The next package is the existing native PPE2 four-site MCMC result on Puma, followed by PPE2 model-experiment packages on Perlmutter. EFC MCMC has not run and is deferred until both surrogate extraction and workflow improvements are complete.

Earlier packages retain exact parent-experiment and source identities, with the ELM evidence needed for their own comparisons. Tianyi confirms December 21 that native and EFC PPE2 model data needed for surrogate/calibration package computations are available on Puma as transferred pickle files and `spinup_preprocessing` products. Raw model outputs, cases and run folders are retained on Perlmutter. Surrogate and native MCMC preparation can therefore remain on Puma; the full experiment packages follow later on Perlmutter. Exact consumed Puma pickle, spinup, parameter, forcing, configuration and frozen-snapshot identities have now passed byte/hash checks for both surrogate families; see their package verification records. This verifies the consumed Puma evidence, not byte equivalence to Perlmutter raw execution trees.

Existing calibration observation releases retain their original selection, uncertainty and depth/operator provenance, including identified model/surrogate-derived terms where present. Use authoritative existing source references until the corresponding hub experiment record is available, then add its cross-links.

## Active development and shared dependencies

These are coordination notes, not published development results. Detailed state belongs with the named topic's current source records.

| Workstream | Accepted direction | Shared dependency or next decision |
| --- | --- | --- |
| Session 1 — workflow improvement | Use historical evidence to simplify a common workflow, tested through surrogate/MCMC work | Review failures, interruptions, avoidable checkpoints and portability problems; distinguish workflow rules from HPC documentation. EFC MCMC waits for completion of this work and Session 2 extraction |
| Session 2 — surrogate extraction | Separate surrogate/calibration code from `elm-olmt`, preserving the ELM pickle interface and scientific behavior | Settle architecture and ownership in that topic before implementation; update hub artifact references after migration. EFC MCMC waits for completion of extraction and Session 1 improvements; existing native-result publication can proceed independently |
| Performance investigation | Target at least 2× speed and approximately 50% CPU efficiency, or assess a compatible GPU route | Establish comparable measurements first; the goals are not reported achievements |
| EFC orchestration | Connect model preparation, EFC prediction and ELM execution with clearer repository responsibilities | Decide orchestration ownership and interfaces in the dedicated topic; the hub stores the resulting evidence |

The coordination chat handles shared priorities and unresolved interfaces. Topic contributors maintain their own retained hub updates; coordination adds no approval gate. Use [STARTING_CHATS.md](STARTING_CHATS.md) to start or resume either role.

## Scientific comparisons to preserve

- Native and EFC control runs are the intended true baselines across nine NEON sites. A PPE median is an explicitly labelled temporary reference while a suitable control is unavailable.
- PPE experiments describe parameter sensitivity and supply surrogate training targets. Surrogate fidelity to ELM and ELM agreement with observations answer different questions.
- Optimized full ELM runs use identified solutions from the matching surrogate/calibration family. Compare them with their relevant controls, with each other where scientifically compatible, and with predictions from the frozen source surrogate for the exact simulated solutions.
- New comparisons use one explicitly identified, scientifically suitable observation version. Preserve the observation basis of the original calibration; a later version of the same observations does not automatically provide independent validation.

Detailed evidence and interpretation belong in the linked result records. Populate this overview with supported findings as those records become available; do not infer findings from the existence of files or proposed analyses.

## Maintaining this overview

Update these entries in place. Preserve evidence dates unless a fact has been rechecked, replace resolved questions and stale next actions, and read the whole file after editing. Link new scientific revisions to their earlier baselines. Routine iteration updates remain in the owning development records.
