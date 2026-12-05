# ADR 0002: Map controls to config attributes with custom `oscal-dtl:*` props inside the SSP

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

Plain OSCAL SSPs describe control implementations in prose; there is no standard field that says "this control means attribute X must equal Y". The design note offered two options: tag statements with custom props, or later infer mappings with an LLM (repostructure.md @ cff358b, section 4.3).

## Decision

Each `by-components` entry in `control-implementation.implemented-requirements` carries three props: `oscal-dtl:component-id`, `oscal-dtl:attribute`, `oscal-dtl:expected`. `extract_expectations()` builds a map keyed by `(component_id, attribute)`, merges control IDs that share a key (e.g. IA-2 and IA-2(1) both map to `web-app.mfa_enabled`), and keeps the *first* expected value and description seen. Entries without component-id or attribute are skipped. Expected values are strings coerced to bool/int/float/str by `_parse_expected_value()`. Components also carry `oscal-dtl:component-id` (used by `get_component_map()`, which nothing calls). The implementation keys on the prop, not on `component-uuid` as the design note's sketch did.

## Consequences

**Positive**

- Stays inside OSCAL's extension mechanism (props), so the file is still an SSP shape.
- Mapping is explicit and auditable - no LLM guesswork in the compliance baseline.
- One attribute can evidence several controls.

**Negative**

- Only works for SSPs authored with these props; real oscal-content SSPs produce zero expectations (README roadmap: "Map more complex attributes from real OSCAL SSP examples").
- If two controls disagree on the expected value for the same key, the later one is silently ignored.
- The prop names use a bare `oscal-dtl:` prefix with no `ns` attribute; whether this validates against the OSCAL schema is unverified (A-004).
- Type coercion is guess-based: a string like "1.0" becomes a float, "TLS1.2" stays a string.

## Alternatives considered

- LLM-inferred mapping from implementation prose - mentioned as a later option in repostructure.md, not built.
- Separate mapping file outside the SSP - not considered in the evidence.

## Evidence

- data/ssp/demo-ssp.json (props on by-components and components)
- src/oscal_dtl/oscal_ssp_loader.py (extract_expectations, _parse_expected_value, get_component_map)
- repostructure.md at cff358b, section 4.3
