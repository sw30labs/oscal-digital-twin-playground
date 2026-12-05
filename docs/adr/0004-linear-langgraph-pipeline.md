# ADR 0004: Orchestrate four agents as a fixed linear LangGraph pipeline

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The concept calls for several agent roles (sync, risk, mitigation, documentation). The design note chose LangGraph for multi-agent orchestration (repostructure.md @ cff358b, section 5).

## Decision

`graph.build_graph()` compiles a `StateGraph(TwinState)` with edges START -> twin_sync -> risk -> mitigation -> documentor -> END. `TwinState` is a `TypedDict(total=False)` with four keys (drift, risk_assessment, mitigation_plan, documentation_update); each node returns only the keys it fills. Every caller invokes it with an empty state `{}`; inputs are not passed through state but read by `calculate_drift()` from module-level paths.

## Consequences

**Positive**

- Simple to follow and matches the README architecture diagram one-to-one.
- Each node is a plain function, easy to replace or monkeypatch (tests patch `cli.build_graph`).

**Negative**

- No branching, retries, checkpointing or human-in-the-loop, although LangGraph supports them.
- Because input paths are not part of the state, callers cannot point a graph run at a different config without mutating globals - which is the root of the scenario-runner and Streamlit issues in ADR 0009 and ADR 0010.
- `run_twin_cycle()` in graph.py duplicates what the CLI does and is not called anywhere.

## Alternatives considered

- Single LLM call or plain sequential Python - not discussed; LangGraph was the stated choice from the start.
- Conditional edges (e.g. skip LLM steps when there is no drift) - handled inside nodes instead.

## Evidence

- src/oscal_dtl/graph.py
- src/oscal_dtl/agents/__init__.py
- README.md Architecture diagram
- repostructure.md at cff358b, section 5
