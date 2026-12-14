# QAI Agent Memory Reference Architecture and Information Model

These working drafts by Flavia Sparacino propose an agent-memory reference architecture for discussion within the Quantum AI Institute (QAI) community. They cover design principles, system architecture, evaluation, and interoperability with the public Open Memory Protocol (OMP). They are proposals for review, not an adopted QAI specification.

This discussion draft proposes how agents can retain selected observations outside the model and retrieve them for later tasks. It also describes how authorized people can inspect, correct, and delete those memories.

## Proposed engineering principles

The [design principles](01-design-principles.md#proposed-engineering-principles) connect ten proposed requirements to public research and proposed acceptance tests. For example, a navigation agent can retrieve the right map and still choose an invalid route. The evaluation scores retrieval and route choice separately. The [research note](../../research/agent-memory-design-principles.md) explains the public sources and their limits.

1. **Semantic clarity.** Distinguish retained experience, the record that represents it, and the system that manages it.
2. **Selective encoding.** Retain observations that are relevant to the task and authorized for the intended use.
3. **Multimodality.** Support memories drawn from text, images, audio, video, and spatial observations.
4. **Composability.** Link individual records into episodes, procedures, knowledge graphs, or spatial graphs while preserving their sources and access restrictions.
5. **Lifecycle management.** Specify what happens at capture, retrieval, consolidation, and revision. Give forgetting, suppression, revocation, and deletion distinct, testable effects.
6. **Provenance and validity.** Trace each memory to its evidence. Record what was observed, what was inferred, the confidence in a claim, and when it was valid.
7. **Human inspectability.** Let authorized people examine a memory, follow its evidence and revision history, and request a correction.
8. **Human control and security.** Respect consent, ownership, and permissions when retaining, using, sharing, or deleting memories.
9. **Interoperability and architecture neutrality.** Let different memory engines exchange records while preserving meaning and restrictions. Evaluate the Open Memory Protocol (OMP) as a possible exchange interface.
10. **Measurability.** Give every specified capability an evaluation criterion, an expected outcome, and an executable test.

**Representation independence** is an additional architectural principle. A memory can retain its native form. For example, an agent should be able to store, retrieve, or exchange a visual embedding, an image sequence, or a spatial graph directly or by authorized reference.

## Guide to the four drafts

| Document | What it covers |
| --- | --- |
| [1. Design principles](01-design-principles.md) | Proposes criteria for deciding what an agent should remember, how it should record evidence, and what people should be able to inspect or change, with public research and acceptance tests. |
| [2. Reference architecture](02-reference-architecture.md) | Describes a memory record and its relationships to evidence, policies, and revisions. Shows how the memory manager, store, requesting agent, and human inspection interface work together. |
| [3. Agent use cases and evaluation](03-agent-use-cases-and-evaluation.md) | Proposes five reference agent profiles: conversational, coding, visual perception and reasoning, vision-and-language navigation, and vision-language-action manipulation. Describes how to compare behavior with and without memory across these tasks. |
| [4. OMPI compatibility](04-ompi-compatibility.md) | Compares this proposal with OMP v0.6.1 and proposes tests for whether another system can interpret a record and enforce its access restrictions after transfer. |

The [compatibility analysis](04-ompi-compatibility.md#preliminary-mapping-matrix) checks revision lineage and media formats against OMP v0.6.1. The remaining mappings and the behavior of independent implementations still need verification.

## Proposed architecture

![Selected observations reach the memory manager, which connects to a memory store, a human inspection API, and an OMPI adapter for exchange with external memory systems.](diagrams/qai-memory-architecture.svg)

*Proposed agent memory architecture. The OMPI adapter is part of the proposal. Compatibility has yet to be verified.*

For the information model, component relationships, and proposed memory operations, see the [reference architecture](02-reference-architecture.md).
