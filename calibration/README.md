# Calibration studies and results

This area holds meaningful optimization checkpoints: the question being tested, surrogate and observation identities, likelihood/prior design, selected parameter solutions, readable evidence and scientific conclusions. Use [calibration_result.md](../templates/calibration_result.md).

**Availability:** no calibration study package, parameter export or plotting bundle has yet been added to the hub. Full chains remain on HPC by design.

## Current publication priority

Prepare the existing **native ELM PPE2 four-site Iter015 calibration candidate result** for ABBY, JERC, OSBS and SOAP on Puma. The [completed source summary](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/summaries/iter015/summary.md) and [frozen production configuration](https://github.com/TianyiHu123/elm-olmt/blob/b12308822574510f58a534e90975b0abc892c6b4/development/mcmc_optimization/slurm/iter015/production_config.json) identify the run root, selected candidates and numerical policy. They are preparation leads; this source review does not establish a new HPC artifact audit.

The package binds the [native surrogate release](../surrogates/ppe2_native/release_0001/README.md) to [calibration observation release_0003](../observations/calibration_releases/README.md). Preserve its actual three selected vectors/site, selection evidence, original uncertainty/operator terms and four-thread/chunk-16 calibration behavior. The result is a candidate release with scientific limitations; it does not establish posterior convergence or improved full-ELM performance. Resolve the [surrogate reporting-source publication item](../surrogates/README.md#publication-review) without changing the historical numerical products.

**EFC MCMC is deferred until Session 2 surrogate extraction and Session 1 workflow improvements are complete**, as directed by Tianyi on December 21. Existing native-result publication proceeds using the frozen source and is not delayed by those development efforts.

## Unit of organization

Group related rounds, random-seed runs and method comparisons within a coherent study. Publish a reusable baseline, a usable selected-solution result, or a supported finding that changes the study's direction. A useful negative result or abandoned method can qualify. Routine optimization iterations do not each need a hub entry.

When adding the first study, use a small index with columns for **study/question, surrogate family, observation release, retained checkpoint, record link and availability**. Add real entries as packages arrive; do not create an entry for every historical iteration by default.

## Package conventions

- For candidate-result packages, retain three selected parameter solutions per site, their exact vectors and an explicit account of the selection pool, rule, scores and origin. They need not come from three different MCMC random seeds. A methods-only or negative checkpoint can omit candidate outputs with a short explanation.
- Use the full 1,024-member parent ELM ensemble as the baseline, with median and IQR. Label it as the ensemble reference or temporary substitute for unavailable controls.
- Retain the six agreed figure groups and their compact supporting data when applicable: posterior tracking, flux metric heatmaps, flux time series, soil C/N/C:N comparisons, flux scatter comparisons and parameter ranges.
- Identify one primary selected solution consistently for both GPP and SR scatter comparisons. Preserve the actual calibration observation basis.
- Use a documented late retained analysis window for parameter-range displays. Detailed plateau selection remains a task for the separate MCMC package-preparation discussion; the starter introduces no convergence threshold or automated detector.

Full chains and bulky intermediate analyses remain on HPC. Complete observation releases belong in [observations](../observations/README.md); small copies may also remain inside a result's plotting data with the source identity recorded. Actual optimized ELM runs belong in [experiments](../experiments/README.md) and link back to the exact selected solutions here.
