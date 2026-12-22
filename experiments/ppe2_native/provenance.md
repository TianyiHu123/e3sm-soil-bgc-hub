# Publication r1 provenance and reproduction

**Historical r1 recipe.** Current r2 definitions and provenance are in [methods.md](methods.md) and [provenance_r2.json](provenance_r2.json). The original shared comparison files now live in [the sibling r1 archive](../ppe2_comparison/r1/README.md), with unchanged bytes and updated current file manifests. Historical source/output paths in r1 JSON intentionally describe the pinned r1 revision.

The ordinary shared campaign provenance is [provenance.json](provenance.json), with [execution identities/configurations](provenance/execution_identity.json) and per-site `data/<SITE>/extraction.json`. The EFC entry links the same provenance instead of duplicating it. Original top-five analysis remains at campaign commit `91a54a9fa7423bb7753602b31bbcace4aba9b6a2`, branch `feature/efc-lignin`. The complete ranking CSV/JSON bytes and original selected-pair/provenance records are retained. CSV files preserve their CRLF line endings; the experiment-area Git attributes prevent normalization and recognize those endings during whitespace checks. This is a new reporting analysis of those existing runs, without changing the selection or overwriting earlier products.

## Exact scripts and environment

Perlmutter publication workspace:

```text
/pscratch/sd/t/tianyihu/E3SM_out/SOIL_project/NEON_ppe2_vertc/publication/ppe2_native_efc_four_site_r1/
```

Its `scripts/` directory retains exact executed copies of `extract_r1.py`, `extract_r1.slurm`, `metadata_r1.py`, `efc_input_r1.py`, `render_r1.py`, `render_r1.slurm`, amended `render_r1b.py`/`render_r1b.slurm` and `finalize_r1.py`, plus original campaign helper copies under `baseline_91a54a9/`. Absolute paths, full content SHA-256 and sizes are in `provenance.json`. These scripts **require HPC access**; they are not included as hub source code. Reusable ELM/OLMT/EFC sources remain with their owning repositories.

The interpreter is `/global/common/software/m4803/conda/envs/OLMT_pm_TianyiPY311/bin/python`; Python and NumPy/netCDF4/Matplotlib/SciPy versions and platform are recorded in `provenance/execution_identity.json`. Direct invocation by absolute interpreter path needs no new module/environment activation. Numerical-library thread counts are one (`OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `MKL_NUM_THREADS`, `NUMEXPR_NUM_THREADS`). Extraction uses at most four independent worker processes; rendering is one process. No model, surrogate, inference, refit or MCMC is invoked.

`extract_r1.py` imports only the existing campaign ranking reader, pinned to `91a54a9` and verified against that Git blob; it never calls the ranking/selection procedure. The extraction independently adds reporting metrics and exports the existing daily products and masks. Raw reading and annual stock integration follow the corresponding original plotting script. The active prescribed-EFC diagnostic is an explicitly new descriptor. Exact helper copies and hashes preserve these dependencies; there is no dependence on an unpinned current OLMT implementation for numerical extraction.

## Commands and outputs

Under the workspace above, the executed commands use the absolute interpreter/script paths recorded in JSON. The essential sequence is:

```bash
python scripts/metadata_r1.py
python scripts/efc_input_r1.py
sbatch scripts/extract_r1.slurm
sbatch --qos=debug --time=00:05:00 scripts/render_r1b.slurm
python scripts/finalize_r1.py
```

Here `python` denotes the exact absolute interpreter above. Metadata and prescribed-input extraction are small bounded file inspections/exports. The numerical extraction ran as job **63669624**, shared CPU QOS, one node, one task, requested four CPUs/16 GB/30 minutes. Slurm's shared-node memory policy may allocate more CPUs than requested. Compact verification/rendering is job **63672047**, debug CPU QOS, one node, a five-minute limit, and the same script requesting one numerical worker/4 GB. The earlier shared request **63670120** was canceled while still pending after about fifteen minutes; it did not execute. The replacement changes scheduler allocation only, with identical script/input bytes. Initial debug renderer **63671837** stopped at its selected-row verifier: OSBS EFC rank-5 g00210 has constant GPP, making Pearson r/KGE correctly undefined, but that assertion lacked equality handling for two NaNs. The preserved amended script changes this comparison only; no numbers, formulas, masks or selections change. The successful renderer retains the N/A reasons. Actual accounting is in `provenance/accounting.txt`. The programs launch Python directly inside their allocation; the extraction parent starts its bounded workers. Logs stay in the HPC workspace.

Workspace `data/` holds the extracted family/site files. `package/experiments/` holds generated tables, figures and provenance for the hub. Descriptive README/method/provenance text is maintained in the hub. The final compact copy contains the principal arrays, all member metrics and original rankings, rather than raw run files. `provenance.json` identifies numerical outputs; `files.sha256` covers the final retained campaign files except that inventory itself.

## Input identities and verification scope

Each extraction JSON records exact source paths and file identities for compact GPP/SR, terminal stock products, observation files, parameter matrix, original rankings and selected raw histories. The compact GPP/SR files, annual h0 files and small source products have full byte SHA-256. Selected raw h1 histories are identified by absolute path, size and a **decoded numerical payload SHA-256** over the consumed float64 variables, field names/shapes and complete bounds, in declared order. This is not mislabelled as a byte checksum of the entire raw NetCDF. It avoids reading unrelated raw fields solely for archival hashing; original raw histories remain on Perlmutter. The checksum algorithm is preserved in the exact script.

Accepted EFC root/site validation, CN and inventory checksums were compared with actual files. Each site's selected execution JSON preserves original 1-based `sample_row`, member ID, final terminal restart, historical directory and all 37 product identities/coverage; it also binds consumed prescribed forcing to the member. Full EFC forcing/parameter/source authority remains in the production manifests. Selected parameter files and direct terminal restart stock integrals were checked independently for all 40 selected records. Native member sets and dated terminal restart existence were checked without a new exhaustive archive audit.

[Verification](verification.json) records independent compact-array metric checks, annual totals, C/N ratios and original joint C/N scores, exact original process-bin counts, physical grid/sign checks and eligible observation source-hour membership. The original native and EFC compact layouts remain distinct. All daily scores use complete matched hours; model totals use physical coverage separately from observation-fit masks. Figures were rendered from compact values; representative main figures were visually inspected. No historical ranking, calibration evaluation or surrogate release was regenerated.

The original native OLMT execution revision remains unavailable; its current clean `pmcpu` checkout is a reference only. Native executed configs, SourceMods, actual model tags and input identities remain explicit. EFC execution binds its model revision and separate OLMT preparation revision. This publication does not improve that historical provenance by inference.
