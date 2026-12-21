# {Surrogate release title}

Template guidance: replace braces, remove this paragraph, and adjust links for the final location. Use the sections applicable to a component-only release; identify missing historical evidence without inventing it. Publish a completed, reusable stage here; development iterations stay with the owning repository. See the [surrogate area](../surrogates/README.md).

| Identity | Value |
| --- | --- |
| Release / scientific revision | {Stable release ID; revision if applicable; date} |
| Family and treatment | {PPE/PPE2/etc.; native ELM or EFC; component or full chain} |
| Intended use | {Supported inference/calibration use and readiness} |
| Parent ELM experiment | {Pinned campaign/configuration reference; sites, members, years} |
| Training source | {Repository URL, branch label and exact commit; frozen diff if applicable} |
| Inference source / environment | {Same as training, or separately validated revision; environment reference} |
| Earlier baseline / related results | {Prior release and comparison record, if applicable} |

## Scientific summary

**Question or hypothesis:** {What capability was developed or evaluated?}

**Method:** {Training design, model stages and evaluation in a few sentences.}

**Main result:** {What the numerical evidence supports, including a key limitation.}

**Conclusion and use:** {What this release is suitable for; what remains unestablished.}

## Training data and model definition

Describe the parent ELM parameter design, member population, site/year coverage, filtering, spinup/terminal-state interpretation and native/EFC configuration. Identify the data snapshot and split identities, including member synchronization across sites/stages, training population, protected final test and repeated development-validation splits.

| Stage | Inputs and transformations | Outputs, units and resolution | Upstream assumptions |
| --- | --- | --- | --- |
| {Spinup/terminal stocks, if present} | {Parameters, forcing, texture, etc.} | {C and N separately; depth and time meaning} | {Initialization/adjustment assumptions} |
| {GPP, if present} | {Feature names/groups, history windows} | {GPP; physical units; hourly/daily model resolution} | {ELM-provided or predicted stocks} |
| {SR, if present} | {Feature names/groups, history windows} | {SR; physical units; hourly/daily model resolution} | {ELM-provided or predicted GPP/stocks} |

Label stage-specific and end-to-end chained evaluations separately. Describe supported parameter/environmental ranges, positivity or gating rules and relevant extrapolation limits. For an EFC release, state whether EFC is the fixed training treatment rather than a varying input; identify the actual adjustment period and avoid claiming equilibrium without evidence.

## Numerical evidence

The reference is the **parent ELM output**. These scores assess surrogate agreement with ELM; observational validity belongs to the corresponding experiment/calibration records. Primary scores use physical units/scales and evaluate C, N, GPP and SR separately. Retain log-scale stock metrics or bias/MAE as clearly labelled supplementary evidence when useful.

### 1. Full training and final-testing metrics

Retain the complete readable table, with training and protected final-test rows separate. GPP/SR require hourly and daily evidence where applicable; terminal C and N are evaluated across members. Identify an unavailable output/resolution and the reason.

| Split / evaluation mode | Site | Output / resolution / units | Valid samples | Predictive R² | RMSE | d_r | KGE (2009) | Pearson r |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| {Training or final test; stage-specific or chained} | {Site} | {Output, scale, resolution, units} | {n} | {value} | {value} | {value} | {value} | {value} |

**Population and matching:** {Split/member IDs; calendar and clock convention; dates; masks; missing-value and daily-aggregation handling.}

For headline GPP/SR scores, pool matched member–time pairs **within each site, output and resolution**, separately for training and final testing, before climatological averaging. Do not substitute the mean/median of member scores. Member-level diagnostics may supplement them. Record coverage because members with more valid pairs contribute more samples.

### 2. Robustness-test metrics

Use the same five metrics and output/resolution coverage, computed within each repetition's **held-out development-validation population**. Preserve repeat-level rows and split identity. This is separate from the protected final test; a member is not a robustness repetition.

| Site | Output / resolution / units | Repeat count | Metric | Median | IQR | Unavailable repeats / reason |
| --- | --- | ---: | --- | ---: | --- | --- |
| {Site} | {Output} | {n} | {One accepted metric} | {value} | {Q25–Q75} | {count and reason, or none} |

