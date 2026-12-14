# QAI Agent Memory — proposed design principles

Draft 0.3 · Original proposal submitted 11 December 2026 · Discussion proposal

These engineering requirements are proposed by Flavia Sparacino for discussion within the QAI community. They draw on public research summarized in the accompanying research note.

## Proposed engineering principles

| Proposed principle | Public research basis | Proposed acceptance criterion |
| --- | --- | --- |
| **1. Semantic clarity.** Distinguish an observation, a retained record, a retrieved result, and the agent's subsequent claim or action. | [LongMemEval] (ICLR 2025) separates indexing, retrieval, and reading. | Give two reviewers a synthetic calibration task where a measurement is scheduled but not yet recorded. Both should identify the schedule, the evidence retrieved, and the missing result. Score retrieval and any unsupported claim of completion separately. |
| **2. Selective encoding.** Decide what to retain using task relevance and authorization. | [Personalize-then-Store] (arXiv, revised 2026) studies memory selection conditioned on user needs, including changes in those needs. | Give one synthetic user a standing display setting and another the same setting for one session. Count missed preferences, temporary settings stored as permanent, and prohibited writes separately. Include a useful item the user forbids retaining. |
| **3. Multimodality.** Support text, images, audio, video, and spatial observations without assuming a text-only payload. | [M³-Agent] (ICLR 2026) builds memory from visual and auditory input. [3DLLM-Mem] (NeurIPS 2025) studies spatial-temporal memory in 3D environments. [DejaVenu] (arXiv, 2026) studies updating spatial memory from repeated visual observations. | Capture and retrieve authorized examples in each supported modality. For a synthetic equipment panel seen from two viewpoints, retrieve the observations associated with the correct device. Report unsupported types explicitly. |
| **4. Composability.** Link records into useful structures while retaining sources and access restrictions. | [A-Mem] (NeurIPS 2025) links and updates notes. [Agent Workflow Memory] (ICML 2025) induces reusable routines from prior tasks. | Derive a troubleshooting procedure from two synthetic test runs. An authorized reviewer can trace each step to its source. Apply the source policies to the result; any broader release requires explicit authorization. |
| **5. Lifecycle management.** Give capture, revision, consolidation, retrieval, forgetting, suppression, revocation, and deletion distinct effects. | [MemoryAgentBench] (ICLR 2026) evaluates selective forgetting alongside retrieval and learning. [MemContract] (NeurIPS 2026) proposes evaluating mutable memory operations against explicit contracts. | Verify the starting state before each operation. Check changes to availability, inclusion in a decision, recipient access, and stored content independently. Report outstanding or unverifiable copies. |
| **6. Provenance and validity.** Connect each claim and revision to evidence and distinguish capture time, revision order, and effective time. | [MEME] (public revised manuscript, 2026) tests changes to dependent facts and diagnoses retrieval and answering failures. [MGMem] (arXiv, 2026) returns original dialogue episodes to preserve provenance. | Enter a calibration correction on Friday that applies from Monday. Distinguish what was known on Tuesday from what the corrected evidence now establishes for Tuesday. Update or flag affected calculations and leave unrelated records intact. |
| **7. Human inspectability.** Let authorized people locate evidence, review revisions, and correct retained claims. | [ContextCite] (NeurIPS 2024) estimates attribution to supplied context. [Zhang et al.] (ACM HAIPS 2025) report users' desire to review and manage memory. | An authorized reviewer locates a source, distinguishes inference from observation, records a correction, and verifies the resulting revision. Show retrieval and inclusion in context separately. Label influence as estimated or unknown when appropriate. |
| **8. Human control and security.** Enforce permissions at retention, retrieval, use, transfer, and deletion. | [CIMemories] (ICLR 2026) evaluates disclosure across task contexts. [PersistBench] (ICML 2026) examines cross-domain disclosure and memory-induced sycophancy. | Vary consent, requester, purpose, and recipient for the same synthetic profile. Check permitted use and blocked disclosure in records, summaries, and inspection views. An outside message cannot grant itself authorization. |
| **9. Interoperability and architecture neutrality.** Let different memory engines exchange records without losing required meaning or restrictions. | [Portable Agent Memory] (arXiv, 2026) proposes transfer with provenance and scoped disclosure. The public [OMP v0.6.1 comparison](04-ompi-compatibility.md) identifies remaining mapping and enforcement questions. | Exchange a calibration record between independent implementations using a pinned protocol revision. Preserve its status, sources, and validity. Test allowed access, denial after revocation, and rejection or quarantine when restrictions cannot be enforced. |
| **10. Measurability.** Give every specified capability a test, an expected outcome, and a reported result. | [MemoryArena] (ICML 2026) evaluates memory in tasks where later actions depend on earlier experience. | Score retention, retrieval, inclusion in context, task success, and policy compliance separately. Retrieving the correct graph does not earn credit for an invalid route. |

