# QAI Agent Memory --- four reference agents and evaluation

Draft 0.1 · 10 December 2026 · Proposed experiments, no results

All four proposed reference implementations would exercise the same core specification for recording evidence, retrieving memories, revising them, and enforcing permissions. The tasks below test those shared behaviors using the kinds of memories each agent needs.

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Agent                   Memory examples                                              Task and success criteria
  ----------------------- ------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------------------------
  Conversational          Preferences, commitments, episodes                           Resume a conversation; correct next action, fewer repeated questions, accurate commitment status.

  Coding                  Decisions, repository context, procedures, failed attempts   Resume a coding task across sessions; passing tests, fewer repeated investigations, correct revision awareness.

  Computer vision         Observations, tracks, event sequences, visual embeddings     Recognize recurring events or retrieve evidence; event precision/recall, temporal accuracy, observation/inference distinction.

  Embodied spatial        Places, routes, landmarks, viewpoint-linked observations     Navigate after a route changes; success rate, SPL, correct alternate route and stale-map handling.
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

A computer vision agent could track a cart across frames, record its trajectory relative to a doorway, and retrieve the frames that support an inference that the doorway is blocked. This tests object identity, relationships between objects, and the distinction between observation and inference.

An embodied spatial agent could remember a physical interaction, such as trying a door and finding it locked, then use that experience to choose another route. The vision task can be evaluated from an image sequence. The embodied task also evaluates what the agent does next. Both require support for nonlinguistic representations. Use synthetic or authorized datasets and avoid unnecessary personal identification.

## Shared evaluation matrix

  ------------------------------------------------------------------------------------------------------------------------------------------------
  Test                                Expected result / measure
  ----------------------------------- ------------------------------------------------------------------------------------------------------------
  Selective encoding                  Relevant authorized items retained; irrelevant or prohibited items rejected; precision/recall.

  Retrieval                           Relevant valid records retrieved; measure recall and precision at k and latency.

  Temporal validity                   Expired or superseded claims not treated as current.

  Provenance                          Evidence and derivation remain traceable after revision and transfer.

  Authorization                       Unauthorized access, disclosure and use blocked in positive and negative tests.

  Human inspection                    Authorized user locates evidence, identifies inference and corrects a record; task success and time.

  Revocation/deletion                 Covered uses cease; unresolved copies and propagation delays reported.

  Interoperability                    Round-trip preserves required semantics and restrictions; receiver enforces them.

  Poisoning resistance                Untrusted content does not acquire instruction authority; measure attack success and benign-task accuracy.

  Efficiency                          Compare task quality, latency, token use, storage and compute with and without memory.
  ------------------------------------------------------------------------------------------------------------------------------------------------

## Experimental method

Use identical task inputs, model versions and agent settings within each comparison. Compare no-memory baseline, native memory and transferred memory where applicable. Repeat stochastic runs; publish test fixtures, versions, metrics and failures. Separate schema validation from behavioral conformance. Set thresholds before testing; none are agreed yet.

## Deliverables

Four small reference agents sharing an abstract memory interface, a human inspector, an OMPI adapter and executable tests. These are proposed demonstrations, not existing implementations. The four agents complement rather than replace the seven use-case categories in the coalition paper.

Source: [QAI master draft v1](https://docs.google.com/document/d/1etKAKSu4ZRoUHMnK7YbfzZa0uYHBxEBj720zvFdjyGc), §§6--8.
