# Agentic AI Systems — Extra Checks

Apply this when the problem involves agents, LLMs, tools, workflows, LangGraph,
Temporal, DBOS, autonomous coding, research agents, or multi-agent systems.
Run these checks **before** recommending any agent, graph, vector DB, durable
engine, or memory.

## Questions to Ask

- Does this need an agent, or would a deterministic workflow work?
- Does this need multiple agents, or one agent with tools?
- Does this need a graph, or just a loop?
- Does this need persistence? Checkpointing? Replay?
- Does this need human approval?
- Does this need memory? Tool calling? Streaming?
- Does this need a separate planner? A reviewer? Subgraphs?
- Does this need a vector database?
- Does this need background execution?
- What stops infinite loops?
- What stops tool misuse?
- What makes output auditable?

## Guardrails (never recommend unless justified)

- **Never** recommend multi-agent design unless separate responsibilities and
  failure boundaries justify it.
- **Never** recommend vector databases unless retrieval over unstructured
  knowledge is required.
- **Never** recommend durable workflow engines unless long-running, resumable,
  or failure-recoverable execution is required.
- **Never** recommend LLM classification when deterministic rules are enough.
- **Never** recommend memory unless information must survive across sessions.

## Default bias

Start from the simplest agentic shape — a single loop with tools and explicit
stop conditions — and add structure (graphs, subagents, persistence, memory)
only when a constraint or failure mode demands it.
