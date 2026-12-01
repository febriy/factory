---
name: factory-workflow
description: Navigate the febriy/factory stages and coordinate builds with inherited conversation and independent BDD review when the user invokes the factory workflow.
---

Use the [upstream manifest](https://github.com/febriy/factory/blob/main/MANIFEST.md) for stage order.

| Stage | Activity | Output |
| --- | --- | --- |
| 0 | Establish product context and domain language | Product brief and glossary |
| 1 | Shape the idea | Agreed problem and direction |
| 2 | Specify behaviour | BDD scenarios |
| 2a | Write the user story | User outcome and acceptance criteria |
| 3 | Design the system | Endpoint contracts and data model |
| 4 | Design the code (software or program design) | Module responsibilities, types and function signatures |
| 4a | Independently review the design | .pipeline/design-review.md and human-approved design |
| 5 | Slice the story | Independently testable vertical slices |
| 6 | Build a slice | Scoped commit and passing tests |
| 7 | Review | Review findings and draft PR when authorised |

Stages 3 and 4 share the design-docs skill and .pipeline/system-design.md. Name them separately when explaining progress. Check which sections exist for the feature under discussion and which decisions the user approved. Invoking Stage 3–4 automatically includes Stage 4a and its routine fix/re-review loop; do not stop to ask permission to run the reviewer.

When asked what comes next in the factory workflow, answer with the next stage, its output, and the evidence for the current stage. If the question names a stage, give its immediate successor. For status requests, distinguish product-wide specs from design or build work for a single feature. Resume existing artifacts. Consult project instructions for local build, tracker and review procedures when executing a stage.

Some upstream stage skills are referenced from other repositories or are private. Use installed stage skills when available, or follow the documented artifact contract and identify a manual stage when relevant.

## Independent design review

At stage 4a, dispatch a fresh design-review subagent with no inherited designer conversation. Give it the original spec / BDD, user story, product and domain context, proposed system-design.md, and read access to the affected code, tests and reference guides. Do not include the designer's conversational reasoning or ask the reviewer to defend the proposal. Require evidence, alternative options, a verdict and a human briefing. The parent agent automatically routes routine engineering findings back to the designer and repeats independent review on material revisions, at most two revision/re-review cycles per run by default. It does not show raw findings or the unreviewed draft for approval. The parent presents only the concise decision brief from design-review: latest verdict, verified fixes summary, real trade-offs with named engineering concepts and source pointers, material blockers, and a request for the human decision or final approval. It must not substitute its own approval. If subagents are unavailable, hand off to a separate fresh session. If neither is available, report INVESTIGATE and stop rather than claim independence. Resolve findings within approved scope; escalate choices involving product behavior, new spend, material risk or unresolved evidence. Do not invent decisions if none remain. Repeat review on material changes and record explicit human approval of the final reviewed revision before stage 5.

## Build and independent acceptance review

Keep the main chat as coordinator throughout stages 6 and 7. The user continues here. Use distinct builder and reviewer agents. In Codex, launch the builder with `fork_turns="all"` and the reviewer with `fork_turns="none"`.

**Builder (stage 6).** Verify that stage 4a approval covers the design being built. Give the builder the conversation history plus a focused task covering the approved story, software design, slice boundary, integration points and current decisions. Keep screenshots, user feedback and rationale available through the inherited context. Before editing, have the builder briefly explain the intended experience and assumptions. Fill gaps from existing decisions and continue. The builder can write and run implementation tests.

**Reviewer test documents.** Keep reviewer-authored test plans, exact acceptance fixtures, test scripts and expected results in an access-isolated reviewer environment. Exclude them from the builder's filesystem, mounted volumes, Git history, tool access, inherited conversation and handoff attachments. Keep these documents and their contents out of the coordinating conversation that builders inherit. Pass the reviewer the original requirements directly from their source.

A separate worktree, a hidden folder or an instruction to avoid reading files does not enforce access isolation. Inspect the actual runtime boundary before creating private tests. If it is unavailable, report that reviewer-only access cannot be guaranteed and arrange an isolated reviewer runner before handling confidential test documents. Never claim that shared-workspace agents provide enforced privacy. Requirements or BDD already discussed in the conversation remain visible to a builder inheriting that conversation.

**Reviewer (stage 7).** Start a fresh reviewer with no inherited builder or coordinator conversation. Supply the original requirements and BDD, its private test documents, the exact build revision and normal product entry points. Have it independently exercise the product and return observed outcomes and evidence against the criteria. Route observed failures and the relevant product requirement to the builder while keeping private test documents in the reviewer environment. Have the reviewer rerun acceptance checks against the corrected revision. Report the tested revision, result and remaining gaps in the main chat.
