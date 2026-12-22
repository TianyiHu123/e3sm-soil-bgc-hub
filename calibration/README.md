# Calibration studies and results

This area holds meaningful optimization checkpoints: the question being tested, surrogate and observation identities, likelihood/prior design, selected parameter solutions, readable evidence and scientific conclusions. Use [calibration_result.md](../templates/calibration_result.md).

**Availability:** the [native PPE2 four-site candidate package](ppe2_native_four_site/README.md) is published, and coordination's December 21, 2026 review passed. It retains original parameter exports, twelve selected vectors/origins, six figure groups per site and compact reproduction data. The exact reporting-code commit is accessible on GitHub. Full chains remain on HPC.

| Study / question | Surrogate family | Observation release | Retained checkpoint | Record | Availability |
| --- | --- | --- | --- | --- | --- |
| Four independent native PPE2 calibrations: joint GPP/SR/C/N fit | Native four-site release_0001, Iter023 uncertainty | Native PPE2 release_0003 | Completed Iter015 production candidates; 48 chains, 6,291,456 proposals | [Result and evidence](ppe2_native_four_site/README.md) | Published; numerical, selection/export and source-access review passed December 21 |

## Publication review

Coordination reviewed [published commit d0d4f11](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/commit/d0d4f116efb6fdf6bd4dedebab6f39923dab7802) on December 21. All 32 metric rows reproduce the five declared metrics from compact data. The matched daily observations, eligibility masks, uncertainties, source-hour membership and native stock-depth terms agree with observation release_0003. All 12 selected physical/unit vectors and their origins reconcile with the retained selection evidence; all 216 text-export parameter values and 72 mapped primary NetCDF values match exactly. The four primary selections recover the historical ranking rule. The 48 trace summaries and continuous steps 1025–2048 range records reconcile with the original population identities and historical source definition; they remain late-window samples with no plateau established.

The full 1,024-member parent stock comparisons and their quantiles reproduce from retained paired values. Parent flux quantile ordering, masks and median metrics pass; the full raw member-time arrays were not reprocessed in this review. Declared file presence, downloaded payload checksums, report links and sampled figures pass. Exact reporting commit [`ada25ba9dd6995d9936c3a4c368a863108de5e50`](https://github.com/TianyiHu123/elm-olmt/tree/ada25ba9dd6995d9936c3a4c368a863108de5e50/development/mcmc_optimization/tools/hub_publication) is accessible, and published patches reconstruct the executed source and its recorded differences. Original HDF backends and complete candidate-vector inventories were not downloaded, so this review does not repeat raw-chain extrema or the full alternative-selection calculation. The documented full HPC validation remains separate from these compact checks.

The package binds the [native surrogate](../surrogates/ppe2_native/release_0001/README.md) and [observation release_0003](../observations/calibration_releases/README.md), preserving original uncertainty/depth, selections and the historical four-thread/chunk-16 adapter route.

The result remains explored candidates with scientific limits: poor ABBY/SOAP SR fit, unresolved OSBS low-SR-tail behavior and cross-population disagreement. It establishes neither converged posterior draws nor improved full-ELM performance. The [surrogate reporting-source availability follow-up](../surrogates/README.md#publication-review) passed December 21; no historical numerical product changed.

## Current publication priority

Proceed to the existing native and fixed-EFC PPE2 [model-experiment packages on Perlmutter](../experiments/README.md#current-publication-scope), initially ABBY/JERC/OSBS/SOAP. Use observation release_0003 as the agreed observation authority while keeping each model's stock operator and any native-specific calibration terms explicit.

**EFC MCMC is deferred until Session 2 surrogate extraction and Session 1 workflow improvements are complete**, as directed by Tianyi on December 21. Publication of existing model experiments can proceed independently.

## Unit of organization

Group related rounds, random-seed runs and method comparisons within a coherent study. Publish a reusable baseline, a usable selected-solution result, or a supported finding that changes the study's direction. A useful negative result or abandoned method can qualify. Routine optimization iterations do not each need a hub entry.

The index above groups the retained study across its targets and populations; routine development iterations remain with their owning effort.

## Package conventions

- For candidate-result packages, retain three selected parameter solutions per site, their exact vectors and an explicit account of the selection pool, rule, scores and origin. They need not come from three different MCMC random seeds. A methods-only or negative checkpoint can omit candidate outputs with a short explanation.
- Use the full 1,024-member parent ELM ensemble as the baseline, with median and IQR. Label it as the ensemble reference or temporary substitute for unavailable controls.
- Retain the six agreed figure groups and their compact supporting data when applicable: posterior tracking, flux metric heatmaps, flux time series, soil C/N/C:N comparisons, flux scatter comparisons and parameter ranges.
- Identify one primary selected solution consistently for both GPP and SR scatter comparisons. Preserve the actual calibration observation basis.
- Use a documented late retained analysis window for parameter-range displays. Detailed plateau selection remains a task for the separate MCMC package-preparation discussion; the starter introduces no convergence threshold or automated detector.

Full chains and bulky intermediate analyses remain on HPC. Complete observation releases belong in [observations](../observations/README.md); small copies may also remain inside a result's plotting data with the source identity recorded. Actual optimized ELM runs belong in [experiments](../experiments/README.md) and link back to the exact selected solutions here.
