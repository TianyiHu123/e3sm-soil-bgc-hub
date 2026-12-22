# PPE2 publication r2: definitions and compact evidence

**Revision:** r2 expands the retained r1 analysis at hub commit `fc1366ab3a839f3d5b27cc96fa04d7d45d3aecbf`. Existing model runs, observation values, joint top-five selection, physical vectors and original daily metric definitions remain unchanged. Added hourly evaluation, complete member/year annual products and the full process inventory are separately identified; r1 remains available at its exact Git and HPC script revisions.

## Observation matching and time

Authority: [calibration observation release_0003](../../observations/calibration_releases/README.md). The hub and Perlmutter release trees match byte-for-byte; the release manifest SHA-256 is `599b3151e07e8904d3dcdeed698be559186011d97d005772b2f7e5f979474f60`. Daily GPP uses `GPP_gated` with `GPP_eligible`; daily SR uses `SR` with `SR_eligible`. Hourly evaluation uses the corresponding released `GPP_valid` / `SR_valid` masks and finite values. It does not impose the full-day eligibility rule on otherwise valid released hours. Both model families use the same output-specific samples.

Physical evaluation is January 1, 2019 through January 1, 2025 exclusive: 2,190 days / 52,560 hours on the noleap calendar. Released canonical coordinates are hours/days since 2018-01-01. Exact daily source-hour membership is checked against the released hourly coordinates. Source Unix-nanosecond timestamps, reconstruction/QC and uncertainty fields remain unchanged in the linked full release. Canonical physical hour 0–23 is the plotting clock; no local-solar or civil-time reinterpretation is introduced. Gregorian leap days are excluded as released.

| Site | Daily GPP / SR n | Hourly GPP / SR n | Stock depth (m) |
| --- | ---: | ---: | ---: |
| ABBY | 329 / 1083 | 17186 / 26264 | 2.00 |
| JERC | 448 / 1715 | 21443 / 43126 | 2.00 |
| OSBS | 414 / 952 | 18541 / 26051 | 2.00 |
| SOAP | 183 / 1068 | 20276 / 26191 | 2.13 |

The full native compact files include a leading rollover interval and omit the final physical 2024 hour. Their actual bounds select indices one later than nominal labels; EFC compact files already contain the complete physical grid. r2 checks every member’s bounds, uses the compatible compact data and reads the actual final native hour from each member’s existing 2025 rollover h1 file. This extends r1’s full-ensemble trajectory coverage without filling a missing value or rerunning ELM. No eligible r1 daily date changes. Selected raw histories independently verify the matching. Transfer pickles retain their different legacy nominal-taxis convention and are not used here.

Hourly model rates are converted from g C m−2 s−1 to g C m−2 day−1 by ×86,400; they remain hourly interval means. Daily amounts are the integral of all 24 hourly rates (×3,600 s), equivalently the mean of per-day rates. Neither modeled GPP nor RR is clipped or observation-gated. Observation eligibility controls evaluation, not annual model integration.

## Metrics, populations and cycles

