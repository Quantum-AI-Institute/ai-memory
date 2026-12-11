# QAI Agent Memory Reference Architecture and Information Model

These are Flavia Sparacino’s personal working notes on the Quantum AI Institute (QAI) memory paper, *Toward a Shared Definition of AI Memory*. The aim is to work through the paper’s assumptions, develop examples to discuss with the QAI team, and collect questions about exchanging memory records with the OMPI group.

This discussion draft proposes how agents can retain selected observations outside the model and retrieve them for later tasks. It also describes how authorized people can inspect, correct, and delete those memories.

## Proposed engineering principles

Flavia Sparacino proposes these ten principles as an engineering interpretation of the QAI paper. They are open for review. The coalition paper’s four starting principles are summarized below.

1. **Semantic clarity.** Distinguish the ability to remember, the record that represents a memory, and the system that manages it.
2. **Selective encoding.** Retain observations that are relevant to the task and authorized for the intended use.
3. **Multimodality.** Support memories drawn from text, images, audio, video, and spatial observations.
4. **Composability.** Link individual records into episodes, procedures, knowledge graphs, or spatial graphs while preserving their sources and access restrictions.
5. **Lifecycle management.** Specify what happens at capture, retrieval, consolidation, revision, and forgetting. Give suppression, revocation, and deletion distinct, testable effects.
6. **Provenance and validity.** Trace each memory to its evidence. Record what was observed, what was inferred, the confidence in a claim, and when it was valid.
7. **Human inspectability.** Let authorized people examine a memory, follow its evidence and revision history, and request a correction.
8. **Human control and security.** Respect consent, ownership, and permissions when retaining, using, sharing, or deleting memories.
9. **Interoperability and architecture neutrality.** Let different memory engines exchange records while preserving meaning and restrictions. Evaluate OMPI as a possible exchange interface.
10. **Measurability.** Give every specified capability an evaluation criterion, an expected outcome, and an executable test.

**Representation independence** is an additional architectural principle. A memory can retain its native form. For example, an agent should be able to store, retrieve, or exchange a visual embedding, an image sequence, or a spatial graph directly or by authorized reference.

## Guide to the four drafts

| Document | What it covers |
| --- | --- |
| [1. Design principles](01-design-principles.md) | Starts with the paper’s four principles and proposes criteria for deciding what an agent should remember, how it should record evidence, and what people should be able to inspect or change. |
| [2. Reference architecture](02-reference-architecture.md) | Describes a memory record and its relationships to evidence, policies, and revisions. Shows how the memory manager, store, requesting agent, and human inspection interface work together. |
| [3. Agent use cases and evaluation](03-agent-use-cases-and-evaluation.md) | Proposes four reference implementations of the same core specification for conversational, coding, computer vision, and embodied spatial agents. Describes how to compare behavior with and without memory on tasks such as retrieving evidence of a visual event or navigating after a route changes. |
| [4. OMPI compatibility](04-ompi-compatibility.md) | Maps QAI concepts to candidate areas of the Open Memory Protocol. Lists unresolved questions and proposes tests for whether another system can interpret a record and enforce its access restrictions after transfer. |

## Coalition principles

The QAI paper provides four starting points. The engineering criteria and tests in these notes are proposals for review.

- **Keep the design open and implementation independent.** Describe the behavior different systems should support. An image, audio clip, or spatial map should retain its meaning across systems without requiring conversion to text.
- **Let memory evolve.** Track evidence, revisions, and when a claim was valid. If an agent learns that a familiar route is blocked, it should use the newer observation when planning and retain the history needed to explain the change.
- **Put human benefit, trust, and control first.** Retain relevant observations only when authorized. People with the appropriate permissions should be able to inspect the evidence, correct a record, revoke access, or request deletion and see what happened to copies.
- **Use clear, accessible language.** Distinguish what an agent observed from what it inferred. Describe the actual effect of an operation so a reader can tell whether a memory was suppressed, access was revoked, or the record was deleted.

For each proposed requirement, the drafts ask what test would demonstrate it and what outcome would count as success. The OMPI mapping remains preliminary until it is checked against a specific protocol revision and tested across implementations.

## Proposed architecture

![Selected observations reach the memory manager, which connects to a memory store, a human inspection API, and an OMPI adapter for exchange with external memory systems.](diagrams/qai-memory-architecture.svg)

*Proposed agent memory architecture. The OMPI adapter is part of the proposal. Compatibility has yet to be verified.*

For the information model, component relationships, and proposed memory operations, see the [reference architecture](02-reference-architecture.md).
