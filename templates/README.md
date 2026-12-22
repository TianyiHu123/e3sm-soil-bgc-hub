# Reporting templates

Use the template matching the retained scientific product. These are hub publication guides, separate from the development-summary/accounting workflow owned by Session 1. Adapt an adequate existing report rather than creating a second report with the same content.

| Product | Template | Unit of reporting |
| --- | --- | --- |
| Observation product | [observation_product.md](observation_product.md) | One dataset family or identified calibration observation release |
| Surrogate release | [surrogate_release.md](surrogate_release.md) | One identified model family/release or meaningful completed stage |
| Calibration result | [calibration_result.md](calibration_result.md) | A meaningful study checkpoint; related rounds can share the study record |
| ELM experiment | [experiment_result.md](experiment_result.md); PPEs also use [PPE_PUBLICATION.md](../experiments/PPE_PUBLICATION.md) | One coherent campaign, using the common core and purpose section; the PPE standard applies to every PPE campaign |

Writing and synthesis use the guidance in [documents/README.md](../documents/README.md); they do not need another mandatory report template.

## Using a template

Create a readable record under the appropriate area only when preparing real material. `README.md` is a convenient entry filename; a well-named existing report is equally suitable. Fill the placeholders, remove instructional text and inapplicable optional sections, and adapt relative links to the entry's actual location. An unavailable item should be stated plainly when its absence limits use or interpretation.

Keep the question or hypothesis, methods, results and conclusion clear. Put numerical evidence in labelled tables, explain what each main figure establishes, and link its backing data. A record can use a few well-described files; these templates do not prescribe one output per section or require a set of JSON sidecars. Do not copy entire source repositories, development iterations or large HPC archives into the hub.

Record the relevant identities once: scientific family/result, source code and exact revision, model inputs/training dataset, observations, and any linked upstream release. A path and branch name without an exact relevant revision may be insufficient to identify a reproducible baseline; unavailable historical details should remain explicit. Small example usage or configuration snapshots can accompany the record. For experiment-specific publication scripts retained under HPC output folders, use the path/checksum, environment and command provenance allowed by [AGENTS.md](../AGENTS.md#update-one-coherent-record); a new code repository is not required.

Apply the [revision policy](../AGENTS.md#revisions): meaning-preserving changes update the same record; scientific changes receive an identifiable revision linked to the earlier baseline. A revision can remain in the existing study/campaign without duplicating all data. Update the area index and affected overview entries with the result.

## Metric definitions

The accepted primary metrics are **predictive R², RMSE, refined Willmott d_r, KGE (2009), and Pearson r**. For each evaluated population, let `y` be the reference and `p` the prediction, matched using the declared mask. Means, standard deviations and covariances must use that same population.

| Metric | Definition |
| --- | --- |
| Predictive R² | `1 − sum((p − y)^2) / sum((y − mean(y))^2)`; this is not squared correlation |
| RMSE | `sqrt(mean((p − y)^2))`, in the output's physical units |
| Pearson r | `cov(p, y) / (sd(p) × sd(y))` |
| Refined Willmott d_r | Set `A = sum(abs(p − y))` and `B = 2 × sum(abs(y − mean(y)))`. If `A ≤ B`, use `1 − A/B`; otherwise use `B/A − 1` |
| KGE (2009) | `1 − sqrt((r − 1)^2 + (alpha − 1)^2 + (beta − 1)^2)`, with `alpha = sd(p)/sd(y)` and `beta = mean(p)/mean(y)`; equal component weights |

The refined Willmott choice is the paper first published online in 2011 and in the 2012 journal issue: [Willmott, Robeson and Matsuura, DOI 10.1002/joc.2419](https://rmets.onlinelibrary.wiley.com/doi/10.1002/joc.2419). Use `d_r`, rather than the earlier original index `d`. The accepted KGE uses the standard-deviation ratio, not the later coefficient-of-variation variant; [the documented KGE definitions](https://search.r-project.org/CRAN/refmans/hydroGOF/html/KGE.html) distinguish them.

Report mathematically undefined values as **N/A with a reason**, retain valid negative values, and give the valid sample count. For `d_r`, `A = B = 0` is undefined; `B = 0` with `A > 0` gives −1. Other metrics have their own undefined cases; do not replace all constant-input cases with a common arbitrary value. No new pass/fail threshold is imposed here.

Use physical-scale values for the primary scores, evaluating outputs separately. Existing log-scale soil C/N diagnostics or useful MAE/bias diagnostics can remain labelled supplementary evidence. Preserve the definitions of historical results and identify any standardized recalculation as such.

## Reference and aggregation depend on the question

| Record | Reference and population |
| --- | --- |
| Surrogate | Parent ELM is the reference. Headline flux scores pool matched member–time pairs within one site/output/resolution, separately for training and final testing. Robustness supplies one score per held-out repetition. Terminal stock scores use the corresponding members. |
| Calibration | Observations are the reference for each selected solution's surrogate predictions, with the documented time/depth matching and calibration observation version. The parent ELM ensemble is a separate comparison baseline. |
| ELM experiment | Observations are the reference for ELM evaluation. Declare the evaluated population. PPE member scores, their distribution and scores of the ensemble-median trajectory are distinct products. For ELM–surrogate fidelity, state the paired reference/prediction roles explicitly. |

Climatological cycle figures use their own aggregation. Surrogate cycle panels first average within each member, then summarize across members with a median and IQR. That aggregation does not replace the full matched-pair population used for headline scores. Figures based on samples, bins or sufficient statistics must describe their reuse limits; request a focused HPC export when a new analysis needs more information.
