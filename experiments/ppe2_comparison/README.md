# Native–fixed-EFC PPE2 comparison — complete r2

**Question:** How do the original independently selected joint performers and the complete PPE populations differ in process relationships, annual depth-matched stocks and annual carbon fluxes?

**Status:** Published r2 on `main` at [46c3384](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/commit/46c3384b6aeff91ff4e209820e5c66ca3f23ccd5); the [December 22 coordination publication review](../README.md#publication-review) passed. Scientific preparation and verification used the existing Perlmutter outputs. Tianyi controls subsequent HPC pushes and PR merges. [Native](../ppe2_native/README.md) and [fixed-EFC](../ppe2_efc_l3s3/README.md) have independently usable model-specific packages. The published [r1 baseline](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/tree/fc1366ab3a839f3d5b27cc96fa04d7d45d3aecbf/experiments) and [moved r1 comparisons](r1/README.md) remain identifiable.

## Best-performance evidence

[Daily/hourly physical score table](best_performance.md) retains all original selections. The r1 daily trade-off persists: EFC top-five mean GPP RMSE is higher at all four sites, while mean SR RMSE is lower at JERC/OSBS/SOAP and higher at ABBY. Absolute poor fits remain; rank sums are not physical effect sizes. Additional metrics and resolutions do not rerank members. Selection and evaluation use the same release_0003 observations.

## Complete five-rank process comparison

**2,800 figures:** four sites × five original rank pairs × five original predictors × (twelve full-period responses + GPP/SR observation-day responses) × two predictor-layer groups. Each compact 2×3 figure contains layers 1–5 or 6–10 plus shared legend/annotation. No rank, predictor, response or active layer is replaced by a representative subset.

| Site | Rank 1 | Rank 2 | Rank 3 | Rank 4 | Rank 5 |
| --- | --- | --- | --- | --- | --- |
| ABBY | [Pair 1](process/ABBY/rank_01/README.md) | [Pair 2](process/ABBY/rank_02/README.md) | [Pair 3](process/ABBY/rank_03/README.md) | [Pair 4](process/ABBY/rank_04/README.md) | [Pair 5](process/ABBY/rank_05/README.md) |
| JERC | [Pair 1](process/JERC/rank_01/README.md) | [Pair 2](process/JERC/rank_02/README.md) | [Pair 3](process/JERC/rank_03/README.md) | [Pair 4](process/JERC/rank_04/README.md) | [Pair 5](process/JERC/rank_05/README.md) |
| OSBS | [Pair 1](process/OSBS/rank_01/README.md) | [Pair 2](process/OSBS/rank_02/README.md) | [Pair 3](process/OSBS/rank_03/README.md) | [Pair 4](process/OSBS/rank_04/README.md) | [Pair 5](process/OSBS/rank_05/README.md) |
| SOAP | [Pair 1](process/SOAP/rank_01/README.md) | [Pair 2](process/SOAP/rank_02/README.md) | [Pair 3](process/SOAP/rank_03/README.md) | [Pair 4](process/SOAP/rank_04/README.md) | [Pair 5](process/SOAP/rank_05/README.md) |

Predictors: H2OSOI, TSOI, SM_theta_res_Y_esm, SM_tau_Y_esm and A_Y_T. The three rolling annual quantities use each member’s own preceding 365 daily states, excluding the current day, with 2018 warm-up retained. The exact original `elm/features.py` SHA-256 is pinned in provenance; its scientific file is unchanged despite repository reorganization. Prescribed EFC is not a substitute axis.

Responses: whole-column SR, GPP, HR, RR and CWDC_HR, LITR1_HR, LITR2_HR, LITR3_HR, SOIL1_HR, SOIL2_HR, SOIL3_HR, SOIL4_HR. h1 HR is the complete eight-component sum; RR is matched hourly SR−HR before daily integration and quantiles. Predictor layers do not imply layer-resolved fluxes. Tiny negative RR residuals in OSBS EFC rank 5 are retained and documented in the family diagnostics.

Original shared Freedman–Diaconis bins (count clipped to 5–10, five bins for zero IQR) use the union of the two members’ predictor values, unchanged across full/observation-day modes. Upper endpoint joins the last bin. Minimum eight valid days; points/bars are median/Q25–Q75 **among days within a bin**. For GPP/SR observation-day figures, both models use released eligible daily observations, and observation x is the mean of the pair’s model-derived predictors on that day. The red curve is explicitly model-conditioned, not an observed predictor response. Counts/statistics are accessible in every pair’s `bins.npz`. All 16,000 overlapping original count curves reproduce exactly. This day-to-day spread is not the member IQR in family figures or formal sensitivity.

## Annual comparisons

| Site | Full-ensemble stocks | Rank-1 stocks / top-five IQR | Full-ensemble annual fluxes | Selected-five annual fluxes |
| --- | --- | --- | --- | --- |
| ABBY | [C/N/C:N](annual_stocks/ABBY_full_ensemble.png) | [Preserved layout](annual_stocks/ABBY_rank1_top5.png) | [NEE/GPP/SR/HR/RR](annual_flux/ABBY_full_ensemble.png) | [Individual + median/IQR](annual_flux/ABBY_selected_top5.png) |
| JERC | [C/N/C:N](annual_stocks/JERC_full_ensemble.png) | [Preserved layout](annual_stocks/JERC_rank1_top5.png) | [NEE/GPP/SR/HR/RR](annual_flux/JERC_full_ensemble.png) | [Individual + median/IQR](annual_flux/JERC_selected_top5.png) |
| OSBS | [C/N/C:N](annual_stocks/OSBS_full_ensemble.png) | [Preserved layout](annual_stocks/OSBS_rank1_top5.png) | [NEE/GPP/SR/HR/RR](annual_flux/OSBS_full_ensemble.png) | [Individual + median/IQR](annual_flux/OSBS_selected_top5.png) |
| SOAP | [C/N/C:N](annual_stocks/SOAP_full_ensemble.png) | [Preserved layout](annual_stocks/SOAP_rank1_top5.png) | [NEE/GPP/SR/HR/RR](annual_flux/SOAP_full_ensemble.png) | [Individual + median/IQR](annual_flux/SOAP_selected_top5.png) |

Annual stocks use all 1,024 member/year h0 integrals and the original soil1–soil4 partial-layer operator. Full-ensemble lines are member medians; the preserved selected comparison lines are explicitly rank 1 with top-five IQR, not selected medians. The family packages separately supply five selected annual curves plus their median/IQR. Released soil observations remain fixed references, not annual measurements.

Flux comparisons first integrate each member’s complete physical-year annual mean and then summarize the annual totals. Both full and selected populations are shown separately; selected totals remain individually identified. Annual h0 provides direct compatible HR/RR, checked against eight HR pools / SR−HR before member summaries. Selected hourly reconstruction verifies every requested flux. RR is never derived by subtracting ensemble medians or IQR endpoints. Units g C m−2 year−1; NEE is positive toward atmosphere. These five totals do not close a carbon budget.

Only complete 8,760-eligible-hour GPP/SR observation years receive a red annual marker. [Observed annual coverage](observed_annual_coverage.csv) records actual counts and leaves incomplete annual totals blank. No observation window is extrapolated, filled or silently treated as a complete year.

[Annual member-population summaries](annual_flux_summary.csv) · [Annual stock summaries](annual_stock_summary.csv) · [Annual median contrasts](annual_contrasts.csv). Native/EFC median contrasts compare independently summarized annual populations, not a pure structural effect. Authoritative member/year backing remains in each family’s `data/r2/<SITE>/annual.npz` and CSV.

## Interpretation and source limits

The original native parent is `NEON_ppe2_vertc`, not the separate 06c2 native extension. Fixed-EFC members branch at the original 0201 states, adjust for 50 years to 0251 and then start historical runs; input sequences remain fixed. Independently selected ranks may have different parameter vectors. Comparisons combine formulation, selection, prescribed forcing and state differences and do not demonstrate equilibrium or isolate EFC structure.

Original model source is c5c57db25b68d8bc87e28f1ff60e6e849939af67 with the recorded family SourceMods; EFC OLMT preparation is 448cc7f6be3cfc8a75319dd406f54c41f86acb36. The original native OLMT executed commit remains unavailable. Observation/model/source limitations, poor fits, assumed stock CV, SOAP DT-only uncertainty and the original calibration’s separate window/operator are preserved. No new ELM run, refit, EFC inference/normalization, member selection or MCMC was performed. EFC MCMC stays deferred to Session 1/2.

Preserve this complete in-sample benchmark for future actual optimized full ELM: compare against the matching family’s rank 1, top-five distribution, full ensemble and suitable controls under compatible observations, masks, forcing/state and stock operators, or identify a new comparison revision.

## Reproduction and compact process schema

`process/<SITE>/rank_XX/bins.npz` supplies edges `(5 predictors,10 layers,11 padded edges)`, `n_bins`, quantiles `(12 responses,5 predictors,2 modes,3 datasets,10 layers,3 quantiles,10 bins)` and counts with the quantile axis omitted. Dataset order native/EFC/observed; mode order full/observed; quantiles Q25/Q50/Q75. Unused modes/datasets/padding are NaN/zero. Constant pooled predictors, if any, are explicitly annotated rather than replaced. Predictor/response/member identity arrays are included. The complete selected daily/hourly inputs, 2018 warm-up and all-layer predictors remain in the two family packages for independent recomputation.

**Scripts require HPC access:** `/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/publication/ppe2_native_efc_four_site_r2/scripts/`. [Provenance](provenance_r2.json) pins source/script identities, environment and commands. [Verification](verification_r2.json) checks complete inventory and independent metric/bin/annual/RR reconstruction. Figures and compact backing are in the hub; raw histories, cases, restarts and full hourly matrices stay on Perlmutter.
