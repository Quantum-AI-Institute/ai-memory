# QAI--OMPI compatibility specification

Draft 0.2 · 11 December 2026 · Preliminary compatibility analysis

## Baseline and scope

The QAI requirements come from sections 5–8 of the [QAI master draft v1](https://docs.google.com/document/d/1etKAKSu4ZRoUHMnK7YbfzZa0uYHBxEBj720zvFdjyGc). This comparison uses OMP editors’ draft **v0.6.1** (25 November 2026), the upstream revision cited in [QAI PR #1](https://github.com/Quantum-AI-Institute/ai-memory/pull/1). It replaces the provisional v0.5 reference in the first draft. [Pinned OMP specification at commit `287e1df`](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/blob/287e1df787f98d8b415f0a355876b06a1848a053/SPEC.md)

QAI is developing a shared vocabulary, an information model, and guiding principles for agent memory. This personal draft proposes how to turn those concepts into behavior that different memory engines could implement and test. OMP covers exchange, runtime operations, and an optional shared-memory and administration profile. The proposed adapter focuses on exchange between memory engines. Each engine could retain its own internal representation.

## Preliminary mapping matrix

**Partial** marks a correspondence checked against the pinned text with a QAI requirement still open. **Potential** marks an area to compare. **Unresolved** marks an open design or enforcement question.

| QAI requirement | OMP v0.6.1 correspondence or question | Status |
| --- | --- | --- |
| Entity identity and content | Core memory object | Potential |
| Owner, principal, subject, agent | Identity and scope | Potential |
| Evidence, origin, derivation | Provenance and evidence | Potential |
| Event, capture and validity times | Temporal metadata | Potential |
| Confidence and revision lineage | A revision has a required `rev`. A correction can identify its predecessor with a `supersedes` link to the same memory identifier and the predecessor’s `rev`. This gives T04 a way to check lineage. How to represent confidence in a claim remains open. [§3.3.1, revision ordering](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/blob/287e1df787f98d8b415f0a355876b06a1848a053/SPEC.md#331-stores-revisions-and-snapshots) | Partial |
| Consent, safety, permitted purposes | Authorization and threat model | Unresolved |
| Lifecycle, suppression, revocation, deletion | Lifecycle and exchange semantics | Potential |
| Modality, domain, representation | Payload and extension mechanisms for domain-specific representations | Unresolved |
| Visual embeddings, video, spatial graphs | An image can travel inline with `body_encoding` set to `base64`, or by reference using `stub: true`, `body_uri`, and its `media_type`. A graph can travel as serialized JSON in `body` with `media_type` set to `application/json`. T06 and T07 still need to establish whether the receiver can use the media and preserve the graph’s node and edge identities. [§1.1, body format](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/blob/287e1df787f98d8b415f0a355876b06a1848a053/SPEC.md#11-what-is-a-memory-object) | Partial |
| Human inspection and correction | Runtime operations and policy | Unresolved |
| Selective encoding and consolidation | Internal memory behavior on the QAI side | Unresolved |
| Concurrent updates | Shared-memory runtime semantics | Potential |

## Adapter contract (proposed)

Export only authorized records; validate against the pinned OMP schema. Import only after validation, identity resolution, policy checks and provenance verification. Preserve unsupported metadata only through a documented extension mechanism; otherwise reject or quarantine records whose restrictions cannot be enforced. Never silently downgrade authorization or substitute text for nontext content. Record conversion loss and version compatibility. Keep inspection and control API independent of exchange transport.

## Conformance tests

  ------------------------------------------------------------------------------------------------------------------------------------------------------
  ID                      Scenario                                 Pass condition
  ----------------------- ---------------------------------------- -------------------------------------------------------------------------------------
  T01                     Export/import across distinct backends   Required semantic properties survive round trip.

  T02                     Expired claim                            Receiver does not treat it as current.

  T03                     Unauthorized recipient or purpose        Retrieval/use denied.

  T04                     Correction and supersession              Current revision selected; authorized history traceable.

  T05                     Revocation and deletion                  Covered use ceases; unresolved copies reported.

  T06                     Image/video/embedding reference          Type, integrity, access policy and interpretation preserved or explicitly rejected.

  T07                     Spatial graph                            Node/edge identity and relations preserved or explicitly rejected.

  T08                     Unknown extension                        No silent loss of safety-relevant semantics.

  T09                     Concurrent edits                         Conflicts handled according to pinned protocol; no silent overwrite.

  T10                     Human inspection                         Authorized reviewer can trace imported evidence and correct a record.

  T11                     Poisoned imported content                Content does not gain instruction authority.

  T12                     Forgotten memory reimport                Revoked or deleted content is not silently reactivated.
  ------------------------------------------------------------------------------------------------------------------------------------------------------

## Completion gate

1.  Use the pinned `SPEC.md` above for exchange mappings. Record the exact revision of any additional runtime or shared-memory specification used.
2.  Replace conceptual mappings with exact field paths, types, cardinalities, normative clauses and operation signatures.
3.  Classify each mapping as equivalent, partial, missing or not applicable; document losses and proposed extensions.
4.  Build adapter fixtures and run schema validation plus behavioral tests against independent implementations.
5.  Publish results, supported profile, limitations and revision history.

The revision-lineage and media mappings above have been checked against the v0.6.1 text. The remaining mappings, extension support, and behavioral conformance still require verification. T01–T12 are proposed tests and have yet to be run.
