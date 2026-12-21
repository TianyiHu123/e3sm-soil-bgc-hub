# Surrogate releases

This area records released predictive models: their training data, inputs/outputs, training/testing performance, robustness, key figures and usable artifact references. Use the [surrogate template](../templates/surrogate_release.md).

**Hub contents, December 21, 2026:** the [native PPE2 package](ppe2_native/release_0001/README.md) and [fixed-EFC PPE2 package](ppe2_efc_l3s3/release_0001/README.md) are prepared in this checkout with reports, five-metric training/test and held-out robustness tables, ten new figures per family, compact arrays, historical uncertainty products and artifact-use references. These are local contributions awaiting Tianyi's push and coordination review. Trained artifacts remain on Puma; PPE1 is still a source lead.

Both frozen 76-payload releases, original transferred pickles / `spinup_preprocessing` products, parameter files, snapshots and 336 monthly forcing files per family passed current byte/hash checks. The new evaluation preserves the original models, splits, inference and distinct historical precision conventions; it does not retrain or revise uncertainty. The [observation collection](../observations/README.md) remains the reviewed reuse reference. Parent configurations and exact source identities are included now; full ELM experiment hub packages follow on Perlmutter. Session 2 extraction remains separate.

## Principal full-chain baselines

| Scientific family | Sites | Recorded release evidence | Hub preparation |
| --- | --- | --- | --- |
| Native PPE1: soil C/N → GPP → SR | ABBY, JERC | [Iter016 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter016/summary.md), family-local `release_0001` | Pending |
| Native PPE2: soil C/N → GPP → SR | ABBY, JERC, OSBS, SOAP | [Iter024 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter024/summary.md), family-local `release_0001` | [Prepared package](ppe2_native/release_0001/README.md); local, not pushed |
| Fixed EFC LITR3+SOIL3 PPE2 chain | ABBY, JERC, OSBS, SOAP | [Iter025 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter025/summary.md), family-local `release_0001` | [Prepared package](ppe2_efc_l3s3/release_0001/README.md); local, not pushed |

Family, treatment and site coverage are part of the identity: `release_0001` alone is ambiguous. These families coexist; an EFC release does not automatically replace its native counterpart. The iteration links identify release evidence in the owning repository; they do not import routine development history into the hub.

## Additional released products in the recorded history

- Nine-site standalone spinup models `drop32` and `drop21_corr080`, using earlier PPE6 data: [release decision](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/spinup_surrogate/summaries/iter012/iter012_release_decision.json).
- Nine-site `forcing-surrogate-v1`: [release decision](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/spinup_forcing_coupling/summaries/iter002/iter002_decision.json).
- PPE1 stage-specific spinup, GPP and SR releases: three-stage Iter004, Iter008 and Iter013, documented in the organization checkpoint. Their upstream assumptions differ from the final full chain.

These are preparation leads with documented release evidence. Their present support status and treatment during extraction belong to Session 2; no deprecation decision is implied here.

## Artifact and code boundary

Trained artifacts stay on HPC for now. Each prepared record supplies machine/path, artifact identity, the owning repository/branch and exact training commit, plus a small example for inference and any relevant environment requirements. Do not copy all of `elm-olmt` or place surrogate artifacts in its release assets. After extraction, update the hub references to the new surrogate repository's chosen storage.

Retain compact numerical evidence that can reproduce the declared main results. State when summaries or samples limit further analyses. Full training archives and development accounting stay external. Calibration results and selected optimized parameters belong in [calibration](../calibration/README.md).
