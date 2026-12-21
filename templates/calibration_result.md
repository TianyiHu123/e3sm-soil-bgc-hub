# {Calibration study / retained result title}

Template guidance: replace braces, remove this paragraph, and adjust links for the final location. Use this report for a reusable scientific checkpoint, including a supported negative/method finding. Related rounds and seeds can contribute to one study; do not create a report per iteration. A methods-only result can omit candidate-specific sections and figures with a brief explanation. See the [calibration area](../calibration/README.md).

| Identity | Value |
| --- | --- |
| Study / result revision / date | {Stable identifiers; relation to earlier retained baseline} |
| Scientific purpose | {Candidate release, method comparison, negative finding, etc.} |
| Sites and treatment | {Sites; native ELM or EFC; parent ensemble/campaign} |
| Frozen surrogate release | {Exact release and validated adapter/source reference} |
| Frozen observation release | {Exact release, including uncertainty/operator products; link in observations} |
| Calibration and analysis source | {Repository, branch labels and exact executed commits; frozen diffs if applicable} |
| Full-ELM follow-up | {Linked experiment record if performed; otherwise state its status} |

## Scientific summary

**Question or hypothesis:** {What calibration/design question does this checkpoint address?}

**Method:** {Target, inference/search design and comparison in a few sentences.}

**Results:** {Numerical finding, selected candidates or supported negative result.}

**Conclusion and use:** {What is reusable; what remains unestablished; consequence for the next step.}

## Inputs and method

Describe the parameterization, priors/bounds/transformations, target/likelihood, flux and stock constraints, depth mapping, observational and surrogate uncertainty, initialization, runs and stopping rule. Keep distinct targets identifiable. Pin small configurations or source references instead of copying the development repository or all logs.

**Observation comparison:** {Variables, dates, units, resolution, masks, aggregation, stock depths and uncertainty definitions. Identify calibration-fit evidence versus any genuinely independent evaluation.}

**ELM baseline:** use the **full 1,024-member parent ensemble**, identifying its campaign, treatment, sites and data version. The median is a temporary control proxy where true control runs are unavailable; label it accordingly. Preserve the original surrogate training/test identities when discussing surrogate accuracy.

**Comparisons retained:** {Readable approach/evidence/conclusion table when several methods or likelihood targets contribute. Include useful abandoned approaches and the conditions limiting a negative result.}

## Selected parameter solutions

For candidate-result packages, identify **three parameter solutions per site**. They may originate from the same or different MCMC random-seed runs. Retain exact physical vectors and historical selections; report unavailable candidates rather than inventing additional solutions.

**Candidate pool:** {Included runs/targets and intervals; eligibility filters; duplicate handling.}

**Actual selection rule:** {Criterion with weights/normalization, thresholds, diversity and tie-breaking rules; algorithmic or user-selected; pinned code/configuration or decision record. The reporting metrics below are not automatically the selection rule.}

| Site / solution ID | Role | Source run / random seed / walker / step | Selection evidence and reason | Exact vector reference |
| --- | --- | --- | --- | --- |
| {Site / S1} | Primary | {Recorded origin or representative-vector derivation} | {Scores/ranks and reason} | {Readable parameter table} |
| {Site / S2} | Alternative | {Origin} | {Scores/ranks and reason} | {Readable parameter table} |
| {Site / S3} | Alternative | {Origin} | {Scores/ranks and reason} | {Readable parameter table} |

Use the **same primary solution for both GPP and SR scatter plots**, under this release's documented overall criterion. Keep solution IDs/colors consistent across all panels. Record missing historical rationale as a gap; do not assign a newer selector's rule to earlier choices.

## Exploration and retained parameter range

**Trace score:** {Physical-parameter log posterior or sampling-coordinate score; exact target and units/convention.}

Prefer a documented late interval after sustained score flattening, excluding initial unstable exploration. If no defensible plateau is identified, use the release's **already documented late-analysis window** and label it **“late-window samples; no plateau established.”** Recover a missing historical window from evidence rather than inventing one. Detailed plateau detection remains a preparation task; this template imposes no detector, tolerance or new convergence gate.

| Site / run / target | Retained start–end | Included walkers / states | Rule and reason | Drift / trapping / convergence status |
| --- | --- | --- | --- | --- |
| {Identity} | {Recorded interval} | {Counts} | {Plateau evidence or documented late window} | {What is and is not established} |

Report sampled parameter minima–maxima from the declared retained population, not merely deduplicated candidates or representative solutions. Identify any pooling across runs/targets. A score plateau or descriptive range does not establish posterior convergence or credible intervals. Preserve an earlier selected solution even if it lies outside the later retained range, explaining its origin.

## Readable numerical evidence

Evaluate selected-solution **surrogate predictions versus observations**, separately by site, variable and temporal resolution, over documented matched samples. Retain exact values, units and sample counts alongside heatmaps. Full-ELM performance is a separate follow-up result.

