# ADR 0006: Get LLM results as prompted JSON and parse them tolerantly with fallbacks

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The agents need structured results (scores, severities, per-component actions, OSCAL-shaped dicts).

## Decision

Each prompt spells out an exact JSON shape. Responses are parsed by stripping a ```json or ``` fence if present and calling `json.loads`. On a parse error the code falls back instead of failing: Risk uses `overall_score=50.0` with the raw text as summary and no per-item severities; Mitigation puts the raw text in `narrative`; Documentor stores the raw text under `raw_text`. Risk maps severities back onto drift items by matching component+attribute (the design note matched by list index). LangChain structured-output / tool-calling is not used.

## Consequences

**Positive**

- A malformed response never crashes a run.
- Works with any chat model that can follow a JSON instruction.

**Negative**

- A parse failure silently yields a default risk score of 50, which looks like a real assessment.
- `overall_score` from the model is not clamped; a value above 100 would raise a pydantic validation error in `RiskAssessment` (inferred from models.py, unverified at runtime).
- No schema validation of the returned JSON beyond the pydantic models.

## Alternatives considered

- `with_structured_output` / function calling - not used (A-007).
- Fail fast on bad output - not chosen.

## Evidence

- src/oscal_dtl/agents/risk.py (fence stripping, 50.0 fallback, component/attribute matching)
- src/oscal_dtl/agents/mitigation.py
- src/oscal_dtl/agents/documentor.py
- repostructure.md at cff358b (index-based matching in the sketch)