**Repeat-level numerical evidence:** {Local table/data reference, with sample counts and evaluation identities.}

**Interpretation:** {Variation, training–test gap, weak sites/outputs and relevant limitations. Distinguish split robustness from observational, model-structural or posterior uncertainty.}

### Metric definitions

Use the [shared five-metric definitions](README.md#metric-definitions), with `y=parent ELM reference` and `p=surrogate prediction`, and the populations specified above. The refined Willmott version is **d_r (2011 online)**; KGE uses the **2009 standard-deviation-ratio form**. Preserve valid negative values and report undefined scores as N/A with a reason. Identify standardized recalculations explicitly; historical scores retain their original definitions. These conventions do not add a pass/fail threshold.

## Figures

Keep figures readable and captions explicit about population, units, aggregation and uncertainty. Numerical tables retain exact values even when a figure uses sampling or binning.

| Group | Required scientific contents | Population / interpretation |
| --- | --- | --- |
| Prediction versus ELM | Paired accuracy for terminal C/N and hourly/daily GPP/SR; GPP/SR seasonal diurnal cycles and daily day-of-year cycles | **Final testing only**; distinguish stage-specific/chained inputs |
| GPP–SR joint contours | ELM and surrogate joint distributions, GPP and SR axes, per site, hourly/daily where applicable | **Final testing only**; document common bins and density/count meaning |
| Robustness box plots | Distributions of the accepted metrics across repeated development splits | Held-out validation scores; preserve repeat identities |

For cycles, first average each final-test member's matched values, then show the **median and IQR (25th–75th percentiles) across member cycles**, separately for ELM and surrogate and by site. The diurnal figures use 24-hour DJF/MAM/JJA/SON cycles. The annual figures use daily means averaged by day of year across matched years. State time/calendar, leap-day and coverage handling; do not silently pool all dates/members before percentiles. Additional figures are optional when they explain a finding or limitation.

**Figure links and findings:** {List actual figures with a short scientific interpretation of each group.}

## Compact supporting data and reproduction

Retain the smallest coherent package that supports the agreed figures and reuse; these rows describe content, not mandatory separate files.

| Content | Location and interpretation |
| --- | --- |
| Full training/test tables and repeat-level robustness scores | {Readable table(s), sample/repeat identities and definitions} |
| Per-member final-test annual and seasonal-diurnal ELM/surrogate cycles | {Array/table location, dimensions, units and calendar} |
| Member-level C/N reference/prediction pairs and declared flux-metric statistics | {Location, populations and metric coverage} |
| Flux display pairs or density grids; GPP–SR grids and bin edges | {Location; display sampling/binning and limits} |
| Versioned plotting/evaluation code and invocation | {Pinned code reference plus a minimal runnable example} |

Explain reuse limits: cycle means do not recover individual dates; fixed grids cannot support arbitrary regrouping; sufficient statistics reproduce only their declared metrics/populations. New analyses may need focused HPC exports. Do not substitute display samples for full evaluation populations.

## Obtain and use the trained artifact

| Item | Reference |
| --- | --- |
| Authoritative artifact | {HPC system and absolute path; release identity; last availability check or “not checked”} |
| Size | {Model files and full bundle separately, if measured} |
| Loader / environment / required inputs | {Compatible code and dependency references; input ordering/units/schema} |
| Minimal inference example | {Versioned small script/command accepting explicit repository and data paths} |

Artifacts stay on HPC until the surrogate repository is ready. Reference the exact training commit and branch; include a validated inference revision only if different. Preserve any executed-source diff. Do not bundle the entire elm-olmt repository or move these artifacts into its release assets.

## Limitations, conclusion and revision note

{State supported uses, important failure modes, unknown provenance/availability and the next scientifically useful evaluation. Avoid claiming all source evidence was inspected when only committed reports were available.}

{If revised: identify the earlier baseline, what data/model/analysis or scientific interpretation changed, and the effect on conclusions. Presentation edits preserving scientific meaning can update this record through Git history. A scientific revision may remain within the same entry; it does not require duplicate datasets or a new directory.}
