# ADR 0008: Have the LLM write OSCAL-like assessment-results and POA&M fragments, unvalidated

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The README promises "OSCAL-like assessment / POA&M fragments" as the final output of a cycle, i.e. the twin documenting its own findings.

## Decision

The Documentor prompt asks for minimal but "structurally valid" `assessment-results` and `plan-of-action-and-milestones` objects, allowing placeholder UUIDs ("uuid-xxx"). The result is stored as free-form dicts in `DocumentationUpdate` and printed (CLI `--verbose`, Streamlit). With no drift it emits fixed `compliant` / `none_required` stubs without calling the LLM. Nothing is validated against the OSCAL JSON schema or written back to disk.

## Consequences

**Positive**

- Shows the end-to-end idea (drift -> POA&M) with very little code.

**Negative**

- Output is not guaranteed to be valid OSCAL; placeholder UUIDs are explicitly invited. The CLI labels the output "(demo)" accordingly.
- The twin is never actually "updated" - fragments are not persisted or merged into the SSP.

## Alternatives considered

- Build fragments deterministically from DriftItems and validate with an OSCAL schema - not done; schema validation is listed as an oscal-agent-lab feature in the README comparison table.
- Persist fragments to files - not done.

## Evidence

- src/oscal_dtl/agents/documentor.py
- src/oscal_dtl/models.py (DocumentationUpdate)
- src/oscal_dtl/cli.py (--verbose output)
- README.md (Agent Pipeline, comparison table)
