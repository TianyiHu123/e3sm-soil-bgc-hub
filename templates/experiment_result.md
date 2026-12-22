# {Campaign title} — {result revision}

Template guidance: copy into an experiments campaign entry, fill the placeholders, remove this paragraph and adjust links. Retain the common core and the relevant purpose-specific subsection; omit the others. Explain missing or inapplicable evidence briefly. This general template does not require new simulations or a plot for every variable. For every PPE campaign, the [PPE publication standard](../experiments/PPE_PUBLICATION.md) determines the required plots, resolutions and populations; record the campaign-specific scientific settings in its own result.

## Question and identity

**Question or hypothesis:** {What does this experiment test?}

**Main finding:** {Quantitative outcome and its scope; do not preselect an improvement.}

| Field | Record |
| --- | --- |
| Campaign / result identity | {Stable campaign name; identifiable scientific revision} |
| Run purpose / model variant | {Control, PPE or Optimized full ELM} / {native ELM or ELM with EFC} |
| Status and coverage date | {Planned, incomplete or completed evidence; date checked} |
| Related campaign / calibration | {Links to relevant native/EFC counterparts and source calibration} |
| Earlier result | {Prior revision or none; scientific change and whether runs were reused or rerun} |

Meaning-preserving edits use this record's Git history. Changed data, model, analysis or scientific meaning receive an identifiable revision linked to the earlier baseline; a new directory or duplicate dataset is not automatically needed. Corrections to units or uncertainty labels can change scientific meaning.

## Executed setup and coverage

| Item | Executed evidence / exact reference |
| --- | --- |
| Model, OLMT and EFC source | {Repository, branch, exact commit; EFC variant or not applicable} |
| Configuration and parameters | {Pinned executed recipe/configuration; parameter basis; preserve source/config changes absent from the recorded commit} |
| Forcing and surface inputs | {Product/version, actual forcing files or range, generated surface file, machine/path and source reference} |
| Initialization / spinup | {Initial state, spinup design and relevant dates; shared or separately spun-up states for comparisons} |
| Model output definitions | {Flux/stock fields, components, units, sign conventions, calendar, temporal/depth aggregation} |

| Site | Planned coverage | Completed, usable members / solutions | Period | Exclusions / missing evidence |
| --- | --- | --- | --- | --- |
| {Site} | {Target} | {Identities and count} | {Dates} | {Reason or none} |

Keep atmospheric forcing and generated surface-file provenance here. Link soil C/N observation-source tables and released evaluation data through [observations](../observations/README.md). Active case, build and run directories remain in the HPC campaign workspace.

## Observation basis and matching

| Quantity | Released product / version | Time / depth / units | Matching, mask and aggregation | Valid count |
| --- | --- | --- | --- | --- |
| GPP | {Reference} | {Definition} | {Rule} | {n} |
| SR | {Reference} | {Definition} | {Rule} | {n} |
| Soil C / N / C:N | {Reference} | {Depth and stock basis} | {Integration / ratio definition} | {n} |

Use the explicitly agreed observation release for the comparison and pin its identity. If none has been agreed, choose a scientifically suitable released version and explain the choice. Apply the same compatible measurement basis, periods, masks and aggregation to the configurations in that contrast. Identify model-specific uncertainty and stock-depth operators separately; an observation release carrying native calibration terms does not automatically make those terms valid for EFC. Preserve the observations used for parameter selection as calibration provenance. Reprocessing the same observations does not by itself provide independent validation.

## Shared scientific results

### 1. GPP and SR against observations