| Site / solution | Output / resolution / units | Valid samples | Predictive R² | RMSE | Refined d_r | KGE (2009) | Pearson r |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| {Site / S1–S3} | {GPP or SR; resolution and units} | {n} | {value} | {value} | {value} | {value} | {value} |

Use the [shared five-metric definitions](README.md#metric-definitions), with `y=observation` and `p=prediction`. Refined Willmott is **d_r (2011 online)** and KGE uses the **2009 standard-deviation-ratio form**. Preserve valid negative scores and report undefined values as N/A with a reason; retain valid sample counts. Do not silently relabel historical formulas. These scores assess observation fit, whereas surrogate-release scores assess agreement with parent ELM.

**Stock evidence:** {Readable selected-solution C, N and C:N values, matched observation depth/physical basis, ensemble summaries and relevant uncertainty. Derive each ratio from paired C/N values before summarizing.}

## Figures for candidate-result packages

| Group | Accepted contents and interpretation | Figure / finding |
| --- | --- | --- |
| 1. Posterior tracking | Clearly labelled score traces by run/target, showing overall optimization behavior and the retained interval; state convergence limitations | {Link and main finding} |
| 2. GPP/SR metric heatmaps | The five accepted metrics for each selected solution's surrogate prediction versus observations | {Link and main finding} |
| 3. Flux time series | Full ELM 1,024-member median with **25th–75th-percentile IQR**; GPP observations as **dots**; SR observation estimate as a **line with its uncertainty band**; three distinguishable surrogate-solution curves | {Link and main finding} |
| 4. Soil C, N and C:N | ELM ensemble as vertical boxes, matched observation as a horizontal dashed line, selected solutions as dots; caption defines box statistics and depth/basis | {Link and main finding} |
| 5. GPP/SR scatter | Ensemble-median trajectory versus observations and the **same primary solution** versus observations, using comparable dates/resolution | {Link and main finding} |
| 6. Parameter ranges | ELM ensemble range, late-retained MCMC sampled min–max and selected values on a common coordinate, retaining readable physical values | {Link and main finding} |

For SR, verify the released observation product's uncertainty meaning and aggregation; identify the statistic in the caption. Do not silently interpret a supplied sigma as a standard error, a 95% interval or a combined likelihood-error band. ELM IQR describes member spread. For parameter coordinates, document the transform and whether the ensemble range means realized extrema or design bounds; preserve out-of-range values. These choices must not change the recorded populations.

Existing 819-member 5th/95th-percentile development envelopes cannot be relabelled as the accepted full-1,024-member IQR. Existing candidate-only ranges cannot be relabelled as full retained-chain exploration. Identify any required focused export/calculation explicitly.

## Compact supporting data and reproduction

Retain enough data to recreate the reported comparisons; choose practical formats and combine related content where useful. These rows do not prescribe separate files or an additional accounting layer.

| Content | Location and meaning |
| --- | --- |
| Selected physical vectors and origin/selection evidence | {Readable table; exported model parameter product if available} |
| Selected surrogate predictions, matched observations, dates, masks and uncertainty | {Compact plotting data; units, calendar and dimensions; GPP/SR may have different dates} |
| Full-parent-ensemble comparison summaries and matched stock values | {Median/IQR and stock distributions or adequate compact values; member identity/population} |
| Posterior trace summaries and retained parameter ranges | {Run/target/window identities and enough retained data for the declared figures} |
| Numerical metric tables and versioned plotting code | {Local tables; pinned script/configuration and minimal command} |
| Full chain / original source data | {HPC system and absolute path; last availability check or “not checked”} |

Full released observation products belong in the [observations area](../observations/README.md); small embedded observation copies in each plotting bundle are acceptable supporting evidence. Preserve the full source release identity, including uncertainty/operator dependencies, even when some measurement arrays are identical across releases. Full chains and large execution products stay on HPC.

State reuse limits and any missing exports. Do not present sampled/display summaries as evidence for arbitrary new analyses. A release-preparation export can reuse validated caches when sufficient; new trajectories or candidates may require additional frozen-surrogate evaluation and should be identified as such.

## Conclusions, limitations and revision note

{Explain fit/trade-offs, evidence about exploration, surrogate validity limits and the intended use of selected vectors. Distinguish candidate quality, posterior convergence and demonstrated full-ELM improvement. For a negative/method result, state what was tested, what was ruled out or remained inconclusive, and why that changes the next step.}

{If revised: identify the earlier baseline, changed data/model/analysis or scientific interpretation and the effect on conclusions. Changes preserving scientific meaning can update this record through Git history. A scientific revision may stay in this study entry without duplicate data or a separate directory. A software-only stage can use a short release/source note instead of this full report.}
