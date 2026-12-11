# QAI Agent Memory Reference Architecture and Information Model

Draft 0.1 · 10 December 2026 · Discussion proposal

## Logical information model

The diagram is conceptual, not a wire schema. Roles may overlap; policy enforcement belongs to the system, not the data object.

Representation independence applies to each memory entity. Its payload can be a visual embedding, an image sequence, or a spatial graph, for example. An implementation can store the payload directly or hold an authorized reference to it. A text description is optional.

``` mermaid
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
  safetyAssessment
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
MemoryEntity --> MemoryEntity : relates to
Actor --> MemoryEntity : role scoped relationship
```

Actor roles include subject, principal, owner, agent, provider and overseer. Classification dimensions are independent: function, duration, location, modality, domain, sharing scope and representation. The draft names consent and safety; confidence and revision history are supporting review questions. Required fields and cardinalities remain to be agreed.

## Functional architecture

``` mermaid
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

  ------------------------------------------------------------------------------------------------------------------------------
  Operation                           Expected behavior
  ----------------------------------- ------------------------------------------------------------------------------------------
  Capture / encode                    Check authority; retain evidence and distinguish derived claims.

  Retrieve                            Filter by requester, purpose, scope, validity and safety.

  Update / consolidate                Preserve revision and derivation links; do not broaden permissions.

  Suppress / forget                   Reduce use or availability as specified without implying physical deletion.

  Revoke                              Remove authorization; track propagation and acknowledgments.

  Delete                              Remove covered records; report outstanding copies and limitations.

  Export / import                     Preserve meaning, policy and provenance; reject or quarantine unsupported restrictions.

  Inspect / correct                   Provide authorized evidence and history; apply corrections through versioned operations.
  ------------------------------------------------------------------------------------------------------------------------------

## OMPI compatibility work

Pin the official repository commit and schema version before implementing. Map each QAI property and operation to exact OMPI fields or semantics, classify as equivalent, partial, missing or unresolved, and record conversion loss. Prefer existing extension mechanisms where available; do not invent OMPI fields. Test round trips and receiver enforcement, including expired permissions and unsupported modalities. The mapping is not yet verified.

## Implementation sequence

Review this conceptual model; agree normative requirements; create JSON Schema and interface contracts; implement Python models and a minimal backend; add inspection API and OMPI adapter; execute conformance tests. Mermaid diagrams render on GitHub. No implementation code is included in this first draft.