Use the [shared metric definitions](README.md#metric-definitions): predictive R², RMSE, Pearson r, refined Willmott d_r and KGE (2009). Record physical units, valid counts and reasons for undefined scores. Historical scores retain their definitions unless an identified recalculation is supplied.

| Site / output / resolution | Evaluated trajectory or population | n | R² | RMSE (units) | r | d_r | KGE |
| --- | --- | --- | --- | --- | --- | --- | --- |
| {Site / GPP or SR / resolution} | {Control, member, median trajectory or solution} | {n} | {value} | {value} | {value} | {value} | {value} |

{Link readable detailed scores and selected time-series figures. Explain the main performance differences, missing coverage and uncertainty shown.}

For PPE, retain individual-member scores, summarize their distribution in the report, and give the pointwise ensemble-median trajectory's scores separately. A median of member scores is a different quantity from the score of a median trajectory. Do not apply surrogate pooled member–time scoring automatically to these experiment results.

### 2. Soil stocks

| Site / configuration / population | Effective depth | Soil C (units) | Soil N (units) | C:N basis | Observation comparison |
| --- | --- | --- | --- | --- | --- |
| {Identity} | {Depth / integration} | {Value or distribution} | {Value or distribution} | {Definition and value} | {Matched evidence} |

{Interpret differences using compatible soil-pool, depth and stock definitions. A single observed stock does not imply a requirement for time-series skill scores.}

### 3. Annual totals and differences

| Site / year / configuration | GPP | NEE | SR | HR | Coverage / units / sign |
| --- | --- | --- | --- | --- | --- |
| {Identity} | {Total} | {Total} | {Total} | {Total} | {Convention} |

{Link relevant EFC-minus-native or optimized-minus-control differences and name the actual reference. State temporal coverage and accumulation method. These selected totals are not a closed carbon budget.}

### 4. Process relationships

{Describe the meaningful relationships examined among GPP, SR, total HR, LITR3/SOIL3 HR, SOC or SON and EFC predictors, soil temperature or moisture. Select evidence that addresses the question.}

| Response / predictor | Source and role | Time / depth / selected population | Aggregation and spread | Finding / figure |
| --- | --- | --- | --- | --- |
| {Variables and units} | {Model output, active EFC input, external diagnostic covariate or observed quantity} | {Coverage and selection} | {Bins, counts, median/IQR meaning} | {Result and link} |

The [accepted EFC example](https://github.com/TianyiHu123/E3SM_Soil_EFC/commit/91a54a9fa7423bb7753602b31bbcace4aba9b6a2) supplies the scientific/visual reference. All PPE comparisons follow the [PPE publication standard](../experiments/PPE_PUBLICATION.md), including the complete declared predictor/rank/layer/response inventory and compact groups of up to five predictor layers. Native/EFC soil-BGC comparisons retain the five established predictors; record each campaign's exact implementation, pool mapping and coverage. State whether spread is among members or among days within bins. Label observations grouped by model-derived predictors accordingly. A native-run diagnostic EFC covariate is not an active native-model input; a layer-specific predictor does not make a whole-column response layer resolved.

## Purpose-specific evidence — keep the applicable subsection

### Control

{Identify the reference parameters and configuration; distinguish the nine-site target from completed coverage. Link the corresponding native/EFC control. Describe baseline fluxes, stocks and process behavior.}

### PPE

{Record parameter definitions, bounds, sampling design, realized/usable member coverage and connection to surrogate-training datasets. Link the member-level metric table and ensemble distributions. Describe sensitivity evidence only when actually computed; ensemble spread alone does not establish formal parameter sensitivity.}

When best-member selection is part of the campaign question, retain its existing criterion, eligibility pool, ranking/tie rules, observations, period and selected identities. Report each selected member's five GPP/SR metrics, valid counts and units, plus the stock values and score used in selection. Preserve exact parameter-vector identities and compact comparison data for later optimized-ELM benchmarks. For all PPE publications, follow the [PPE publication standard](../experiments/PPE_PUBLICATION.md): each family has its own full-ensemble and selected-member metrics/plots at daily and hourly resolution, chronological and climatological flux views, and annual historical depth-matched stocks. Use the campaign's full usable ensemble and declared selection, with five selected members by default. Process and annual comparisons occupy a separate sibling folder when counterparts are available. Scores of median trajectories, individual-member metric distributions, member IQR and day-bin IQR must be distinguishable. Adding descriptive metrics does not change the original ranking.

Separately selected native/EFC best members answer a best-performance comparison. Show physical scores and their trade-offs; family-local ordinal rank sums do not quantify cross-family effect sizes. Identify selection and evaluation on the same observations as in-sample performance.

### Optimized full ELM

{Link the corresponding native or EFC surrogate and calibration releases. Record exact parameter-solution identities, vectors and selection provenance; distinguish selected solutions from the subset actually simulated.}

| Site / simulated solution | Source surrogate / calibration | Actual ELM versus frozen surrogate | Observation performance / relevant control |
| --- | --- | --- | --- |
| {Identity} | {Pinned releases} | {Paired metric or compact figure; compatible target and any mismatch} | {Evidence link} |

Compare actual ELM outputs with the frozen source surrogate's predictions for the exact simulated solutions. Establish compatible model variant, forcing, initialization/target state, period and depth. Equal parameter vectors alone do not ensure comparable targets. Describe approximation differences and unavailable/incompatible evidence explicitly.

When a matching PPE best-member benchmark has been published, also compare the actual optimized ELM solutions against its best member and top-five distribution within the same model family. Use compatible observations, evaluation period/masks and stock operators; identify any new evaluation revision. Preserve true-control and ensemble-context comparisons alongside this benchmark. Surrogate-only candidate predictions are a different evidence type from actual optimized ELM output.

## Comparisons and interpretation

| Contrast retained in this report | Question / result | Conditions and limits |
| --- | --- | --- |
| {Configuration A minus B; linked records} | {Supported finding} | {Parameter, forcing, initialization, observation and selection differences} |

{Keep only relevant contrasts: native versus EFC controls; each optimized model versus its own control; optimized native versus optimized EFC; or native versus EFC PPE. A separate comparison record is useful only when it has its own scientific purpose.}

Name a **temporary PPE-median reference** explicitly when a true control is unavailable, including its source campaign and member population. A pointwise median may not be a simulated member. For a same-parameter PPE treatment contrast, match physical parameter vectors and compatible setup; matching member IDs or ranks alone is insufficient. Independently selected top members may instead be compared by rank for the best-performance question, with selection and setup differences explicit. Comparing separately optimized native/EFC models combines model-treatment and parameter differences and does not isolate EFC structure alone.

**Conclusion and limitations:** {What the evidence supports, quantitative trade-offs, uncertainty, missing results and which new question follows.}

## Reusable evidence and external products

| Evidence | Accessible file / pinned link | Meaning and reproduction instructions |
| --- | --- | --- |
| Main numbers and figures | {Compact CSV/NetCDF/NPZ/figures as appropriate} | {Variables, units, identities, masks and aggregation; readable table where technical format needs explanation} |
| Process-curve data, where used | {Compact export} | {Bin coordinates/edges, curve statistics, counts and identities for retained figures} |
| Analysis / plotting recipe | {Repository revision, or preserved HPC publication-script paths and checksums; command/environment reference} | {How to regenerate the principal tables and figures; identify any HPC-only script access} |
| Large retained outputs | {HPC machine and path} | {Contents, known availability and retrieval needs} |

Keep one authoritative set of numerical values underlying readable tables and reusable data. Compact accessible evidence should support checking or independently recreating the main tables and figures without raw HPC outputs; running the exact publication script may require access to its documented HPC location. Larger or new analyses may require a focused HPC export. Link already-versioned recipes when available. Experiment-specific publication scripts may instead remain under the output folder with preserved versions, absolute paths, checksums, environment, commands and input/output identities, as described in [AGENTS.md](../AGENTS.md#update-one-coherent-record). Copy executed configuration snapshots only when useful. Do not mirror complete source repositories, case/build/run folders or routine execution logs.
