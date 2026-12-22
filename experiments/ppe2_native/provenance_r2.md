# Publication r2 provenance and commands

The authoritative [ordinary campaign provenance](provenance_r2.json) records exact script paths/checksums, source identities, environment, commands, bounded Slurm jobs and output checksums. [Methods](methods.md) describe the scientific operators and compact arrays. These experiment-specific scripts require HPC access; they are not copied into the hub. Reusable model, OLMT, EFC and feature code stays with its owner.

The exact publication workspace on Perlmutter is:

```text
/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/publication/ppe2_native_efc_four_site_r2/
```

The recorded command sequence is shown below with script paths relative to that workspace. The dependency identifies the original extraction job; a repeat must use its own new job ID:

```bash
sbatch scripts/extract_r2.slurm
sbatch --dependency=afterok:63681181 scripts/preview_r2.slurm
sbatch scripts/preview_r2b.slurm
sbatch scripts/full_r2.slurm
/global/common/software/nersc/pe/conda-envs/26.11.0/python-3.13/nersc-python/bin/python scripts/order_selected_tables_r2.py
/global/common/software/nersc/pe/conda-envs/26.11.0/python-3.13/nersc-python/bin/python scripts/finalize_r2.py
```

Extraction finishes before preview/analysis; the full batch follows visual inspection. The scientific extraction/rendering Slurm scripts use `/global/common/software/m4803/conda/envs/OLMT_pm_TianyiPY311/bin/python` (Python 3.11), one thread per numerical library and bounded process pools (8 extraction readers, 16 rendering workers). All jobs use one CPU node under the Perlmutter profile, with limits and actual accounting in JSON. The first preview failed only at an annual-axis label call; its exact script version is preserved alongside the corrected and readability-refined versions. The extraction, corrected previews and complete render/package/numerical verification succeeded. The final table-ordering and package-finalization commands used the recorded NERSC Python 3.13 interpreter. The presentation-only ordering script displays the unchanged numerical rows by original rank 1–5 and then selected median; `table_order_revision.json` checks row identity. No ELM, refit, inference, normalization or MCMC is invoked.

Workspace `publication_provenance.json` retains the complete ordinary provenance; `preflight.json` records byte-identity checks and owner states. `executed_63681181.json` and `executed_full_scripts.json` bind executed scientific-script revisions; earlier preview scripts are retained. `preview_visual_review.json`, `process_verification.json`, `verification_r2.json` and `table_package.json` give visual, original-bin, numerical/inventory and table checks. The current scripts and content hashes are also accessible as records in this family's JSON. The r1 script directory is preserved unchanged.

Compact input and h0 files have full byte SHA-256. Selected raw h1 files instead have explicitly labelled decoded-consumed-payload hashes; no whole-file byte identity is claimed for those hashes. Native final-hour inputs are actual raw rollover files for every original member. Source manifests identify all consumed paths and time bounds. Main arrays and tables are accessible under `data/r2/<SITE>/`; full member-by-hour matrices stay in the HPC `cache/`.

Current hub `files.sha256` covers the final family files, excluding itself. Output checksums in `provenance_r2.json` bind the generated scientific package; the unchanged r1 numerical files and selection remain under `data/<SITE>/`. Exact r1 availability is hub commit `fc1366ab3a839f3d5b27cc96fa04d7d45d3aecbf`; r2 is published at [46c3384](https://github.com/TianyiHu123/e3sm-soil-bgc-hub/commit/46c3384b6aeff91ff4e209820e5c66ca3f23ccd5) and passed the [December 22 coordination publication review](../README.md#publication-review). The original r2 publication snapshot remains at that commit; current documentation identities are reflected in provenance and the file manifest.