Use the [five hub definitions](../../templates/README.md#metric-definitions): predictive R², RMSE, Pearson r, refined Willmott d_r and KGE (2009, standard-deviation ratio). Every metric uses its declared paired daily/hourly samples; climatological-bin scores do not replace them. Means, variances, cross-products and absolute-error sums are retained in `metric_statistics.csv` using stable centered sums. Constant observations/predictions and zero denominators are N/A with reasons; negative metrics are retained. MAE/bias remain supplementary.

Each site has 1,024 individual member scores per output/resolution, a separately evaluated pointwise full-ensemble median trajectory and a separately evaluated pointwise selected-five median trajectory. Five individual selected scores are identifiable by original rank/member. A median score, a score of a median trajectory and an average selected score are different quantities. IQR in family flux/stock figures is across members at the timestamp/year. These are in-sample benchmarks, not independent validation or converged optimized solutions.

Daily seasonal cycles use each variable’s eligible daily samples by noleap day of year. Diurnal cycles use released eligible hours by DJF/MAM/JJA/SON and canonical physical hour. Average within each member/bin first, then compute member Q25/Q50/Q75; selected cycles retain the five individual curves. Observation curves are means of those same eligible samples, without an invented ensemble IQR. Counts, all individual member-cycle means and observed means are retained. Empty bins remain NaN; no smoothing or climatological fill is introduced. These cycle medians are not cycles of the pointwise median trajectory.

Chronological hourly figures cover all 72 months: six years × four quarterly pages, each with three dated month rows and GPP/SR columns. All actual hourly values are plotted. They do not substitute diurnal cycles or daily data for hourly history. Daily chronology uses six year panels per output. Selected-member colours identify original ranks consistently.

## Annual stocks and fluxes

Annual historical h0 means have checked complete 365-day bounds. For each member/year, sum soil1–soil4 C/N concentrations in the first ten decomposition layers and integrate to 2.00 m (ABBY/JERC/OSBS) or 2.13 m (SOAP), preserving the original partial-layer operator. Litter and CWD are excluded from these soil stocks. Node depths `z` come from that actual h0 file; first thickness `(z[0]+z[1])/2`, interior thickness `(z[j+1]−z[j−1])/2`, and midpoint interfaces define the whole/partial layer weights. Full-profile soil integrals are checked against TOTSOMC/N under the inherited 5% reconstruction tolerance; actual deviations are retained.

Stocks have units g C m−2 / g N m−2. Compute C:N from each member/year C and N before summarizing across members; a zero N denominator is explicitly undefined. Annual stock means and terminal 0201 native / 0251 EFC selection stocks are distinct. The released soil observation is a fixed reference, not a newly measured stock in every year. Source soil-method and historical-vintage limitations remain. Native calibration’s fixed depth fractions and combined surrogate/depth likelihood terms are not substituted for these raw-model integrals.

Annual NEE/GPP/SR/HR/RR totals use every member’s annual h0 interval mean rate times its exact 31,536,000 s physical-year duration, before member quantiles. This is integration of the complete recorded annual mean, not integration of a median trajectory. h0 provides compatible direct whole-column HR and RR: HR is checked against CWDC_HR, LITR1_HR, LITR2_HR, LITR3_HR, SOIL1_HR, SOIL2_HR, SOIL3_HR and SOIL4_HR; direct RR is checked against SR−HR at the source interval before annual population aggregation. All-member GPP/SR hourly integrals and all five fluxes of the 40 selected records independently verify the annual h0 totals. Small float32-output differences are quantified, rather than silently replacing r1’s selected hourly-integral baseline.

For selected hourly/process output, aggregate HR is absent from h1, so reconstruct the same eight components at every hour, then derive RR=SR−HR at the matched hour before daily averaging/integration or any quantiles. All components, units, intervals and whole-column basis are checked; no missing pool is replaced. Negative residuals are retained and diagnosed. Positive GPP denotes assimilation; NEE is positive toward atmosphere (ER−GPP); SR/HR/RR are release rates. These five totals do not establish a closed carbon budget.

Annual totals are independent of observation-fit masks. Observed GPP/SR totals appear only for an actually complete 8,760-eligible-hour noleap year; otherwise no annual observed total is supplied. No partial observation window is extrapolated or relabelled as a full year. Annual coverage is retained in the comparison’s observation-coverage table.

## Selection, uncertainty and separate comparison

Original per-site/family membership/ranks are frozen. Selection sums 1-based ordinal ranks of daily 2019–2024 GPP RMSE, SR RMSE and the joint log-stock quadratic `rᵀΣ_obs⁻¹r`, with `r=log(observed C,N)−log(terminal depth-matched C,N)` and observation-only covariance at assumed CV 0.30. Ties use GPP RMSE, SR RMSE, C/N score, member ID. CV 0.30 is an assumption, not measured precision. Original complete rankings, component scores/ranks, member/vector identities and terminal stocks remain under `data/<SITE>/` and [selection.md](selection.md). `sample_row` is 1-based; array row is `sample_row−1`. No additional metric reranks candidates.

Released observation sigmas remain available: daily sigma is `sqrt(mean(hourly_sigma²))`, not a standard error. SOAP DT-only GPP uncertainty remains heuristic. Native surrogate error, bias and depth covariance are not observational error and are not assigned to EFC. No new likelihood, EFC inference/normalization, refit, MCMC or independent-data claim is made.

The [sibling comparison](../ppe2_comparison/README.md) retains all five independently selected native/EFC rank pairs, all ten predictor layers, the five original predictors and twelve whole-column responses. Its separate methods identify exact rolling-feature implementation, shared bins, model-conditioned observation x, minimum counts and day-bin IQR. Prescribed EFC is not substituted for a predictor. Rank pairing combines parameter, formulation and adjustment-state differences; it does not isolate structure.

## Compact numerical schema

Each `data/r2/<SITE>/` contains:

- `observations.npz`: physical hour/day coordinates, aligned daily/hourly values, masks, sigmas, released source-day/hour membership and noleap DOY. Full unmodified source observations remain in the linked release.
- `flux.npz`: `daily_<GPP/SR>_full_quantiles` (3,2190), `hourly_*_full_quantiles` (3,52560), selected arrays (time,5), selected quantiles, original selected IDs and vectors. Quantile order Q25/Q50/Q75.
- `metrics.csv` and `metric_statistics.csv`: every member/output/resolution, both median trajectories, valid counts, units, supplementary errors, N/A reasons and centered check statistics.
- `cycles.npz`: daily member cycles (365,1024), seasonal-diurnal member cycles (96,1024; season-major, hour 0–23), observed bin means/counts and selected IDs. These support the exact member-first summaries.
- `annual.npz`: stocks (1024,6,3: C/N/C:N), flux totals (1024,6,5: NEE/GPP/SR/HR/RR), eight HR-pool annual totals, year/member axes and depth grid/partial weights; `annual_members.csv` is readable member/year backing.
- `selected_process.npz`: predictors (5 ranks,5 predictors,2190 days,10 layers), daily responses (5,2190,13: SR/GPP/HR/RR/eight HR pools/NEE), 2018 warm-up H2OSOI/TSOI and selected hourly HR/RR/NEE/eight pool rates. Family `flux.npz` supplies matching selected hourly GPP/SR. State temperature is K in warm-up, °C in the TSOI predictor; water is volume fraction.
- `source_inputs.jsonl.gz` and `verification.json`: exact input identities, coverage, r1 consistency, precision and RR diagnostics. Compact-source/h0 inputs have byte SHA-256; selected h1 has explicitly labelled decoded-consumed-payload SHA-256, not a whole-file byte hash.

These files support the principal tables/figures without raw HPC histories. Full member-by-hour matrices remain only in the identified Perlmutter publication cache; arbitrary new all-member temporal masks need that cache or focused source access. Exact scripts require HPC access; [provenance](provenance_r2.json) pins paths, checksums, environment and commands.
