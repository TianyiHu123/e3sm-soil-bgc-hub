# Starting and coordinating chats

Continue a focused chat while its objective remains coherent through routine iterations, new results or document revisions. Start a dedicated chat for a substantially different question/work phase, or a fresh continuation when accumulated assumptions and versions make the existing discussion difficult to navigate. Renew the coordination chat on the same basis; a release or iteration does not automatically require a new chat.

Read [OVERVIEW.md](OVERVIEW.md), the relevant area and result records, and the owning repository's current technical context when applicable. The opening message supplies the immediate task, exact inputs and recent context not yet recorded there. Replace the bracketed fields below; omit optional fields that add no useful context. Use the current shared hub records for coordination; consult the [organization checkpoint](https://chatgpt.com/library?file_id=libfile_e92f1e7aea488191a28b136f230e04bd&account_id=personal) when the earlier design rationale is needed.

## General starting prompt

```text
We are continuing the E3SM Soil BGC development project.

Please start with:
1. Project hub overview: [HUB_OVERVIEW_URL]
2. Relevant experiment, release or document README: [TOPIC_README_URL]

Task for this chat: [QUESTION_OR_TASK]
Desired output: [REPORT, FIGURE, DOCUMENT_REVISION, IMPLEMENTATION, OR_OTHER_DELIVERABLE]

Technical context, when relevant:
- Component repositories and working branches: [REPOSITORIES_AND_BRANCHES]
- Current specification, task record or development handoff: [LINKS]
- Released baseline or inspected source revision: [RELEASE_OR_COMMIT]
- Shared interfaces and dependencies on other workstreams: [LINKS_OR_BRIEF_NOTE]

Additional inputs for this task, when needed:
[UPLOADED_FILES_OR_LINKS_AND_THEIR_PURPOSE]

Additional context not yet recorded in the shared sources:
[RECENT_DECISION, UNRESOLVED_QUESTION, OR_UNPUBLISHED_WORK_TO_RESUME]

Use the hub for shared project direction and retained scientific context.
Use the relevant repositories for current implementation and development
records. Read the linked material needed for this task, distinguishing
released baselines from active development and unpublished work.

Keep this chat focused on its assigned task. Multiple topic chats may
contribute to the same repository. When a proposed change affects another
workstream, identify the shared interface, its decision source and the
lead for that change. Bring unresolved shared choices to the coordination
chat while continuing independent work.

Use the topic README to identify the relevant results and document versions.
Several parallel document versions may be relevant. Identify the source/version
used for important evidence, and distinguish supported findings from interpretation.

Keep routine iteration evidence with the owning development effort. When
preparing a retained hub update, include the affected overview edits,
reread the entire overview, and follow the agreed publication route.

Proceed with the available evidence. If a necessary file or decision is
missing, identify the specific gap and ask only what is needed to resolve it.
Write results in readable prose and labelled tables with units, supported
by clear evidence links.
```

## Coordination-chat opening note

Use this note when starting or resuming the overall coordination role. The same role can continue in a fresh chat using the current records; it does not depend on preserving one indefinitely long conversation.

```text
This is the coordination chat for the E3SM Soil BGC development project.

Start with:
1. Project hub overview: [HUB_OVERVIEW_URL]
2. Relevant workstream records, specifications or decision references: [LINKS]

The hub is published at:
https://github.com/TianyiHu123/e3sm-soil-bgc-hub/tree/main
Use its current shared records for coordination; PROJECT_ORGANIZATION.md
remains the supporting design checkpoint.

Current coordination question: [QUESTION_OR_REVIEW_FOCUS]
Affected workstreams and recent context: [OPTIONAL_NOTE]

Use this chat to review project priorities, scientific progress, repository
responsibilities, and dependencies between workstreams such as EFC
orchestration, surrogate extraction and performance improvement.

Each topic chat manages its scoped work and maintains detailed technical
records in the relevant repositories. Multiple topics may contribute to the
same repository. For a shared interface change, identify one lead and obtain
the affected topic's requirements or review. Routine work can continue
within its topic chat.

Read the relevant source records before making consequential recommendations.
Distinguish released scientific baselines, active development, proposed
decisions and unpublished work. Identify inaccessible or unverified
information explicitly.

Record consequential technical decisions at their owning source. Use brief,
clearly labelled dependency notes in the hub overview when other workstreams
need that information before a release. Keep routine iteration logs and
development accounting with the owning effort.

Contributors prepare their retained hub entries and associated overview
changes. Review overall consistency here when a shared decision or meaningful
milestone warrants it. Update overview entries in place and reread the entire
overview after editing.

When a cleanup review is requested or useful after a substantial milestone,
consider candidates flagged by topic chats. Check known uses, unique
information and useful parallel revisions, then let Tianyi choose removals
from the active project collection. Deleting underlying saved files or HPC
evidence is a separate decision; keep uncertain cases available.

Follow the agreed publication routes: HPC agents commit locally for Tianyi
to push; ChatGPT may prepare retained outputs through a branch and PR for
Tianyi to merge. Keep the coordination role resumable from the written records.
```

## Worked example: EFC results for manuscript preparation

This example is for a future analysis chat once the relevant hub entry and evidence are available. It illustrates the task wording; it does not claim the analysis has already been completed or the necessary exports are already in the hub.

```text
We are continuing the E3SM Soil BGC development project, focusing on
interpretation of the existing four-site native and EFC PPE2 results.

Please start with:
1. Project hub overview: [HUB_OVERVIEW_URL]
2. Native PPE2 experiment entry: [NATIVE_PPE2_ENTRY_URL]
3. EFC PPE2 experiment entry: [EFC_PPE2_ENTRY_URL]

Task: Assess what the available evidence supports about changes in soil
carbon and soil respiration under the fixed LITR3+SOIL3 EFC treatment at
ABBY, JERC, OSBS and SOAP. Evaluate agreement with observations where
the linked data support a comparable evaluation.

Scope note: Focus on the existing four-site evidence. Expansion to nine
sites is planned. Use the documented initialization, comparison design
and member selection when interpreting results. Distinguish EFC treatment
comparisons from surrogate accuracy against the parent ELM.

Please produce one readable scientific analysis with the question,
methods, results, interpretation and limitations. Include a site-level
table with units and comparison definitions, explanations of the key
figures, and a short set of findings suitable for manuscript drafting.
Link important claims to their numerical evidence.

Use the shared compact data and the linked analysis code or instructions
to reproduce the main reported tables and figures where available.
Identify any exact additional data subset needed to resolve a material
gap, including variables, sites and time resolution. HPC paths identify
stored products; their presence alone does not mean the data are
available in this chat.
```

## Adapting the prompt for parallel coauthor revisions

Use the manuscript folder's README as the topic link and identify the returned copies to compare. For example, replace the task/output lines in the general prompt with:

```text
Task: Compare the two coauthor revisions identified in the README as
[REVISION_A] and [REVISION_B], using their circulated base draft where
available. Prepare a readable table of shared suggestions, distinct
contributions and conflicting edits, followed by a proposed reconciliation.
Treat both returned copies as relevant inputs; the README explains their
relationship and neither is designated the single current manuscript.
```

These are starting prompts, not additional workflow requirements. The hub holds the durable context; the opening message supplies the immediate task and any context still missing from that record.

