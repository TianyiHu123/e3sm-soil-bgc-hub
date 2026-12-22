# Surrogate releases

This area records released predictive models: their training data, inputs/outputs, training/testing performance, robustness, key figures and usable artifact references. Use the [surrogate template](../templates/surrogate_release.md).

**Hub contents, December 21, 2026:** the [native PPE2 package](ppe2_native/release_0001/README.md) and [fixed-EFC PPE2 package](ppe2_efc_l3s3/release_0001/README.md) are published with reports, five-metric training/test and held-out robustness tables, ten standardized figures per family, compact arrays, historical uncertainty products and artifact-use references. Their numerical and documented-definition review passed; the reporting-code availability follow-up below also passed. Trained artifacts remain on Puma; PPE1 is still a source lead.

The December 21 Puma contribution records byte/hash checks for both frozen 76-payload releases, original transferred pickles / `spinup_preprocessing` products, parameter files, snapshots and 336 monthly forcing files per family. The new evaluation preserves the original models, splits, inference and distinct historical precision conventions; it does not retrain or revise uncertainty. The [observation collection](../observations/README.md) remains the reviewed reuse reference. Parent configurations and exact source identities are included now; full ELM experiment hub packages follow on Perlmutter. Session 2 extraction remains separate.

## Publication review

Coordination reviewed [published commit 771cb86](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/commit/771cb867fa0f482ae6a1a0ab3d4564f41f2e2a82) on December 21. For each family, all 528 standardized rows (48 training/test and 480 robustness) reproduce the five declared metrics from retained stock pairs and full-population flux statistics. Split memberships, joint-grid populations, declared file inventories, selected checksums, inference-example arrays and sampled figures agree with the descriptions. Existing core inference and training-source pins are accessible. This review did not independently repeat the HPC source comparisons or download the full member-cycle arrays.

**Source-publication follow-up resolved December 21:** GitHub now resolves exact reporting/plotting/example commit [`d392bef5c5f585a16b9e0b7a2ccdbe600bc65cfa`](https://github.com/TianyiHu123/elm-olmt/tree/d392bef5c5f585a16b9e0b7a2ccdbe600bc65cfa/development/three_stage_surrogate/tools/hub_publication). The remote Git blob IDs match the owning checkout for README, export, example, both training patches and plotting patch. Applying each training patch to its recorded launch reconstructs the stated closeout driver/configuration bytes. The externally retained numerical export has the recorded SHA-256 `a8d0118cc44e7f7b1f2f1b32d7c775b6c3220250e0556db64f531731f40fab4c`; applying the published plotting patch reproduces the committed export byte-for-byte. The documented ancillary historical serializer/validator differences remain explicit. Together with coordination's numerical/definition review, this closes the identified surrogate publication follow-up without changing a numerical product.

The [native PPE2 four-site calibration package](../calibration/README.md#publication-review) is now published and its December 21 review passed. The next publication stage is the existing native/fixed-EFC PPE2 model experiments on Perlmutter. EFC MCMC remains deferred until surrogate extraction and workflow improvements are complete.

## Principal full-chain baselines

| Scientific family | Sites | Recorded release evidence | Hub preparation |
| --- | --- | --- | --- |
| Native PPE1: soil C/N → GPP → SR | ABBY, JERC | [Iter016 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter016/summary.md), family-local `release_0001` | Pending |
| Native PPE2: soil C/N → GPP → SR | ABBY, JERC, OSBS, SOAP | [Iter024 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter024/summary.md), family-local `release_0001` | [Published report/data](ppe2_native/release_0001/README.md); source access verified |
| Fixed EFC LITR3+SOIL3 PPE2 chain | ABBY, JERC, OSBS, SOAP | [Iter025 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter025/summary.md), family-local `release_0001` | [Published report/data](ppe2_efc_l3s3/release_0001/README.md); source access verified |

Family, treatment and site coverage are part of the identity: `release_0001` alone is ambiguous. These families coexist; an EFC release does not automatically replace its native counterpart. The iteration links identify release evidence in the owning repository; they do not import routine development history into the hub.

## Additional released products in the recorded history

- Nine-site standalone spinup models `drop32` and `drop21_corr080`, using earlier PPE6 data: [release decision](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/spinup_surrogate/summaries/iter012/iter012_release_decision.json).
- Nine-site `forcing-surrogate-v1`: [release decision](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/spinup_forcing_coupling/summaries/iter002/iter002_decision.json).
- PPE1 stage-specific spinup, GPP and SR releases: three-stage Iter004, Iter008 and Iter013, documented in the organization checkpoint. Their upstream assumptions differ from the final full chain.

These are preparation leads with documented release evidence. Their present support status and treatment during extraction belong to Session 2; no deprecation decision is implied here.

## Artifact and code boundary

Trained artifacts stay on HPC for now. Each prepared record supplies machine/path, artifact identity, the owning repository/branch and exact training commit, plus a small example for inference and any relevant environment requirements. Do not copy all of `elm-olmt` or place surrogate artifacts in its release assets. After extraction, update the hub references to the new surrogate repository's chosen storage.

Retain compact numerical evidence that can reproduce the declared main results. State when summaries or samples limit further analyses. Full training archives and development accounting stay external. Calibration results and selected optimized parameters belong in [calibration](../calibration/README.md).
