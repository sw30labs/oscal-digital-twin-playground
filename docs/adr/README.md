# Architecture Decision Records

Retrospective ADRs for **oscal-digital-twin-playground** (package `oscal-digital-twin-lab`), written 2026-12-05 from `main` at 52cde81 after a full read of every tracked source file, config, test, fixture and doc, plus the git history (including `repostructure.md`, deleted in b321e7d). Images in `docs/` were not inspected.

Format: Title; Status; Context; Decision; Consequences (positive/negative); Alternatives considered; Evidence. Where the reason for a decision is not written down, it is labelled inferred and listed in [../assumptions.md](../assumptions.md).

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-simulated-oscal-digital-twin.md) | Model the system as a simulated OSCAL digital twin: SSP = intended state, YAML = actual state | Accepted (retrospective) |
| [0002](0002-oscal-dtl-props-mapping.md) | Map controls to config attributes with custom `oscal-dtl:*` props inside the SSP | Accepted (retrospective) |
| [0003](0003-deterministic-drift-detection.md) | Detect drift deterministically in code, outside the LLM | Accepted (retrospective) |
| [0004](0004-linear-langgraph-pipeline.md) | Orchestrate four agents as a fixed linear LangGraph pipeline | Accepted (retrospective) |
| [0005](0005-openai-gpt-4o-mini-temperature-zero.md) | Use OpenAI through langchain-openai, gpt-4o-mini by default, temperature 0, lazily created | Accepted (retrospective) |
| [0006](0006-prompted-json-tolerant-parsing.md) | Get LLM results as prompted JSON and parse them tolerantly with fallbacks | Accepted (retrospective) |
| [0007](0007-offline-degradation-without-api-key.md) | Degrade the LLM agents to placeholder output when no OpenAI key is set | Accepted (retrospective) |
| [0008](0008-llm-generated-oscal-fragments.md) | Have the LLM write OSCAL-like assessment-results and POA&M fragments, unvalidated | Accepted (retrospective) |
| [0009](0009-yaml-scenario-runner.md) | Run what-if scenarios as YAML change-sets layered over the base live config | Accepted (retrospective) |
| [0010](0010-streamlit-ui-heuristic-severity.md) | Provide a Streamlit UI with live toggles and a code-based severity heuristic | Accepted (retrospective) |
| [0011](0011-src-layout-hatchling-packaging.md) | Package as `oscal-digital-twin-lab` with hatchling, a src layout and an `oscal-dtl` console script | Accepted (retrospective) |
| [0012](0012-ci-smoke-tests-with-dummy-key.md) | Gate with a small GitHub Actions CI: CLI smoke tests, ruff on tests, dummy API key | Accepted (retrospective) |

## New ADRs

Copy the format above, take the next number (0013), and add a row to this table.
