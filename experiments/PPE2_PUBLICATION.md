# PPE2 publication package — agreed revision r2

**Status: agreed December 22, 2026; implementation pending.** This is the scientific package definition for revising the published four-site PPE2 results. The [r1 baseline](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/tree/fc1366ab3a839f3d5b27cc96fa04d7d45d3aecbf/experiments) remains identifiable. This document does not claim that the r2 plots or data already exist.

## Purpose and fixed scientific basis

Provide complete, independently usable native and fixed-EFC PPE2 evaluation packages, plus a separate comparison of their existing top-five candidates and annual ensemble behavior. These results also provide the PPE benchmark for later actual optimized full-ELM simulations.

- Sites: ABBY, JERC, OSBS and SOAP; 1,024 original members per site/family.
- Observation authority: [release_0003](../observations/calibration_releases/README.md), physical 2019–2024 comparison, released variable-specific eligibility and noleap matching. Hourly observations already belong to this release.
- Preserve original top-five membership, rank order, physical parameter vectors and joint GPP/SR/C/N selection. New hourly metrics and plots do not rerank the candidates.
- Preserve the original raw-model stock-depth operators, model setup, source identities and known scientific limitations. Native calibration-specific covariance/bias/depth terms do not become EFC operators.
- Derive the additional publication products from existing outputs. Identify this expanded analysis as r2, link r1, and retain the r1 scripts and evidence. No new model runs, refits, EFC prediction, MCMC or observation regeneration are required by this package.

## Three separately navigable packages

| Location | Contents | Independence requirement |
| --- | --- | --- |
| `experiments/ppe2_native/` | Native full-ensemble package and one selected-five package | Own report, metric plots, flux plots and annual-stock plots; readable without opening the EFC comparison |
| `experiments/ppe2_efc_l3s3/` | The corresponding fixed-EFC packages | Same inventory and definitions, with its own figures and data references |
| `experiments/ppe2_comparison/` | Native/EFC top-five rank-pair process analysis, annual stocks and annual flux contrasts | A sibling of the two family folders, with its own index and links to both campaigns |

Within each family, `full_ensemble/` and `selected_top5/` figure subdirectories are a practical layout; existing authoritative numerical files may be linked rather than copied. Move the current shared comparison material out of the native-only hierarchy when r2 is implemented, updating links and manifests while preserving its r1 Git reference. A comparison figure does not substitute for either family's own plot package.

## Family-specific figure and metric inventory

Apply this inventory to every site in both model families. The selected-five package is one coherent package containing all five individually identifiable candidates, not five duplicated reports.

| Product | Full ensemble | Selected five |
| --- | --- | --- |
| Daily metrics | Five metrics for the pointwise 1,024-member median trajectory; individual-member metric table and distribution plot | Five individual-member scores and a separately labelled pointwise top-five-median score; individual points/distribution plot |
| Hourly metrics | The same products from matched hourly samples | The same products for the unchanged five candidates |
| Daily chronological GPP/SR | Model median and member IQR against observations over 2019–2024 | Five identifiable curves, top-five median/IQR and observations |
| Hourly chronological GPP/SR | Model median and member IQR against observations; readable dated panels cover the period | Five identifiable curves, top-five median/IQR and observations, using the same panel convention |
| Seasonal and diurnal cycles | Seasonal cycles from daily data and diurnal cycles from hourly data, with member median/IQR and observations | The five individual cycles plus top-five median/IQR and observations |
| Annual depth-matched soil C and N | Annual historical stock median/IQR across all 1,024 members, with observed references | Five annual member trajectories plus top-five median/IQR and observed references |

Keep useful existing C:N panels and terminal-spinup diagnostics as separately labelled supplementary evidence. Terminal spinup stocks cannot fill the annual historical-stock requirement.

### Metrics and flux aggregation

