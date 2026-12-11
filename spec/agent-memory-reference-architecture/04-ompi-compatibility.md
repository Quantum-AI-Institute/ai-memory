# QAI--OMPI compatibility specification

Draft 0.1 · 10 December 2026 · Proposed, not verified conformance

## Baseline and scope

QAI source: [Master draft v1](https://docs.google.com/document/d/1etKAKSu4ZRoUHMnK7YbfzZa0uYHBxEBj720zvFdjyGc), sections 5--8. OMPI source: [Official repository](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) and [initiative page](https://ai-disclosures.org/ompi). The latter identifies editors' draft v0.5 (6 November 2026); this is a provisional comparison baseline, not an adopted standard or verified latest commit. Resolve the exact revision and record its commit SHA before implementation.

QAI is developing a shared vocabulary, an information model, and guiding principles for agent memory. This personal draft proposes how to turn those concepts into behavior that different memory engines could implement and test. OMPI is developing the Open Memory Protocol (OMP) for exchanging records between systems. The proposed adapter would use OMP at that boundary and reuse its primitives where their meanings match. Each memory engine could retain its own internal representation.

## Preliminary mapping matrix

These are conceptual correspondences, not verified wire-field names. P = potential overlap; U = unresolved. No row is certified equivalent.

  ---------------------------------------------------------------------------------------------------------------
  QAI requirement                                OMP area to inspect                 Status
  ---------------------------------------------- ----------------------------------- ----------------------------
  Entity identity and content                    Core memory object                  P

  Owner, principal, subject, agent               Identity and scope                  P

  Evidence, origin, derivation                   Provenance and evidence             P

  Event, capture and validity times              Temporal metadata                   P

  Confidence and revision lineage                Accuracy and versioning proposals   P

  Consent, safety, permitted purposes            Authorization and threat model      U

  Lifecycle, suppression, revocation, deletion   Lifecycle and exchange semantics    P

  Modality, domain, representation               Payload and extension mechanisms    U

  Visual embeddings, video, spatial graphs       Typed payloads or references        U

  Human inspection and correction                Runtime operations and policy       U

  Selective encoding and consolidation           Internal memory behavior            U; QAI-side responsibility

  Concurrent updates                             Shared-memory runtime semantics     P
  ---------------------------------------------------------------------------------------------------------------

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

1.  Pin repository commit and exact specification files.
2.  Replace conceptual mappings with exact field paths, types, cardinalities, normative clauses and operation signatures.
3.  Classify each mapping as equivalent, partial, missing or not applicable; document losses and proposed extensions.
4.  Build adapter fixtures and run schema validation plus behavioral tests against independent implementations.
5.  Publish results, supported profile, limitations and revision history.

Status: preliminary analysis only. Exact field mapping, extension support and executable tests remain outstanding. No claim of OMPI compatibility is warranted yet.
