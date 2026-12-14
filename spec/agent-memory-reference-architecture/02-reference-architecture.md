# QAI Agent Memory Reference Architecture and Information Model

Draft 0.3 · Original proposal submitted 11 December 2026 · Discussion proposal

## Logical information model

This conceptual model proposes relationships between a retained record, its evidence, access policy, and revisions. It is not a wire schema. A record carries policy information, and the system enforces it. The requirements and examples below are proposals for discussion within the QAI community.

Representation independence applies to each memory entity. Its payload can be a visual embedding, an image sequence, or a spatial graph, for example. An implementation can store the payload directly or hold an authorized reference to it. A text description is optional.

```mermaid
classDiagram
class MemoryEntity {
  identifier
  payloadOrReference
  modality
  representation
  lifecycleState
}
class Evidence {
  source
  eventTime
  captureTime
}
class Policy {
  consent
  scope
  permittedUses
  allowedOperations
}
class Revision {
  validityInterval
  confidence
  version
}
class Actor {
  identifier
  role
}
class MemorySystem
MemorySystem --> MemoryEntity : manages
MemoryEntity --> Evidence : derived from
MemoryEntity --> Policy : governed by
MemoryEntity --> Revision : versioned by
Revision --> Evidence : supported by
Revision --> Revision : supersedes
MemoryEntity --> MemoryEntity : relates to
Actor --> MemoryEntity : role scoped relationship
```

An actor can be a requesting agent, the person controlling a record, or an authorized reviewer. Implementations should state which operations each role may perform. Modality describes the input type; representation describes how the payload is encoded. Required fields, role names, and relationship cardinalities remain open for review.

Each revision of a claim should identify its supporting evidence and any revision it supersedes. In a synthetic calibration fixture, revision `r2` replaces `r1` and points to a new measurement. Importing `r1` after `r2` must preserve the evidence and leave `r2` current. Arrival order must not determine revision order. A historical query should specify the effective time and whether it asks what was known then or what later corrections establish about that time. See the public OMP revision rules in the [compatibility draft](04-ompi-compatibility.md).

## Functional architecture

```mermaid
flowchart TD
 A[Experience and observations] --> B[Attention and selective encoding]
 B --> C[Memory manager]
 C <--> D[Pluggable memory store]
 E[Requesting agent] <--> C
 F[Human inspector] <--> G[Inspection and control API]
 G <--> C
 C <--> H[OMPI adapter]
 H <--> I[External memory system]
 J[Policy and provenance checks] --- C
```

## Proposed operations

| Operation | Expected behavior |
| --- | --- |
| Capture / encode | Check authority, retain evidence and distinguish observations from derived claims. |
| Retrieve | Filter by requester, purpose, scope, validity and safety. |
| Update / consolidate | Preserve revision and derivation links and enforce the source restrictions on the result. |
| Forget | Reduce a record’s availability according to the specified retention or retrieval rule. |
| Suppress | Keep a retained record from influencing a specified decision. Report where suppression took effect. |
| Revoke | Withdraw the specified authorization and track propagation and acknowledgments. |
| Delete | Remove covered records and report outstanding copies and limitations. |
| Export / import | Preserve meaning, policy and provenance. Reject or quarantine records with restrictions the receiver cannot enforce. |
| Inspect / correct | Provide authorized access to evidence and history. Record a correction as a revision linked to its supporting evidence. |

## OMPI compatibility work

The [compatibility draft](04-ompi-compatibility.md#baseline-and-scope) pins the Open Memory Protocol (OMP) comparison to v0.6.1 and identifies the QAI port used as the integration base. It describes revision links and transport for images and serialized graphs. The remaining work is to map each proposed property and operation to the relevant OMP fields and rules, document conversion loss, and test receiver behavior. Include expired permissions, unsupported modalities, and restrictions the receiver cannot enforce.

## Implementation sequence

Review this conceptual model; agree normative requirements; create JSON Schema and interface contracts; implement Python models and a minimal backend; add inspection API and OMPI adapter; execute conformance tests. Mermaid diagrams render on GitHub. No implementation code is included in this first draft.
