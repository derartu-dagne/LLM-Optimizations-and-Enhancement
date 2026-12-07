
## Agent Memory

### 1. Introduction

Memory enables LLM agents to retain, retrieve, and use information across interactions. It helps agents maintain context, learn from previous experiences, and support tasks that require information over extended periods.

Unlike the context window, which holds information available in the current model input, an external memory system can store information for later retrieval.

### 2. Types of Agent Memory

#### 2.1 Short-Term Memory

Stores information needed during the current interaction or task.

Examples:
- Current user instructions.
- Recent conversation history.
- Intermediate task results.
- Current execution state.

#### 2.2 Long-Term Memory

Stores information that may be useful across multiple sessions or tasks.

Examples:
- User preferences.
- Previous task outcomes.
- Important facts.
- Reusable knowledge.

#### 2.3 Episodic Memory

Stores records of specific past experiences or events.

#### 2.4 Semantic Memory

Stores general facts, concepts, and relationships.

#### 2.5 Procedural Memory

Stores information about how to perform tasks, such as workflows, instructions, or learned procedures.

### 3. Memory Architecture

A typical agent memory system includes:

| Component | Function |
|---|---|
| Memory Storage | Stores information |
| Memory Encoding | Converts information into a suitable representation |
| Memory Retrieval | Finds relevant stored information |
| Memory Updating | Adds, modifies, or removes information |
| Memory Management | Controls memory relevance, size, and retention |

### 4. Memory Operations

1. **Capture:** Collect relevant information from interactions.
2. **Encode:** Convert information into a structured representation.
3. **Store:** Save information in an appropriate memory system.
4. **Retrieve:** Search for relevant information when needed.
5. **Update:** Modify memory based on new information.
6. **Forget:** Remove outdated, irrelevant, or unwanted information.

### 5. Memory Storage Technologies

| Technology | Application |
|---|---|
| In-Memory Storage | Temporary information storage |
| Relational Databases | Structured information storage |
| Vector Databases | Semantic similarity-based retrieval |
| Knowledge Graphs | Representing entities and relationships |
| Document Stores | Storing text and structured documents |

### 6. Memory Retrieval Approaches

- **Keyword Retrieval:** Finds information using matching terms.
- **Semantic Retrieval:** Uses embeddings to find conceptually similar information.
- **Hybrid Retrieval:** Combines keyword and semantic search.
- **Time-Based Retrieval:** Considers when information was stored.
- **Context-Aware Retrieval:** Uses the current task to identify relevant memories.

### 7. Key Challenges

- Memory scalability.
- Retrieval accuracy.
- Outdated or conflicting information.
- Redundant memory storage.
- Privacy and data protection.
- Context limitations.
- Memory update and forgetting strategies.

### 8. References

1. Park et al. (2023). [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442).
2. Packer et al. (2023). [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560).
3. Wang et al. (2024). [A Survey on Large Language Model Based Autonomous Agents](https://doi.org/10.1007/s11704-024-40231-1).


**Next:** [Agentic RAG](../06-Agentic-RAG/README.md)
