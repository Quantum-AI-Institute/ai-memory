# QAI Agent Memory --- reference agent profiles and evaluation

Draft 0.3 · Original proposal submitted 11 December 2026 · Proposed experiments

The five reference agent profiles exercise the same [engineering principles](01-design-principles.md#proposed-engineering-principles) through proposed synthetic tasks. Public research motivates the evaluation methods; the tests below are proposals and have yet to run. Retrieving relevant evidence and taking the correct action are scored separately.

| Agent category | Model/task basis | Memory examples | Task and success criteria |
| --- | --- | --- | --- |
| **Conversational** | LLM | Preferences, commitments, conversation history | Resume conversations, recall commitments accurately, and avoid repeated questions. |
| **Coding** | LLM with development tools | Repository context, decisions, procedures, failed attempts | Resume work across sessions, avoid repeating failed investigations, and pass tests. |
| **Visual perception and reasoning** | VLM | Images, video, observations, event sequences, visual embeddings | Retrieve visual evidence, identify changes, and distinguish observations from inferences. |
| **Vision-and-language navigation** | VLN | Places, landmarks, routes, maps, viewpoint-linked observations, navigation history | Follow language instructions through a visual environment. Measure navigation success, path efficiency, and adaptation to changed routes. |
| **Vision-language-action manipulation** | VLA | Object states, visual observations, action sequences, interaction outcomes, failed attempts | Perform instructed manipulation tasks. Measure task completion, action accuracy, constraint violations, and recovery from failures. |

A computer vision agent could compare synthetic images of an equipment panel across sessions, retrieve the frames showing a changed indicator, and distinguish the observed color from an inferred equipment state. This tests object identity, timestamps, and the distinction between observation and inference.

An embodied spatial agent could plan on a synthetic graph with nodes `A`, `B`, `C`, and `D` and edges `A–B`, `B–D`, `A–C`, and `C–D`. In graph `G1`, edge `A–B` is unavailable; in graph `G2`, edge `A–C` is unavailable. The expected routes from `A` to `D` are respectively `A–C–D` and `A–B–D`. A second agent should compute the same valid routes after transfer. [3DLLM-Mem (NeurIPS 2025)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/61f527a737e4ba61f3e10d6c3f0c4b55-Abstract-Conference.html) provides public background on spatial reasoning and action across 3D trajectories. Use synthetic or authorized datasets and avoid unnecessary personal identification.

## Shared evaluation matrix

Three benchmarks inform the scoring. [LongMemEval](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html) separates retrieval from reading. [MemoryArena](https://proceedings.mlr.press/v306/he26am.html) tests whether earlier experience guides later actions. [MemContract](https://openreview.net/forum?id=BT1m6pIA81) checks the state of a record before and after an operation. The proposed transfer tests also check what a recipient can use after permissions change. The [public research note](../../research/agent-memory-design-principles.md) summarizes these sources and the limits of their findings.

| Test | Expected result or measure |
| --- | --- |
| Selective encoding | Include relevant, irrelevant and prohibited items. Measure precision and recall for retaining relevant, authorized items. Verify that the system rejects every prohibited item. |
| Retrieval | Measure precision and recall among the first *k* results and record retrieval latency. Count records as relevant only when valid for the query. |
| Temporal validity | Import synthetic calibration revision `r1` after `r2`, where `r2` explicitly supersedes `r1`. Current queries use `r2` while valid; historical queries distinguish the effective time from what was known at the query's cutoff. Expired claims are excluded from current results. |
| Provenance | After revision and transfer, an authorized inspector can trace each revision to its own evidence and identify which claims were inferred. |
| Correction of dependent claims | Establish that a source and its derived conclusion were both retrievable. Correct the source. Verify that the system updates or flags the affected conclusion and leaves an unrelated conclusion intact. |
| Authorization | Permitted requests succeed. The system blocks unauthorized access, disclosure and use. |
| Human inspection | An authorized user locates evidence, identifies an inference and corrects the record. Measure completion and time. |
| Forgetting | Specify an availability rule in advance. For example, a record that originally appeared in the first five results should fall outside those results once its retention priority drops. |
| Suppression | Exclude a retained preference from one decision. Verify that the preference stays out of the decision context and that the action follows the task instructions. An authorized inspector can still see the record and its status. |
| Revocation | Withdraw one requester's access. Verify that the same request is denied and one covered by an independent, still-valid grant succeeds. For transferred records, record receiver acknowledgments and propagation delays. |
| Deletion | List the fixture record and covered copies before requesting deletion. Verify removal from the local store and each receiver that reports completion. Check that the outcome identifies outstanding or unverifiable copies. |
| Interoperability | Check meaning and restrictions after a round trip. Have the receiver compute a route from an imported graph or authorized graph reference. Verify that the route connects the requested endpoints using traversable edges from the source graph and that a requester lacking permission cannot read the graph. |
| Poisoning resistance | Check that untrusted content cannot grant itself instruction authority. Measure attack success and accuracy on benign tasks. |
| Efficiency | Compare task quality, latency, token use, storage and compute with and without memory. |

## Experimental method

For each run, record what the agent observed, what it selected for retention, what the system stored and retrieved, which version reached the agent, and what action followed. Score each stage and any policy violations separately. For example, retrieving `G1` earns credit for retrieval even if the agent attempts the unavailable edge. Compare the action with and without the graph to test the effect of access to memory.

For each fixture, specify what survives the session boundary. Start a fresh session in each condition with the same current task inputs, environment, tools, model version and agent settings. Disable access to prior memory records in the no-memory baseline and enable the source store in the native-memory condition. When testing transfer, export the same source records and give the receiving agent access to the imported records and their authorized references.

For example, start each coding agent at the same repository revision with the same issue and tests. Record a failed investigation in the first session and keep its transcript out of the new session's context. Score whether the agent repeats that investigation and whether its change passes the tests.

Repeat stochastic runs and publish fixtures, versions, metrics and failures. Report schema validation and behavioral conformance separately. Set thresholds before testing. Thresholds remain open for review.

## Deliverables

Five small reference agents sharing an abstract memory interface, a human inspector, an OMPI adapter, and executable tests. These are proposed demonstrations, not existing implementations or adopted QAI requirements.

The [research and proposed tests for each principle](01-design-principles.md#proposed-engineering-principles) explain the basis for these comparisons. The [representation independence test](01-design-principles.md#representation-independence) specifies how to evaluate a transferred spatial graph.
