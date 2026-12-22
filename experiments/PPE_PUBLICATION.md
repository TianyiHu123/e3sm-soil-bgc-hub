# PPE publication standard

**Scope: all perturbed-parameter ensemble (PPE) publications in this project. Agreed December 22, 2026.** This standard defines the required scientific products, plot organization, aggregation and reusable evidence for every PPE campaign. Apply it alongside the [general experiment template](../templates/experiment_result.md). It does not declare any campaign complete.

Each campaign records its own scientific inputs and actual coverage. The [current PPE2 application](README.md#current-ppe2-application-of-the-standard) is the first implementation of this standard; its sites, ensemble size, observation release, dates and revision status are campaign settings, not universal constants.

## Purpose and campaign-specific scientific basis

Provide a complete, independently usable evaluation package for each PPE model family and a separate comparison package when compatible counterparts are available. These results supply full-ensemble and selected-member benchmarks for later actual optimized full-ELM simulations.

Record the following in the campaign's own result, without duplicating this standard:

| Campaign setting | Required identity |
| --- | --- |
| Coverage | Sites or spatial units; model families; planned, realized and usable member populations; exclusions |
| Observation basis | Exact released product/version, variables, units, dates, eligibility, physical time/clock convention, calendar and effective depths |
| Model setup and operators | Executed source/configuration, forcing and state, stock pools and depth integration, HR/RR definitions and actual variable mappings |
| Selected members | Criterion, eligible pool, selection/rank/tie rules, original member IDs and physical parameter-vector identities |
| Process comparison | Counterpart families, declared rank-pair contrasts, predictor definitions/lookback method, all relevant predictor layers and response pools |
| Revision and storage | Result/source revision, preceding baseline where present, actual availability and retained script/data locations |

Retain the five highest-ranked eligible members under the campaign's declared selection rule by default. If fewer than five are eligible, record the actual count and reason. This standard does not impose a new selection algorithm; preserve an existing selection and do not rerank it when adding descriptive metrics. Changed selections or scientific definitions need an identified revision under [AGENTS.md](../AGENTS.md#revisions).

Preserve model-specific stock operators, source identities and known limitations. A calibration-derived covariance, bias or depth term is not automatically valid for another model family. Packaging derives products from the declared existing outputs; new simulations, refits, inference, calibration or observation regeneration are separate scoped work.

## Independently navigable model packages and comparison

| Location | Contents | Independence requirement |
| --- | --- | --- |
| `experiments/<campaign>_<family>/` | Each model family's full-ensemble and selected-member packages | Own report, metrics, flux/cycle plots and annual-stock plots; readable without opening a cross-family comparison |
| Another family in the same campaign, when available | The same complete inventory for that model family | Its own figures and data references |
| `experiments/<campaign>_comparison/`, when counterparts are available | Rank-pair process analysis, annual stocks and annual flux contrasts | A sibling of the model-family folders, with its own index and links to the compared records |

Within each family, `full_ensemble/` and `selected_top5/` figure subdirectories are a practical layout; authoritative numerical files may be linked rather than copied. Cross-family figures belong in the sibling comparison package, with links and manifests updated when reorganizing earlier results. Preserve the earlier scientific revision. A comparison figure does not substitute for a family's own plot package. A single-family campaign still requires its complete model-specific package; it does not require inventing an unavailable counterpart.

## Family-specific figure and metric inventory

Apply this inventory to every declared site/spatial unit and model family, using its full usable member population. The selected-member package is one coherent package containing all selected candidates individually identified, rather than duplicated reports. Five is the standard selected count when at least five eligible members exist.

| Product | Full ensemble | Selected five |
| --- | --- | --- |
| Daily metrics | Five metrics for the pointwise full-ensemble median trajectory; individual-member metric table and distribution plot | Five individual-member scores and a separately labelled pointwise top-five-median score; individual points/distribution plot |
| Hourly metrics | The same products from matched hourly samples | The same products for the unchanged five candidates |
| Daily chronological GPP/SR | Model median and member IQR against observations over the declared evaluation period | Five identifiable curves, top-five median/IQR and observations |
| Hourly chronological GPP/SR | Model median and member IQR against observations; readable dated panels cover the period | Five identifiable curves, top-five median/IQR and observations, using the same panel convention |
| Seasonal and diurnal cycles | Seasonal cycles from daily data and diurnal cycles from hourly data, with member median/IQR and observations | The five individual cycles plus top-five median/IQR and observations |
| Annual depth-matched soil C and N | Annual historical stock median/IQR across all declared usable members, with observed references | Five annual member trajectories plus top-five median/IQR and observed references |

Keep useful existing C:N panels and terminal-spinup diagnostics as separately labelled supplementary evidence. Terminal spinup stocks cannot fill the annual historical-stock requirement.

### Metrics and flux aggregation

Use [predictive R², RMSE, Pearson r, refined Willmott d_r and KGE (2009)](../templates/README.md#metric-definitions). Scores of a median trajectory and the distribution of individual-member scores are distinct. Show both explicitly; a table alone does not satisfy the metric-distribution-plot requirement. Preserve valid negative values and mark undefined scores with counts and reasons.

Calculate headline metrics on actual paired daily or hourly samples, using that output's released mask, units and physical intervals. Climatological-bin scores do not replace these metrics. Daily integration and hourly timestamps must follow the already documented physical calendar and coverage rules; do not apply a blanket timestamp shift. Record coverage and any exclusions explicitly; missing values must not silently change the declared member population or observation mask.

For chronological plots, compute the median/IQR across members at each timestamp. Keep hourly structure visible with dated panels or pages divided into suitable year/month intervals; do not replace the hourly series with only a diurnal cycle or reduce the data to daily values.

For cycles, first average each member within the seasonal day-of-year or diurnal-hour bins, then compute median/IQR across those member cycles. The primary observation-comparison cycles use each variable's eligible observation dates/hours for model and observation alike. Record counts and the source clock/time-zone convention; do not silently relabel UTC as local solar time. Clearly label any additional all-period model cycle. Observations follow their own valid samples and are not given an ensemble-member IQR.

All five selected trajectories and metrics remain identifiable; use consistent member/rank colours and an identifiable rank 1. The selected-median trajectory is a separate summary, not another simulated member.

### Annual soil stocks

Use each member's historical annual stock means and the campaign's declared pool/depth operator, including partial boundary layers where required to match the chosen observation depth. Record the actual pool definitions, output variables, units, depth grid and temporal averaging; do not assume one campaign's depth or pool scheme applies to another. Calculate the member/year stock first, then summarize across members within that year. Compute any C:N ratio from paired member C and N before summarizing ratios.

If the released observed stock is a fixed reference, repeating it across plot years does not imply annual measurements. If time-resolved stock observations exist, retain their actual dates and coverage. Explain uncertainty only as supported by the source. Extract historical annual stocks for the full declared member population; terminal-stock distributions are not an alternative.

## Separate comparison between model families

### Five rank-pair process packages per site

For each declared family contrast and site, retain rank 1 versus rank 1 through rank 5 versus rank 5, using the recorded eligible selected counts. These compare independently selected best performers under each campaign's declared criterion. Keep different criteria or setup differences explicit. Do not pool the selected members into one substitute curve, restrict the package to rank 1, or interpret rank pairing as a same-parameter structural experiment.

For native/EFC soil-BGC comparisons, the standard predictor set contains all five established quantities below. Use the campaign's exact source variables, units and predictor implementation; record any scientifically different predictor definition as a campaign setting and identified revision rather than silently dropping an axis.

| X variable | Definition |
| --- | --- |
| `H2OSOI` | Daily layer soil moisture |
| `TSOI` | Daily layer soil temperature |
| `SM_theta_res_Y_esm` | Rolling annual drying intensity |
| `SM_tau_Y_esm` | Rolling annual drying duration |
| `A_Y_T` | Rolling annual mean temperature |

The [established plotting method](https://github.com/TianyiHu123/E3SM_Soil_EFC/blob/91a54a9fa7423bb7753602b31bbcace4aba9b6a2/scripts/plot_ppe2_top5_hydrothermal.py) computes the three rolling features from each selected member's own simulated state over the preceding 365 model days, excluding the current day. Preserve the campaign's pinned predictor implementation and document its lookback/calendar convention; retain enough preceding data for the first evaluation date. A different implementation must be identified explicitly. These diagnostic predictors are distinct from a prescribed EFC scalar or the upstream inputs used to generate it. The scalar is not a substitute predictor axis.

| Response set | Variables and definition |
| --- | --- |
| Total fluxes | SR, GPP, whole-column HR and total root respiration RR |
| Pool HR | Every relevant respiration pool in the campaign's actual decomposition scheme; list source fields, components and mappings explicitly |

Use a direct compatible RR output if available; otherwise derive `RR = SR − HR` per member and physical time interval when SR and HR definitions support that identity. Use total HR or a documented complete pool reconstruction with matched units/time coverage and column basis. Preserve derived values and report inconsistencies; do not clip or substitute missing components. NEE belongs in the annual comparison below; it is not required in this process-response inventory.

These are whole-column responses. Layer panels identify the predictor layer; they do not imply layer-resolved SR, GPP or pool HR. Retain every relevant active predictor layer declared by the model/feature source and all response/predictor/rank combinations. Actual layer count and pool structure are campaign properties.

### Compact five-layer figures

For each site/rank pair and response/predictor combination, group consecutive predictor layers in sets of up to five. A ten-layer campaign therefore has layers 1–5 and 6–10 in two figures; campaigns with other layer counts retain all their layers in additional or partial groups. Use a compact 2×3 arrangement: five layer panels and one shared legend/annotation space. A starting size near 10.5×6 inches, with readable 8–9 point labels, keeps each panel smaller than the original 9×13-inch vertical layout. Adjust slightly for legibility while retaining the compact arrangement. Label layer numbers, units, member IDs/ranks and the spread represented.

Use the declared shared-bin construction and median/Q25/Q75 among days within bins, retaining bin edges, counts and the minimum-count rule. Preserve an existing campaign's method; identify a changed method rather than silently rebinning. This day-to-day IQR is distinct from the member IQR in family packages.

For GPP/SR, retain both all-period model relationships and observation-day comparisons. In the latter, compare models on valid observed days and document how observation values are assigned predictor coordinates. For the established native/EFC method, use the mean of the pair's two model-derived predictor values for each observed day; preserve a different campaign's identified matching method explicitly. Label these as model-conditioned observation relationships. Include other observations only where the agreed released evidence provides a compatible quantity.

Check representative model-family, full/selected and process layouts before rendering the complete inventory. This is a readability check within the task, not a new approval gate. Compact presentation must not reduce site, rank, predictor, response or layer coverage.

### Annual historical stock comparison

Compare annual depth-matched C/N with compatible observations and retain C:N as a useful supplementary panel. Show the selected populations and identify the centre line explicitly. An existing rank-1-line/top-five-IQR layout may be preserved when labelled, alongside the member-level backing. The family-specific packages separately provide the explicitly required full-ensemble and selected-five median/IQR products.

### Annual NEE/GPP/SR/HR/RR comparison

Supply annual tables and plots for **both** populations, shown separately:

1. The full declared usable ensemble of each family: annual median and member IQR.
2. The selected members of each family: individual totals plus selected-population median/IQR.

Integrate each member's flux over each physical year first, then calculate ensemble summaries. Derive RR per member/time before integration; do not subtract ensemble medians, independently selected quantiles or summary trajectories. Annual flux totals and annual mean soil stocks are different products.

Use complete physical model years in the declared comparison period and actual calendar, independently of observation-fit eligibility. Record coverage and preserve incomplete-year flags; do not silently fill missing hours. Show compatible observed annual totals only where supported by coverage. Any observed-window subtotal must be labelled as such and compared on that same window, rather than presented as a complete-year observation. Retain units and the documented NEE sign convention.

## Evidence, storage and completion

Keep exact publication scripts under the experiment output folder, with machine/absolute path, checksums, environment, commands and input/output provenance. Preserve prior script versions and identify the result's actual script/output revision. Reusable model/workflow code retains its owning repository. Raw model histories, full hourly ensembles, cases and restarts remain in the campaign's declared external storage.

The hub must retain the figures and compact numerical backing for the complete inventory: median/IQR trajectories, selected-member daily/hourly values, released observation references/masks, cycle curves/counts, per-member metrics and suitable check statistics, annual member stocks/totals, and process bins/statistics/counts with site/rank/layer/response identities. Full member-by-hour archives need not be copied into Git. Split compact files where useful; summaries must expose their reuse limits.

A completion message must identify which inventory sections are complete and any concrete missing source evidence. Genuinely unavailable observations, missing counterpart families or scientifically inapplicable products require a specific explanation in the campaign record; do not fabricate results or silently waive applicable requirements. Classify an available source awaiting extraction or plotting as unfinished work. Do not mark the revision complete by replacing requested plots with tables, a representative subset, terminal stocks or different x variables. Update all affected family indexes, the comparison index when applicable and existing overview entries, and reread the entire overview. HPC agents commit locally; Tianyi owns the push and PR merge.
