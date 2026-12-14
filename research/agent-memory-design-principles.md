# Public research informing the agent-memory proposal

Original proposal submitted 11 December 2026 · Background reading and proposed evaluation choices

This note supports the proposed design principles, architecture, and experiments. It draws on public research. It does not establish conformance, reproduce benchmark results, or imply endorsement by the cited authors. A result on one benchmark is evidence about the evaluated tasks and systems, not a universal guarantee.

## Retention, retrieval, and action

[LongMemEval](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html) (ICLR 2025) separates indexing, retrieval, and reading. [MemoryArena](https://proceedings.mlr.press/v306/he26am.html) (ICML 2026) evaluates later actions that depend on earlier interactions. Together they motivate separate scores for the evidence retrieved and the action taken. [Personalize-then-Store](https://arxiv.org/abs/2605.25535v2) (public revised manuscript, 2026) studies which material is useful for a particular user's future tasks; selection quality should be measured separately from permission to retain it.

## Organization and revision

[A-Mem](https://proceedings.neurips.cc/paper_files/paper/2025/hash/19909c36f51abc4856b4560aff3d36d6-Abstract-Conference.html) (NeurIPS 2025) explores linked and evolving notes. [Agent Workflow Memory](https://proceedings.mlr.press/v267/wang25bx.html) (ICML 2025) derives reusable routines. [HippoRAG](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6ddc001d07ca4f319af96a3024f6dbd1-Abstract-Conference.html) (NeurIPS 2024) and [HippoRAG 2](https://proceedings.mlr.press/v267/gutierrez25a.html) (ICML 2025) motivate evaluating both multi-hop evidence composition and ordinary factual lookup.

[MemoryAgentBench](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html) (ICLR 2026) covers selective forgetting, retrieval, test-time learning, and long-range understanding. [MEME](https://arxiv.org/html/2605.12477v3) (public revised manuscript, 2026) diagnoses failures to update dependent answers even when the relevant material was stored. [MemContract](https://openreview.net/forum?id=BT1m6pIA81) (NeurIPS 2026) motivates checking preconditions and postconditions for mutable memory operations. These studies support testing correction and removal beyond a single retrieval score; a behavioral probe alone does not establish physical deletion of every copy.

## Multimodal and spatial memory

[M³-Agent](https://iclr.cc/virtual/2026/poster/10009685) (ICLR 2026), [3DLLM-Mem](https://proceedings.neurips.cc/paper_files/paper/2025/hash/61f527a737e4ba61f3e10d6c3f0c4b55-Abstract-Conference.html) (NeurIPS 2025), and [DejaVenu](https://arxiv.org/abs/2612.06469) (arXiv, 2026) examine memory built from perception and spatial experience. [OmniMemBench](https://arxiv.org/abs/2611.41580v1) (public arXiv manuscript, 2026) distinguishes failures in representation, retrieval, and reading of media. These works motivate preserving native evidence while allowing a different search representation. They do not demonstrate that the graph-transfer tests proposed here already pass.

## Inspection, privacy, and poisoning

[MGMem](https://arxiv.org/abs/2611.33174) (arXiv, 2026) retains original dialogue episodes in retrieval. [ContextCite](https://proceedings.neurips.cc/paper_files/paper/2024/hash/adbea136219b64db96a9941e4249a857-Abstract-Conference.html) (NeurIPS 2024) studies attribution to supplied context. [Zhang et al.](https://doi.org/10.1145/3733816.3760750) (ACM HAIPS 2025) study users' privacy perceptions and desire to manage memory. These address different questions: locating a source, estimating influence, and supporting user control should have separate checks.

[CIMemories](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9a2bcfaf383638e166162a25b6dff125-Abstract-Conference.html) (ICLR 2026) and [PersistBench](https://proceedings.mlr.press/v306/pulipaka26a.html) (ICML 2026) motivate evaluating information use across contexts. [AgentPoison](https://proceedings.neurips.cc/paper_files/paper/2024/hash/eb113910e9c3f6242541c1652e30dfd6-Abstract-Conference.html) (NeurIPS 2024) and [MemoryDojo](https://arxiv.org/abs/2611.09721) (arXiv, 2026) motivate tracing malicious content from ingestion through later retrieval and action.

## Transfer between implementations

[Portable Agent Memory](https://arxiv.org/abs/2605.11032) (arXiv, 2026) proposes transfer with provenance and scoped disclosure. The [public OMP specification](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/blob/287e1df787f98d8b415f0a355876b06a1848a053/SPEC.md) provides the pinned exchange baseline for this proposal. Neither is evidence that our proposed adapter preserves every meaning or restriction. That requires independent implementations, explicit mappings, and executable tests.
