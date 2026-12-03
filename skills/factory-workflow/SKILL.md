---
name: factory-workflow
description: Navigate the febriy/factory stages and coordinate a blind build and independent BDD review when the user invokes the factory workflow.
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

At stage 4a, dispatch a fresh design-review subagent with no inherited designer conversation. Give it the original spec / BDD, user story, product and domain context, proposed system-design.md, and read access to the affected code, tests and reference guides. Unlike the blind builder, this reviewer needs the BDD. Do not include the designer's conversational reasoning or ask the reviewer to defend the proposal. Require evidence, alternative options, a verdict and a human briefing. The parent agent automatically routes routine engineering findings back to the designer and repeats independent review on material revisions, at most two revision/re-review cycles per run by default. It does not show raw findings or the unreviewed draft for approval. The parent presents the concise decision brief from design-review: latest verdict, verified fixes summary, real trade-offs with named engineering concepts and source pointers, material blockers, and a request for the human decision or final approval. Separately include one or two evidence-grounded Engineering lessons by default, showing actual before/after design or an existing strength, a named concept and source, why it matters, and a transferable heuristic. These are not approval tasks; any optional judgment exercise must not delay the gate. It must not substitute its own approval. If subagents are unavailable, hand off to a separate fresh session. If neither is available, report INVESTIGATE and stop rather than claim independence. Resolve findings within approved scope; escalate choices involving product behavior, new spend, material risk or unresolved evidence. Do not invent decisions if none remain. Repeat review on material changes and record explicit human approval of the final reviewed revision before stage 5.

## Build and independent acceptance review

Keep the main chat as coordinator throughout stages 6 and 7. The user continues here. Dispatch two distinct agents with fresh contexts (in Codex, use `fork_turns="none"`). The coordinator owns both handoffs and reconciles their results.

**Builder (stage 6).** Verify that stage 4a approval covers the design being built. Prepare a standalone handoff with the approved story, slice boundary, relevant product and UX decisions with their rationale, approved screenshots, software design, integration points and open decisions. Curate these from the main chat and project artifacts. Extract the relevant material when a document mixes design and acceptance tests. Reserve the original BDD scenarios, exact acceptance fixtures and reviewer tests for the reviewer. Ask the builder to avoid those materials in file searches, linked documents and test output. The builder can write and run implementation tests.

Before editing, have the builder briefly explain the intended user experience, where the change connects and any assumptions. The coordinator fills gaps from existing decisions and releases the builder to proceed. Ask the user only for a material unresolved decision.

**Tester (stage 7).** Give a separate fresh reviewer the original BDD scenarios and fixtures, the exact build revision, and normal product entry points. Have it independently exercise the product and return observed outcomes and evidence against the criteria. Route failed behaviour and the relevant requirement to the builder. Have the reviewer rerun acceptance checks against the corrected revision. Report the tested revision, outcome and remaining gaps in the main chat.

Record any previous exposure to acceptance material. Fresh chats separate context. A guarantee that the builder cannot access the tests requires an access-isolated environment that excludes the files and their Git history.
