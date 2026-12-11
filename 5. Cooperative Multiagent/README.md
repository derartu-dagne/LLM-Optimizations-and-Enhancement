#  Multi-Agent Systems for Large Language Models [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated guide and resource list covering architectures, communication patterns, trade-offs, foundational papers, and open-source frameworks for LLM-based multi-agent systems.

Multi-agent systems (MAS) extend the capabilities of Large Language Models by coordinating multiple specialized agents to solve complex problems collaboratively. Rather than relying on a single monolithic prompt or model call to do everything at once, a multi-agent workflow breaks a task into distinct roles, shares context across agents, enables debate or verification, and synthesizes a final output.

## Contents

- [Why Multi-Agent Systems?](#why-multi-agent-systems)
- [Core Concepts](#core-concepts)
- [Architecture Overview](#architecture-overview)
- [Common Architectural Patterns](#common-architectural-patterns)
- [Example Domain: Healthcare Triage & Case Review](#example-domain-healthcare-triage--case-review)
- [Trade-Offs & Engineering Considerations](#trade-offs--engineering-considerations)
- [When to Use Single-Agent vs. Multi-Agent](#when-to-use-single-agent-vs-multi-agent)
- [Curated Papers & Surveys](#curated-papers--surveys)
- [Open-Source Frameworks & Tooling](#open-source-frameworks--tooling)
- [Contributing](#contributing)

---

## Why Multi-Agent Systems?

Single-LLM workflows often struggle when a problem requires:
- **Multiple perspectives or domain expertise** (e.g., clinical, legal, financial, or security viewpoints)
- **Iterative critique and error checking** before finalizing an answer
- **Task decomposition** across distinct sub-goals, tools, or data sources
- **Long-horizon reasoning** where cramming everything into one context degrades focus or reliability

By distributing responsibilities across dedicated agents, teams can evaluate trade-offs, catch blind spots earlier, and produce more thorough, structured decisions.

---

## Core Concepts

- **Agent Roles & Specialization:** Each agent is given a focused system instruction, persona, toolset, or objective (for example: *Researcher*, *Critic*, *Planner*, or *Synthesizer*).
- **Communication & State Sharing:** Agents pass structured messages, intermediate findings, or shared memory/state so downstream agents can build on prior work.
- **Coordination & Control Flow:** Workflows can be orchestrated sequentially, hierarchically (via a manager/router agent), or via iterative peer review/debate loops until a stop condition or consensus is reached.
- **Aggregation & Decision Making:** A final aggregator, lead agent, or decision rule combines outputs, resolves conflicts, and formats the result.

---

