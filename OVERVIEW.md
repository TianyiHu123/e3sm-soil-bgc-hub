# Project overview

**Updated: December 21, 2026.** Hub publication was checked on this date. The accepted organization decisions and earlier scientific evidence remain grounded in the [organization checkpoint](https://chatgpt.com/library?file_id=libfile_e92f1e7aea488191a28b136f230e04bd&account_id=personal) and the dated source records below. This update does not report a new audit of HPC files or new scientific results.

## Scientific objective

Connect NEON observations, empirical microbial environmental-response information, ELM experiments, surrogates and parameter calibration to assess soil-respiration and soil-carbon behavior. Keep the evidence for model-structure changes distinguishable from the evidence for parameter optimization.

## Present state and next steps

| Topic | Present state and evidence | Limitation or open question | Next step |
| --- | --- | --- | --- |
| Hub setup | Initial documentation, inventory and templates are published in [e3sm-soil-bgc-hub](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/tree/main) on `main`. Planned Puma clone: `/xdisk/chopinsong/tianyihu/e3sm-soil-bgc-hub`, under the parent directory supplied by Tianyi on December 21 | Tianyi has not cloned the hub on Puma yet; Perlmutter clone location and synchronization state remain unverified | Tianyi clones on Puma; the agent verifies the actual clone and shared branch, then prepares the first soil C/N contribution |
| Observations | Five retained product families and their known storage/derivation are recorded in the [inventory](observations/OBSERVATION_INVENTORY.md); scope confirmed December 20 | No dataset payloads copied here; some historical processing details are unavailable | First prepare the existing `NEON_soilC_N_CN.csv` from the recorded Puma soil root with a concise source/method description; preserve its values and explicit provenance limitations |
| Surrogate baselines | A December 15 pinned source review identified two-site PPE1, four-site native PPE2 and four-site EFC PPE2 full-chain releases; see the [surrogate index](surrogates/README.md) | HPC artifacts and reformatted hub packages are not present here; source review is not a current filesystem check | Prepare readable metrics, agreed figures, compact supporting data and artifact-use references for each retained release |
| Calibration | The [package design](templates/calibration_result.md) is settled, including three selected solutions per site and the full 1,024-member parent ensemble reference | Existing optimization packages have not been repackaged; detailed plateau selection remains deferred | Use a separate MCMC release-preparation discussion to prepare a meaningful study checkpoint with its identified observation release |
| ELM experiments | [Control, PPE and optimized purposes](experiments/README.md) and their native/EFC comparisons are defined | Nine-site controls and expanded PPE campaigns are plans in this record; actual completion must be established from their owning evidence | Record existing campaigns with exact configurations and compatible evaluation evidence before extending their scope |
| Retained writing | The [documents area](documents/README.md) supports stable filenames and useful parallel coauthor versions | No manuscript, presentation or synthesis file has been imported into the hub | Add selected outputs with lasting value and links to the results they use |

## Active development and shared dependencies

These are coordination notes, not published development results. Detailed state belongs with the named topic's current source records.

| Workstream | Accepted direction | Shared dependency or next decision |
| --- | --- | --- |
| Session 1 — workflow improvement | Use historical evidence to simplify a common workflow, tested through surrogate/MCMC work | Review failures, interruptions, avoidable checkpoints and portability problems; distinguish workflow rules from HPC documentation |
| Session 2 — surrogate extraction | Separate surrogate/calibration code from `elm-olmt`, preserving the ELM pickle interface and scientific behavior | Settle architecture and ownership in that topic before implementation; update hub artifact references after an actual migration |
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
