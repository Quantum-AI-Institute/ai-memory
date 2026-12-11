# QAI Agent Memory --- proposed design principles

Draft 0.1 · 10 December 2026 · Discussion proposal, not an adopted standard

Source: [Toward a Shared Definition of AI Memory, master draft v1](https://docs.google.com/document/d/1etKAKSu4ZRoUHMnK7YbfzZa0uYHBxEBj720zvFdjyGc), §§5--8.

## Coalition baseline

The paper identifies four starting points. The design should be open and implementation independent, account for how memory evolves, support human benefit, trust, and control, and use clear and accessible language.

## Proposed engineering principles

Flavia Sparacino proposes ten engineering principles derived from this baseline, with representation independence as an additional architectural principle. The criteria below describe how a reviewer could evaluate the proposal.

| Principle | Proposed acceptance criterion |
| --- | --- |
| Semantic clarity | Distinguish memory capability, entity, system, task context and evidence. |
| Selective encoding | Test retention of relevant experiences and rejection of irrelevant or unauthorized input. |
| Multimodality | Support text, audio, images, video and spatial observations. |
| Composability | Link entities into episodes, procedures and graphs while preserving source and access restrictions. |
| Lifecycle management | Test capture, retrieval, update, consolidation, suppression, revocation and deletion separately. |
| Provenance and validity | Distinguish observation from inference, event time from capture time, validity from authorization, and confidence from truth. |
| Human inspectability | Authorized users can inspect records, evidence, relationships and revision history, with unknown explanations labeled. |
| Human control and security | Enforce consent, scope, access, correction, retention and deletion. Report limits on copies and derived records. |
| Interoperability and architecture neutrality | Preserve meaning and restrictions across distinct backends. Map to a pinned OMPI revision. |
| Measurability | Every normative requirement has an executable test, an expected outcome and a reported result. |

**Representation independence.** Test that a memory entity can carry a nontext payload or an authorized reference to it through storage, retrieval, and exchange. A visual embedding or spatial graph should remain usable in its original form.

## Human memory interface

Separate inspection/control API from presentation. Provide authorized search, timeline, graph, evidence and spatial views. Allow correction, suppression, revocation and deletion requests; expose their actual outcomes and propagation status. Distinguish recorded evidence of memory use from speculative explanations. Apply access controls to metadata and derived views as well as payloads.

## Scope

The proposed reference architecture concerns externally managed memory, not model weights. It does not prescribe a database, embedding model, cognitive architecture or user interface. No compatibility or performance claims are made yet.
