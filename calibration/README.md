# Calibration studies and results

This area holds meaningful optimization checkpoints: the question being tested, surrogate and observation identities, likelihood/prior design, selected parameter solutions, readable evidence and scientific conclusions. Use [calibration_result.md](../templates/calibration_result.md).

**Availability:** the [native PPE2 four-site candidate package](ppe2_native_four_site/README.md) is prepared and committed locally for Tianyi to push. It retains original parameter exports, twelve selected vectors/origins, six figure groups per site and compact reproduction data. Full chains remain on HPC.

| Study / question | Surrogate family | Observation release | Retained checkpoint | Record | Availability |
| --- | --- | --- | --- | --- | --- |
| Four independent native PPE2 calibrations: joint GPP/SR/C/N fit | Native four-site release_0001, Iter023 uncertainty | Native PPE2 release_0003 | Completed Iter015 production candidates; 48 chains, 6,291,456 proposals | [Result and evidence](ppe2_native_four_site/README.md) | Local preparation, not pushed; reporting code also requires Tianyi's push |

## Current publication priority

Coordination reviews the native ABBY/JERC/OSBS/SOAP package after Tianyi publishes both owning reporting code and hub commits. It binds the [native surrogate](../surrogates/ppe2_native/release_0001/README.md) and [observation release_0003](../observations/calibration_releases/README.md), with original uncertainty/depth, exact selections and historical four-thread/chunk-16 adapter route. The package uses full 1,024-member parent IQR comparisons and continuous steps 1025–2048 for sampled ranges, labelled late-window samples with no plateau established.

The result remains explored candidates with scientific limits: poor ABBY/SOAP SR fit, unresolved OSBS low-SR-tail behavior and cross-population disagreement. It establishes neither converged posterior draws nor improved full-ELM performance. The [surrogate reporting-source availability follow-up](../surrogates/README.md#publication-review) passed December 21; no historical numerical product changed.

**EFC MCMC is deferred until Session 2 surrogate extraction and Session 1 workflow improvements are complete**, as directed by Tianyi on December 21. Existing native-result publication proceeds using the frozen source and is not delayed by those development efforts.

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
