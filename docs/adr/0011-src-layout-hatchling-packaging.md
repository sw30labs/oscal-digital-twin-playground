# ADR 0011: Package as `oscal-digital-twin-lab` with hatchling, a src layout and an `oscal-dtl` console script

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The project needs to be installable for the CLI, the scenario runner and the Streamlit app.

## Decision

pyproject.toml uses hatchling, packages `src/oscal_dtl`, requires Python >=3.10, declares open-ended `>=` dependency floors (langgraph, langchain, langchain-openai, langchain-community, pydantic 2, pyyaml, python-dotenv, streamlit, plotly), a `dev` extra (pytest, pytest-asyncio, ruff) and the console script `oscal-dtl = oscal_dtl.cli:main`. Ruff: line length 100, rules E/F/I/W with E501 ignored. The README quickstart uses a conda env `oscal-twin` on Python 3.11 and `pip install -e .`. The repo is public with an Apache-2.0 LICENSE file (commit 1711d5a).

## Consequences

**Positive**

- Standard editable install; CI and local use the same metadata.

**Negative**

- License metadata conflicts: pyproject says `license = "MIT"` and an MIT classifier, while LICENSE and the README badge say Apache-2.0 (A-013).
- Dependency floors only, no lock file; an open VulnOps PR (#2, branch vulnops/pin-20261104, touches pyproject.toml) proposes pinning.
- `plotly` and `langchain-community` are declared but not imported anywhere in src/ (A-014).
- README says Python 3.11+, pyproject says >=3.10.

## Alternatives considered

- requirements.txt - mentioned as an option in repostructure.md ("pyproject.toml # or requirements.txt"), pyproject chosen.
- Pinned dependencies - not chosen so far.

## Evidence

- pyproject.toml
- LICENSE (commit 1711d5a)
- README.md (badges, Quickstart, License)
- Open PR sw30labs/oscal-digital-twin-playground#2
