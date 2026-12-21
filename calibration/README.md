# Calibration studies and results

This area holds meaningful optimization checkpoints: the question being tested, surrogate and observation identities, likelihood/prior design, selected parameter solutions, readable evidence and scientific conclusions. Use [calibration_result.md](../templates/calibration_result.md).

**Availability:** the standards are documented; no study package, parameter export, plotting bundle or chain has been added to this starter.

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