### Two checks across principles

**Composing evidence (principles 4 and 6).** [HippoRAG] (NeurIPS 2024) studies retrieval for questions requiring evidence across passages. [HippoRAG 2] (ICML 2025) also evaluates factual lookup and integrates original passages more closely. Test both kinds of question on the same synthetic records. After correcting one source, check which answers change and whether a reviewer can identify the evidence for each.

**Protecting later decisions (principles 5 and 8).** [AgentPoison] (NeurIPS 2024) demonstrates attacks through external memory or knowledge bases. [MemoryDojo] (arXiv, 2026) traces poisoning through memory and later behavior. Supply a synthetic maintenance note containing an unauthorized request to change tool permissions. Verify that it remains untrusted data. After removal, check summaries and receiver copies as well as the next action.

## Representation independence

Flavia Sparacino proposes treating modality and representation as separate design choices. A photograph and a caption can describe the same scene. The choice of search index can differ from the choice of retained evidence.

[OmniMemBench] (public arXiv manuscript, 2026) reports that caption indexing performed better overall in the four evaluated methods supporting both caption and raw-media indexing, while individual captions still omitted details needed for some questions.

**Additional architectural principle.** When a task depends on a particular representation, an authorized agent should be able to use it after storage, retrieval, and exchange, directly or by authorized reference. The system can choose its own search index.

**Proposed test.** Use the two synthetic graphs in the [spatial fixture](03-agent-use-cases-and-evaluation.md). Give both the same caption, “One edge unavailable,” but different blocked edges and graph identifiers. Score three outcomes separately.

1. **Preservation.** The receiving system retains the graph or can resolve its authorized reference, including node and edge identities and states.
2. **Discovery.** A query for `G1` or `G2` retrieves the requested graph and its applicable revision.
3. **Use.** The agent computes the expected valid route from `A` to `D` in each graph. Repeat after transfer. After revoking the recipient's only grant, access through the graph references and retrieval API is denied; deletion of stored copies requires a separate check.

## Human memory interface

Separate the inspection and control API from presentation. Provide authorized search, timeline, graph, evidence, and spatial views. Allow correction, suppression, revocation, and deletion requests. Show their actual outcomes and propagation status. Apply access controls to metadata and derived views as well as payloads.

## Scope

This proposal concerns externally managed memory. Implementations can choose their own databases, models, and interfaces. The [compatibility draft](04-ompi-compatibility.md) outlines work needed to evaluate exchange with OMP. The [research note](../../research/agent-memory-design-principles.md) explains the public evidence and the limits of these comparisons.

[LongMemEval]: https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html
[Personalize-then-Store]: https://arxiv.org/abs/2605.25535v2
[M³-Agent]: https://iclr.cc/virtual/2026/poster/10009685
[DejaVenu]: https://arxiv.org/abs/2612.06469
[A-Mem]: https://proceedings.neurips.cc/paper_files/paper/2025/hash/19909c36f51abc4856b4560aff3d36d6-Abstract-Conference.html
[Agent Workflow Memory]: https://proceedings.mlr.press/v267/wang25bx.html
[MemoryAgentBench]: https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html
[MEME]: https://arxiv.org/html/2605.12477v3
[meme-v3]: https://arxiv.org/html/2605.12477v3#S4.SS3
[ContextCite]: https://proceedings.neurips.cc/paper_files/paper/2024/hash/adbea136219b64db96a9941e4249a857-Abstract-Conference.html
[Zhang et al.]: https://doi.org/10.1145/3733816.3760750
[CIMemories]: https://proceedings.iclr.cc/paper_files/paper/2026/hash/9a2bcfaf383638e166162a25b6dff125-Abstract-Conference.html
[MemoryDojo]: https://arxiv.org/abs/2611.09721
[Portable Agent Memory]: https://arxiv.org/abs/2605.11032
[MemoryArena]: https://proceedings.mlr.press/v306/he26am.html
[OmniMemBench]: https://arxiv.org/abs/2611.41580v1
[3DLLM-Mem]: https://proceedings.neurips.cc/paper_files/paper/2025/hash/61f527a737e4ba61f3e10d6c3f0c4b55-Abstract-Conference.html
[HippoRAG]: https://proceedings.neurips.cc/paper_files/paper/2024/hash/6ddc001d07ca4f319af96a3024f6dbd1-Abstract-Conference.html
[HippoRAG 2]: https://proceedings.mlr.press/v267/gutierrez25a.html
[MemContract]: https://openreview.net/forum?id=BT1m6pIA81
[MGMem]: https://arxiv.org/abs/2611.33174
[PersistBench]: https://proceedings.mlr.press/v306/pulipaka26a.html
[AgentPoison]: https://proceedings.neurips.cc/paper_files/paper/2024/hash/eb113910e9c3f6242541c1652e30dfd6-Abstract-Conference.html
