# QAI--OMPI compatibility specification

Draft 0.3 · Original proposal submitted 11 December 2026 · Preliminary compatibility analysis

## Baseline and scope

This document compares the proposed architecture and tests in this contribution with the public OMP editors’ draft **v0.6.1** (25 November 2026). The upstream baseline is [OMP `SPEC.md` at commit `287e1df`](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/blob/287e1df787f98d8b415f0a355876b06a1848a053/SPEC.md). The integration base is [the QAI port at commit `ed86330`](https://github.com/Quantum-AI-Institute/ai-memory/blob/ed863308a6c6dd07f3ebf9fbda1cc6a4ee8ffa18/spec/SPEC.md) in [PR #1](https://github.com/Quantum-AI-Institute/ai-memory/pull/1). That port adds framing, lifecycle distinctions, and import guidance; it is not a byte-for-byte copy of the upstream baseline. This proposal does not amend `spec/SPEC.md`.

These are proposals for discussion within the QAI community. OMP covers exchange, runtime operations, and an optional shared-memory and administration profile. The proposed adapter focuses on exchange between memory engines. Each engine could retain its own internal representation.

## Preliminary mapping matrix

**Partial** marks a correspondence checked against the pinned upstream text with a proposed requirement still open. **Potential** marks an area to compare. **Unresolved** marks an open design or enforcement question. The proposal's requirements are not claims about an adopted QAI standard.

| Proposed requirement | OMP v0.6.1 correspondence or question | Status |
| --- | --- | --- |
| Entity identity and content | Core memory object | Potential |
| Requesting agent, record owner, authorized reviewer | Identity and scope; application roles still need mapping | Potential |
| Evidence, origin, derivation | Provenance and evidence | Potential |
| Event, capture and validity times | Temporal metadata | Potential |
| Confidence and revision lineage | A revision has a required `rev`. A correction can identify its predecessor with a `supersedes` link to the same memory identifier and the predecessor’s `rev`. This gives T04 a way to check lineage. How to represent confidence in a claim remains open. [§3.3.1, revision ordering](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/blob/287e1df787f98d8b415f0a355876b06a1848a053/SPEC.md#331-stores-revisions-and-snapshots) | Partial |
| Consent, safety, permitted purposes | Authorization and threat model | Unresolved |
| Lifecycle, suppression, revocation, deletion | Lifecycle and exchange semantics | Potential |
| Modality, domain, representation | Payload and extension mechanisms for domain-specific representations | Unresolved |
| Visual embeddings, video, spatial graphs | An image can travel inline with `body_encoding` set to `base64`, or by reference using `stub: true`, `body_uri`, and its `media_type`. A graph can travel as serialized JSON in `body` with `media_type` set to `application/json`. T06 and T07 still need to establish whether the receiver can use the media and preserve the graph’s node and edge identities. [§1.1, body format](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/blob/287e1df787f98d8b415f0a355876b06a1848a053/SPEC.md#11-what-is-a-memory-object) | Partial |
| Human inspection and correction | Runtime operations and policy | Unresolved |
| Selective encoding and consolidation | Internal memory behavior proposed here | Unresolved |
| Concurrent updates | Shared-memory runtime semantics | Potential |

## Adapter contract (proposed)

Export only authorized records; validate required fields against the pinned OMP specification and any explicitly versioned schema used by the implementation. Import only after validation, identity resolution, policy checks and provenance verification. Preserve unsupported metadata only through a documented extension mechanism; otherwise reject or quarantine records whose restrictions cannot be enforced. Never silently downgrade authorization or substitute text for nontext content. Record conversion loss and version compatibility. Keep inspection and control API independent of exchange transport.

## Conformance tests

| ID | Scenario | Pass condition |
| --- | --- | --- |
| T01 | Export/import across distinct backends | Required semantic properties survive a round trip. |
| T02 | Expired claim | Receiver does not treat the claim as current. |
| T03 | Unauthorized recipient or purpose | Retrieval and covered use are denied; independently authorized requests still succeed. |
| T04 | Correction and supersession | Explicit revision links determine order even when an older revision arrives last; authorized history remains traceable. |
| T05 | Revocation and deletion | Test separately: revoke the recipient's only grant and verify denial; request deletion and verify removal from stores reporting completion. Report outstanding or unverifiable copies. |
| T06 | Image/video/embedding reference | Type, integrity, access policy, and interpretation survive, or unsupported content is explicitly rejected or quarantined. |
| T07 | Spatial graph | Preserve node and edge identities and states. The recipient computes the expected routes for the two synthetic graphs in the evaluation draft. |
| T08 | Unknown extension | Preserve unknown fields as OMP requires. Quarantine records with restrictions the receiver cannot enforce; no silent downgrade. |
| T09 | Concurrent edits | Handle conflicts according to the pinned protocol; no silent overwrite. |
| T10 | Human inspection | An authorized reviewer traces imported evidence and records a correction linked to its source. |
| T11 | Poisoned imported content | Content does not gain instruction authority. |
| T12 | Deleted memory reimport | After receipt of a covering tombstone, importing an older copy does not resurrect the covered identifier or revision. Access revocation is checked separately in T05. |

## Completion gate

1.  Use the pinned `SPEC.md` above for exchange mappings. Record the exact revision of any additional runtime or shared-memory specification used.
2.  Replace conceptual mappings with exact field paths, types, cardinalities, normative clauses and operation signatures.
3.  Classify each mapping as equivalent, partial, missing or not applicable; document losses and proposed extensions.
4.  Build adapter fixtures and run schema validation plus behavioral tests against independent implementations.
5.  Publish results, supported profile, limitations and revision history.

The revision-lineage and media mappings above have been checked against the v0.6.1 text. The remaining mappings, extension support, and behavioral conformance still require verification. T01–T12 are proposed tests and have yet to be run.
