# Multi-Agent Systems for Large Language Models

> A curated guide and resource list covering architectures, communication patterns, trade-offs, foundational papers, and open-source frameworks for LLM-based multi-agent systems.

Multi-agent systems (MAS) extend the capabilities of Large Language Models by coordinating multiple specialized agents to solve complex problems collaboratively. Rather than relying on a single monolithic prompt or model call to do everything at once, a multi-agent workflow breaks a task into distinct roles, shares context across agents, enables debate or verification, and synthesizes a final output.

## Contents

- [Why Multi-Agent Systems?](#why-multi-agent-systems)
- [Core Concepts](#core-concepts)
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

## Common Architectural Patterns

| Pattern | How It Works | Best For |
| :--- | :--- | :--- |
| **Sequential Pipeline** | Agent A → Agent B → Agent C in a fixed chain | Clear stage-by-stage workflows (draft → review → format) |
| **Orchestrator / Router** | A coordinator delegates sub-tasks to specialist agents and merges results | Multi-part queries requiring different tools or domains |
| **Debate / Critic Loop** | A generator produces an answer while a reviewer/critic challenges assumptions and errors | High-stakes reasoning, verification, and reducing blind spots |
| **Collaborative / Swarm** | Agents hand off tasks dynamically based on context and expertise | Open-ended exploration and adaptive problem-solving |

---

## Example Domain: Healthcare Triage & Case Review

Complex medical scenarios naturally mirror multi-agent collaboration because clinical decision-making rarely rests on a single viewpoint:

1. **Intake & History Agent:** Organizes patient symptoms, timeline, medications, and relevant background from raw notes.
2. **Differential & Evidence Agent:** Reviews potential conditions and surfaces relevant clinical considerations or guidelines.
3. **Risk & Contradiction Checker:** Flags missing information, red-flag symptoms, or conflicting details in the case history.
4. **Summary / Coordinator Agent:** Compiles a clear, structured overview for human clinician review.

> **Note:** AI multi-agent systems in healthcare are decision-support and workflow aids—qualified human clinicians remain essential for diagnosis, treatment, and patient care.

---

## Trade-Offs & Engineering Considerations

While multi-agent setups can improve output quality on complex tasks, they introduce real engineering costs:

- **Latency & Token Cost:** Multiple model turns multiply API calls, token usage, and response time.
- **Error Propagation:** An early hallucination or misinterpretation can be amplified if downstream agents treat it as ground truth.
- **Looping & Termination:** Unbounded agent-to-agent conversations can stall or burn budget without clear max-turn limits and exit criteria.
- **Observability:** Debugging multi-step handoffs requires logging agent inputs, outputs, tool calls, and state transitions.

---

## When to Use Single-Agent vs. Multi-Agent

- **Stick with a single agent (plus tools/RAG)** when the task is straightforward, latency-sensitive, or easily solved in one focused pass.
- **Adopt a multi-agent system** when distinct personas, adversarial review, parallel sub-tasks, or multi-step collaboration measurably improve accuracy and reliability.

---

## Curated Papers & Surveys

- [A Communication-Centric Survey of LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2502.14321) - Analyzes message passing, shared memory, and interaction protocols across multi-agent architectures.
- [A Survey on LLM-based Multi-Agent System: Recent Advances and New Frontiers in Application](https://arxiv.org/abs/2412.17481) - Reviews agent profiling, memory, communication protocols, and domain applications such as healthcare and software engineering.
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversations](https://arxiv.org/abs/2308.08155) - Establishes programmable conversation patterns for customizable, tool-using LLM agents.
- [Creativity in LLM-based Multi-Agent Systems: A Survey](https://aclanthology.org/2025.emnlp-main.1403/) - Examines collaborative ideation, evaluation benchmarks, and standardization for creative multi-agent workflows.
- [Large Language Model based Multi-Agents: A Survey of Progress and Challenges](https://arxiv.org/abs/2402.01680) - Categorizes multi-agent frameworks, orchestration efficiency, problem-solving, and world simulation benchmarks.
- [Multi-Agent Collaboration Mechanisms: A Survey of LLMs](https://arxiv.org/abs/2501.06322) - Categorizes communication topologies, coordination strategies, and collective decision-making in LLM agent teams.

---

## Open-Source Frameworks & Tooling

- [AG2 (formerly AutoGen)](https://github.com/ag2ai/ag2) - Community-maintained framework for multi-agent conversation patterns, tool use, and human-in-the-loop workflows.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Framework for orchestrating role-playing, autonomous AI agents working together on sequential and hierarchical tasks.
- [Google Agent Development Kit (ADK)](https://github.com/google/adk-python) - Code-first toolkit for building, evaluating, and deploying multi-agent workflows.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Graph-based orchestration runtime for stateful, cyclic multi-agent workflows with human-in-the-loop checkpoints.
- [MARTI](https://github.com/TsinghuaC3I/MARTI) - Framework combining centralized multi-agent interaction with distributed reinforcement learning (PPO, GRPO) and tree search.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Lightweight Python SDK for building multi-agent workflows with handoffs, guardrails, and tracing.
- [Strands Agents](https://github.com/strands-agents/sdk-python) - Model-driven SDK supporting multi-agent patterns, MCP tools, memory, guardrails, and tracing.

---
