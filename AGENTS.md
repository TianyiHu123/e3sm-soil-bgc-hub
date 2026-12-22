# Maintaining the project hub

## Begin with the relevant records

Read [OVERVIEW.md](OVERVIEW.md), the relevant area README and the individual records needed for the task. For code or HPC work, also read the owning repository's current instructions and handoff. This file governs hub maintenance; detailed development and HPC procedures stay with their owners.

## What belongs here

Retain released development stages, scientific experiment results, useful calibration checkpoints, observation products, and selected writing or analyses with continuing value. A completed stage can provide a reusable baseline before the ultimate model is finished. A useful negative finding or abandoned approach can be retained when supported by evidence and relevant to the scientific or methodological direction.

Routine iterations, raw execution logs, accounting and development handoffs stay with the owning effort. Large artifacts, chains, raw archives and active case/build/run directories remain on HPC. Record precise source identities and locations; keep compact data sufficient for the reported main figures and tables accessible with the result. An HPC path alone does not make a file accessible to ChatGPT.

Use the [reporting templates](templates/README.md). Adapt existing adequate reports instead of creating duplicates. Explain the question, method, numerical evidence, interpretation and limitations in readable prose and tables with units. Keep detailed hashes or machine metadata out of the main narrative; link necessary technical records.

## Update one coherent record

Update the result's area index and any affected overview entries alongside the contribution. Read the entire overview afterward and reconcile statuses, findings, open questions and next actions. Preserve dates for evidence not freshly verified. Distinguish files present in the hub, externally stored material, and planned additions. No separate review report or registry is required.

For model, workflow, surrogate and calibration source code, record the owning repository, branch and exact relevant commit, including a separate inference/analysis revision when different. Keep that code in its owning repository; include only useful configuration snapshots or small usage examples. Link related observation, surrogate, calibration and experiment identities explicitly.

Experiment-specific publication scripts may remain in an identified publication folder under the model-experiment output directory on HPC. They do not require a separate repository or copies in the hub. Preserve the exact scripts used, and record their machine and absolute paths, content checksums, environment, commands, and input/output identities in the campaign's existing provenance record. Preserve earlier script versions when later changes affect a retained result. State that these scripts require HPC access; keep the main figures, tables and compact supporting data accessible in the hub. This allowance does not relocate reusable model or workflow code.

## Revisions

| Change | Treatment |
| --- | --- |
| Wording or presentation that preserves scientific content and meaning | Edit the existing record; use Git history |
| Data, model, method, selection, numerical result or scientific meaning changes | Identify the scientific revision and link the preceding baseline, with a short explanation of what changed |
| Useful simultaneous manuscript/coauthor versions | Keep separate named files and describe their relationship in the document README; a single current version is optional |

A scientific revision can stay in the same study/campaign entry. A new directory, full report or duplicate dataset is not automatically needed. Correcting a unit, uncertainty label or interpretation can be substantive even when only a figure or text changes. A new observation evaluation can revise the analysis without changing the identity of the model run. Preserve a four-site result when extending its campaign to nine sites, identifying reused and rerun simulations.

Use an unambiguous human-readable identity and the source revision; no universal version-number scheme is required. Do not silently overwrite a scientific baseline or alter historical metric definitions. Do not automatically combine or discard parallel coauthor drafts.

## Synchronization and delivery

Sequential hub updates are the default; Puma and Perlmutter may prepare independently. Before an update's first local commit, fetch the shared branch and synchronize HEAD to its current tip while preserving local work. Fetch again immediately before that first commit; integrate any newly published changes and review the combined content. The actual shared branch is set by the repository, not assumed to be `main`.

If unpublished local commits already exist, preserve them: HEAD is then legitimately ahead of the published branch. Integrate the latest fetched history with the intended local changes on top. Rebase is suitable for clearly owned unpublished work; use a merge when preserving history is appropriate. Preserve unrelated staged/unstaged changes and other contributors' work. A separate branch or worktree is useful for overlapping tasks, not compulsory for routine updates.

Agents resolve mechanical conflicts and evidence-supported inconsistencies. Raise only a genuine unresolved scientific or ownership choice. Reread the entire overview and affected records after integration. If the remote advances again, integrate and review again; do not force-push the shared branch to bypass a rejection.

- HPC agents prepare and commit locally. **Tianyi owns the push.** The completion message identifies clone, branch/commit, content and any remaining issue.
- ChatGPT can supply downloadable changes, or prepare an authorized branch and PR when repository access is available. **Tianyi controls the merge.** Direct default-branch publication is not delegated.
- A local commit, an unmerged PR and a published shared-branch result are distinct availability states. Describe the state that actually exists.

## Concurrent chats and working files

Topic chats use both the hub's scientific context and the relevant repositories' technical state. Identify one lead and a shared decision reference when a change affects another topic. The coordination chat manages priorities and dependencies; independent work continues without waiting for routine approval. Short pre-release dependency notes may enter the overview if their proposed/agreed/implemented status is explicit.

Use [STARTING_CHATS.md](STARTING_CHATS.md) for continuity. Keep active inputs, useful references and parallel drafts available in ChatGPT; intermediate files need not be published here. Flag cleanup candidates with reasons when useful, and let Tianyi choose removals. Deleting saved files or HPC evidence requires its own explicit decision.
