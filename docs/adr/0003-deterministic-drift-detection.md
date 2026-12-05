# ADR 0003: Detect drift deterministically in code, outside the LLM

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The pipeline mixes rule-like checks (is MFA on?) with judgement (how bad is it?). The README notes drift detection works without an API key.

## Decision

`twin_engine.calculate_drift()` loads the SSP expectations and the live YAML and emits a `DriftItem` for every expectation whose observed value is not `==` the expected value. A missing component or attribute gives `observed=None` and counts as drift. Live attributes with no expectation are ignored. The TwinSync graph node is a thin wrapper with no LLM call. Defaults come from `config.DEMO_SSP_PATH` / `LIVE_CONFIG_PATH`, overridable by arguments.

## Consequences

**Positive**

- Drift list is reproducible and testable without network access.
- LLM cost and nondeterminism are confined to the later, interpretive steps.

**Negative**

- Strict equality only: `tls_version: TLS1.3` would be flagged as drift against an expected `TLS1.2` even though the SSP text says "TLS 1.2 or higher" (inferred from code; A-005).
- Type mismatches count as drift (e.g. expected int 12 vs a YAML string "12").

## Alternatives considered

- Let the LLM compare states - rejected implicitly; the design note already put comparison in `twin_engine.py` (repostructure.md @ cff358b, 4.4).
- Rich comparators (>=, ranges, sets) - not implemented.

## Evidence

- src/oscal_dtl/twin_engine.py (load_live_state, calculate_drift)
- src/oscal_dtl/agents/twin_sync.py
- src/oscal_dtl/models.py (DriftItem, LiveState)
- README.md note: "Drift detection works without an API key"