Use [predictive R², RMSE, Pearson r, refined Willmott d_r and KGE (2009)](../templates/README.md#metric-definitions). Scores of a median trajectory and the distribution of individual-member scores are distinct. Show both explicitly; a table alone does not satisfy the metric-distribution-plot requirement. Preserve valid negative values and mark undefined scores with counts and reasons.

Calculate headline metrics on actual paired daily or hourly samples, using that output's released mask, units and physical intervals. Climatological-bin scores do not replace these metrics. Daily integration and hourly timestamps must follow the already documented physical calendar and coverage rules; do not apply a blanket timestamp shift. Record coverage and any exclusions explicitly; missing values must not silently change the declared member population or observation mask.

For chronological plots, compute the median/IQR across members at each timestamp. Keep hourly structure visible with dated panels or pages divided into suitable year/month intervals; do not replace the hourly series with only a diurnal cycle or reduce the data to daily values.

For cycles, first average each member within the seasonal day-of-year or diurnal-hour bins, then compute median/IQR across those member cycles. The primary observation-comparison cycles use each variable's eligible observation dates/hours for model and observation alike. Record counts and the source clock/time-zone convention; do not silently relabel UTC as local solar time. Clearly label any additional all-period model cycle. Observations follow their own valid samples and are not given an ensemble-member IQR.

All five selected trajectories and metrics remain identifiable; use consistent member/rank colours and an identifiable rank 1. The selected-median trajectory is a separate summary, not another simulated member.

### Annual soil stocks

Use each member's historical annual h0 means, the original soil1–soil4 pools and the existing depth/partial-layer integration to release_0003 effective depths: 2.00 m at ABBY/JERC/OSBS and 2.13 m at SOAP. Calculate the member/year stock first, then summarize across members within that year. Compute any C:N ratio from paired member C and N before summarizing ratios.

The observed soil stock is a fixed released reference, not a separately measured value in every simulated year. Retain the current observation convention and explain uncertainty only as supported by its source. Full-ensemble historical annual stocks require additional extraction; the r1 terminal-stock distribution is not an alternative.

## Separate native–EFC comparison

### Five rank-pair process packages per site

Retain native rank 1 versus EFC rank 1 through rank 5 versus rank 5: 20 site/rank pairs. These compare independently selected best joint performers. Do not pool all five into a single substitute curve, silently restrict the package to rank 1, or interpret the pairs as a same-parameter structural experiment.

Use all five original x variables:

| X variable | Definition |
| --- | --- |
| `H2OSOI` | Daily layer soil moisture |
| `TSOI` | Daily layer soil temperature |
| `SM_theta_res_Y_esm` | Rolling annual drying intensity |
| `SM_tau_Y_esm` | Rolling annual drying duration |
| `A_Y_T` | Rolling annual mean temperature |

Follow the [original campaign plotting source](https://github.com/TianyiHu123/E3SM_Soil_EFC/blob/91a54a9fa7423bb7753602b31bbcace4aba9b6a2/scripts/plot_ppe2_top5_hydrothermal.py): compute the three rolling features from each selected member's own simulated state, using the preceding 365 days and excluding the current day. Retain 2018 warm-up data where needed for the start of 2019. These are diagnostic predictors, distinct from the fixed prescribed EFC scalar and the native-extension series used to produce that forcing. The scalar is not an x-axis substitute in the required package.

| Response set | Variables and definition |
| --- | --- |
| Total fluxes | SR, GPP, whole-column HR and total root respiration RR |
| Pool HR | `CWDC_HR`, `LITR1_HR`, `LITR2_HR`, `LITR3_HR`, `SOIL1_HR`, `SOIL2_HR`, `SOIL3_HR`, `SOIL4_HR` |

Use a direct compatible RR output if available; otherwise derive `RR = SR − HR` per member and physical time interval. Use total HR or its existing eight-component reconstruction with matched units/time coverage. Preserve derived values and report inconsistencies; do not clip or substitute missing components. NEE belongs in the annual comparison below; it is not required in this process-response inventory.

These are whole-column responses. The ten layer panels identify the predictor layer; they do not imply layer-resolved SR, GPP or pool HR. Retain all ten predictor layers and all requested response/predictor/rank combinations.

### Compact five-layer figures

For each site/rank pair and response/predictor combination, produce one figure for layers 1–5 and another for layers 6–10. Use a compact 2×3 arrangement: five layer panels and one shared legend/annotation space. A starting size near 10.5×6 inches, with readable 8–9 point labels, keeps each panel smaller than the original 9×13-inch vertical layout. Adjust slightly for legibility while retaining the compact arrangement. Label layer numbers, units, member IDs/ranks and the spread represented.

Use the original shared-bin construction and median/Q25/Q75 among days within bins, including the original minimum-count rule and retained bin counts. This day-to-day IQR is distinct from the member IQR in family packages.

For GPP/SR, retain both all-period model relationships and observation-day comparisons. In the latter, compare models on the valid observed days and include observations using the original matching: the mean of the pair's two model-derived predictor values for each observed day. Label these as model-conditioned observation relationships. Include other observations only where the agreed released evidence provides a compatible quantity.

Check representative native/EFC, full/selected and process layouts before rendering the complete inventory. This is a readability check within the task, not a new approval gate. Compact presentation must not reduce site, rank, predictor, response or layer coverage.

### Annual historical stock comparison

Keep the existing useful native/EFC annual C/N comparison layout and observed reference; retain C:N as a supplementary panel. Preserve and label its rank-1 lines and top-five IQR convention. The family-specific packages separately provide the explicitly required full-ensemble and selected-five median/IQR products.

### Annual NEE/GPP/SR/HR/RR comparison

Supply annual tables and plots for **both** populations, shown separately:

1. All 1,024 members per family: native/EFC annual median and member IQR.
2. The selected five per family: individual member totals plus native/EFC top-five median/IQR.

Integrate each member's flux over each physical year first, then calculate ensemble summaries. Derive RR per member/time before integration; do not subtract ensemble medians, independently selected quantiles or summary trajectories. Annual flux totals and annual mean soil stocks are different products.

Use complete physical 2019–2024 model years independently of observation-fit eligibility. Record coverage and preserve incomplete-year flags; do not silently fill missing hours. Show compatible observed annual totals only where supported by coverage. Any observed-window subtotal must be labelled as such and compared on that same window, rather than presented as a complete-year observation. Retain units and the documented NEE sign convention.

## Evidence, storage and completion

Keep exact publication scripts under the experiment output folder, with the agreed path/checksum, environment, commands and input/output provenance. Preserve r1 and identify the r2 script/output revision. Reusable model/workflow code retains its owning repository. Raw model histories, full hourly ensembles, cases and restarts remain on Perlmutter.

The hub must retain the figures and compact numerical backing for the complete inventory: median/IQR trajectories, selected-member daily/hourly values, released observation references/masks, cycle curves/counts, per-member metrics and suitable check statistics, annual member stocks/totals, and process bins/statistics/counts with site/rank/layer/response identities. Full 1,024-member hourly arrays need not be copied into Git. Split compact files where useful; summaries must expose their reuse limits.

A completion message must identify which inventory sections are complete and any concrete missing source evidence. Do not mark the revision complete by replacing requested plots with tables, a representative subset, terminal stocks or different x variables. Update the two family indexes, separate comparison index and existing overview entries, and reread the entire overview. HPC agents commit locally; Tianyi owns the push and PR merge.
