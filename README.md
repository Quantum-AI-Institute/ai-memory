<p align="center">
  <img src="media/qai-banner.jpg" alt="Quantum AI Institute" width="100%">
</p>

<h1 align="center">AI Memory Foundations</h1>

<p align="center">
  <sup>&nbsp;</sup><br>
  <b>Toward a Shared Definition of AI Memory</b><br>
  Principles, definitions and use cases from the AI Memory Coalition, convened by the Quantum AI Institute.
</p>

<p align="center">
  <sup>&nbsp;</sup><br>
  <a href="paper/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/btn-paper-dark.svg">
    <img src="media/btn-paper-light.svg" alt="Read the paper">
  </picture></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/Quantum-AI-Institute/ai-memory/discussions/categories/use-cases"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/btn-usecase-dark.svg">
    <img src="media/btn-usecase-light.svg" alt="Share a use case">
  </picture></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://luma.com/s4wub54v"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/btn-rsvp-dark.svg">
    <img src="media/btn-rsvp-light.svg" alt="RSVP for the January 5 launch">
  </picture></a>
  <br><sup>&nbsp;</sup>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/stats-dark.svg">
    <img src="media/stats-light.svg" alt="50+ contributors, 30+ organizations, 12 working sessions from September to December, 7 use case categories" width="100%">
  </picture>
</p>

