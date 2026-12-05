# ADR 0001: Model the system as a simulated OSCAL digital twin: SSP = intended state, YAML = actual state

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The project sets out to make a small, runnable version of the NIST CSWP 53 (draft) idea of OSCAL-backed digital twins with agents for continuous assurance (README.md, repo description). The original design note `repostructure.md` (added in cff358b, removed in b321e7d) describes the core loop: an OSCAL System Security Plan is the declared state, a simple config file is the actual state, and agents compare them.

## Decision

Treat an OSCAL SSP (`data/ssp/demo-ssp.json`) as the twin's intended state and a hand-written YAML file (`data/live_state/live-config-1.yaml`) as the observed state of a three-component demo system (`web-app`, `database`, `idp`). There is no connection to any real system; "live" state is a fixture file. The project lives in its own repository as a sibling of `oscal-agent-lab` rather than inside it (README "Relationship to oscal-agent-lab").

## Consequences

**Positive**

- Fully reproducible demo: the same inputs always give the same drift list.
- No credentials or infrastructure needed to show the concept.
- Keeps the twin idea separate from the RAG / profile work in oscal-agent-lab.

**Negative**

- Nothing is actually monitored; "continuous monitoring mode" is still an unchecked roadmap item (README).
- The demo SSP is hand-crafted, not taken from `usnistgov/oscal-content`, even though the README stack lists those examples (see A-003).

## Alternatives considered

- Read real system state (cloud APIs, config management) - not done; the design note calls the project a "toy version" (repostructure.md @ cff358b).
- Build it inside oscal-agent-lab - README lists shared catalogs/RAG as *future* integration, so separation looks deliberate (inferred, A-001).

## Evidence

- README.md (intro, Architecture, Relationship to oscal-agent-lab, Roadmap)
- repostructure.md at cff358b (design note, deleted in b321e7d)
- data/ssp/demo-ssp.json, data/live_state/live-config-1.yaml
- src/oscal_dtl/config.py (DEMO_SSP_PATH, LIVE_CONFIG_PATH)
- Commits cff358b (Initial Commit), b321e7d (update)
