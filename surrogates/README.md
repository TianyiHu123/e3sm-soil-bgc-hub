# Surrogate releases

This area records released predictive models: their training data, inputs/outputs, training/testing performance, robustness, key figures and usable artifact references. Use the [surrogate template](../templates/surrogate_release.md).

**Availability:** this is a source inventory. Hub reports, compact data exports and trained artifacts have not been added. The entries below come from the December 15 pinned review recorded in the [organization checkpoint](https://chatgpt.com/library?file_id=libfile_e92f1e7aea488191a28b136f230e04bd&account_id=personal); they do not establish current HPC availability.

**Current publication priority, December 21:** prepare the native and fixed-EFC PPE2 full-chain packages below on Puma. The [observation collection](../observations/README.md) is published and has passed coordination review. Check each frozen release and its consumed transferred pickle / `spinup_preprocessing` inputs on Puma during preparation; exact parent-experiment references remain sufficient until the full model-experiment packages are prepared on Perlmutter. This publication work preserves the existing releases and proceeds alongside Session 2's extraction work.

## Principal full-chain baselines

| Scientific family | Sites | Recorded release evidence | Hub preparation |
| --- | --- | --- | --- |
| Native PPE1: soil C/N → GPP → SR | ABBY, JERC | [Iter016 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter016/summary.md), family-local `release_0001` | Pending |
| Native PPE2: soil C/N → GPP → SR | ABBY, JERC, OSBS, SOAP | [Iter024 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter024/summary.md), family-local `release_0001` | Next: prepare on Puma |
| Fixed EFC LITR3+SOIL3 PPE2 chain | ABBY, JERC, OSBS, SOAP | [Iter025 released chain](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/three_stage_surrogate/summaries/iter025/summary.md), family-local `release_0001` | Next: prepare on Puma |

Family, treatment and site coverage are part of the identity: `release_0001` alone is ambiguous. These families coexist; an EFC release does not automatically replace its native counterpart. The iteration links identify release evidence in the owning repository; they do not import routine development history into the hub.

## Additional released products in the recorded history

- Nine-site standalone spinup models `drop32` and `drop21_corr080`, using earlier PPE6 data: [release decision](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/spinup_surrogate/summaries/iter012/iter012_release_decision.json).
- Nine-site `forcing-surrogate-v1`: [release decision](https://github.com/TianyiHu123/elm-olmt/blob/a3fef55e40ec356501bf9e5190362e536554c24b/development/spinup_forcing_coupling/summaries/iter002/iter002_decision.json).
- PPE1 stage-specific spinup, GPP and SR releases: three-stage Iter004, Iter008 and Iter013, documented in the organization checkpoint. Their upstream assumptions differ from the final full chain.

These are preparation leads with documented release evidence. Their present support status and treatment during extraction belong to Session 2; no deprecation decision is implied here.

## Artifact and code boundary

Trained artifacts stay on HPC for now. Each prepared record supplies machine/path, artifact identity, the owning repository/branch and exact training commit, plus a small example for inference and any relevant environment requirements. Do not copy all of `elm-olmt` or place surrogate artifacts in its release assets. After extraction, update the hub references to the new surrogate repository's chosen storage.

Retain compact numerical evidence that can reproduce the declared main results. State when summaries or samples limit further analyses. Full training archives and development accounting stay external. Calibration results and selected optimized parameters belong in [calibration](../calibration/README.md).