> **The paper is out, and we want to hear from you.** Where do you feel this pain in your own work? How would you build on it? [Share a use case](https://github.com/Quantum-AI-Institute/ai-memory/discussions/categories/use-cases) or [start a conversation](https://github.com/Quantum-AI-Institute/ai-memory/issues/new/choose).
>
> **January 5, 2027, 1 PM ET: public launch.** [RSVP on Luma](https://luma.com/s4wub54v).

<br>

## The problem

AI agents remember your preferences, their past decisions and what they promised you. But every memory system stores that experience in its own way, and the field has no shared answer to three basic questions.

**What is a memory? Who controls it? When may it be used?**

Here is what that looks like in practice. A customer is promised a credit on one call. On the next call, a different system remembers "credit" but can't tell whether it was promised or actually paid, so it gives the wrong answer. Multiply that across every agent, provider and handoff, and memory becomes hard to trust, hard to move, and hard for people to control.

<br>

## The paper at a glance

**A shared vocabulary.** Plain definitions of AI memory, a memory entity and a memory system, and the six people and parties involved: subject, principal, owner, agent, provider and overseer.

**What every memory needs to carry with it.** Where it came from, who is allowed to use it, and the say people keep over it, at every step: when it's captured, updated, combined, recalled and deleted.

**Real-world use cases.** Seven areas, from customer service to scientific research, each with what success looks like and what can go wrong, plus tests any team can run.

Written by people who build and deploy agent memory, across 12 working sessions from September to December 2026.

<details>
<summary><b>Read the abstract</b></summary>

> AI agents increasingly rely on memory to inform decisions and actions, yet the field lacks shared definitions of what a memory is, who controls it and when it may be used. That gap limits reliability, interoperability and human control. This paper reports a working vocabulary developed by the AI Memory Coalition, a group of practitioners who build and deploy agent memory, through 6 steering committee meetings and 6 working group sessions between September and December 2026. It defines AI memory, an AI memory entity and a memory system, focusing on information retained from experience outside model weights and managed through capture, update, consolidation, retrieval, and deletion. It distinguishes the roles of subject, principal, owner, agent, provider and overseer, and sets out guiding principles and goals covering beneficial behavior, protection and control, an open ecosystem and accountability. Use case categories connect the vocabulary to practical examples, proposed success criteria and key risks. The framework treats provenance, permissions and human control as requirements for memory interoperability and states what systems must preserve as experience is shared across agents and providers. The paper proposes tests that independent teams can run and reports no experimental results.

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/lifecycle-dark.svg">
    <img src="media/lifecycle-light.svg" alt="The AI memory lifecycle: capture, update, consolidation, retrieval, deletion" width="100%">
  </picture>
</p>

<br>

## How this fits with other work

This paper works one step before protocols and encodings. It defines the terms, and the properties a memory record must carry, so that specifications can be compared against a common list (§2.5). It builds on and cites the [Open Memory Protocol](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol), the W3C AI Agent Memory Interoperability Community Group, IETF drafts, NIST's AI Agent Standards Initiative and OWASP's work on agentic risks. How the coalition's protocol work relates to OMP is an open question it is working through (§9).

<br>

## Who wrote it

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/coalition-dark.svg">
    <img src="media/coalition-light.svg" alt="Cards for the authors, acknowledged contributors and coalition members, each with title and organization. The same list is in text below." width="100%">
  </picture>
</p>

**Authors** (alphabetical; cite as Abelson et al., 2026)<br>
Ari Abelson (OpenOrigins) · Chad Cloes (Intuit) · Charles Fan (MemVerge) · Shawkat Kabbara (Papr AI) · Vince Lynch (IV.AI) · William Lyon (Neo4j) · Vasilije Markovic (Cognee) · Rudraj Mehta (Mem0) · Manuel Meyer (Qdrant) · Philip Rathle (Neo4j) · Barry Ruffner (Intuit) · Flavia Sparacino (Sensing Places AI) · Ali Tore (RingCentral) · Yu Xu (MemVerge) · David H. Yang (Rensselaer Polytechnic Institute) · Kwiri Yang (Quantum AI Institute, convening author)

**Technical Chair:** Philip Rathle. **Vice Chairs:** Vasilije Markovic, Charles Fan, Vince Lynch.

**Acknowledged contributors**<br>
Asaf Ben Levy (Intuit) · Angela Chen (Quantum AI Institute) · Simon Hill (Evolve Foundation) · Ara Howard (Strata) · Amir Kabbara (Papr AI) · Sanjeev Rampal (Red Hat) · Nikhil Saralkar (Seurat Technologies) · Henry Shi (Anthropic) · Taranjeet Singh (Mem0) · Adam Taylor (Evolve Foundation) · Michael Tiffany (Fulcra Dynamics)

**AI Memory Coalition members**<br>
Arun Rao (NVIDIA) · Wen Shaw (Dropbox) · Robert Daland (Apple) · Daniel Chalef (Zep AI) · Jiquan Ngiam (MintMCP) · Stéphane Paquet (Dash API) · Roxane Fischer (Anyshift) · Zhamak Dehghani (Nextdata) · Suresh Pillai (TriNet) · Benjamin Kearns (Ferrosa AI) · Jean-Luis Caamaño (Ferrosa AI) · Shail Khiyara (SWARM Engineering) · Alex Calder (Coworker) · Michael Heinrich (0G) · Lior Weinstein (Masterkey AI)

<br>

## Get involved

1. **Share a use case.** Post what you're building and where memory breaks on the [use case board](https://github.com/Quantum-AI-Institute/ai-memory/discussions/categories/use-cases), and vote on others. The strongest cases shape the next edition, and contributors are credited.
2. **Help sharpen a definition.** [Open an issue](https://github.com/Quantum-AI-Institute/ai-memory/issues/new/choose) with the section and how you would improve it.
3. **Map your system.** Tell us which of the §6.3 properties your memory system can and can't carry.
4. **Join the conversation** on [Discord](https://discord.gg/PQ9pCkXYb) or [apply to the Technical Coalition](https://joinquantum.ai/apply). Star and watch this repo to follow what comes next.

Using an AI assistant? [Paste this prompt](docs/ask-your-agent.md). It reads the paper with you and drafts a post for you to review. Nothing is posted without your approval.

<br>

## About the Quantum AI Institute

[QAI](https://joinquantum.ai/) is a neutral institution that brings together technical leaders, companies, researchers and policymakers to build AI infrastructure together. AI Memory is the first of its five initiatives. See the [charter](CHARTER.md) for this initiative's mission and operating principles.

<br>

## Repository

```
paper/      the paper (PDF and LaTeX source)
media/      logos and graphics
CHARTER.md · CONTRIBUTING.md · README.md
```

<br>

## License

License to be confirmed.

<p align="center">
  <a href="https://joinquantum.ai/"><img src="media/qai-q.jpg" alt="Quantum AI Institute" width="72"></a>
</p>
