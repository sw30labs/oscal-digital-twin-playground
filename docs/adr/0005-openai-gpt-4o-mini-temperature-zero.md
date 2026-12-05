# ADR 0005: Use OpenAI through langchain-openai, gpt-4o-mini by default, temperature 0, lazily created

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

Risk, mitigation and documentation steps need an LLM. Configuration comes from `.env` via python-dotenv.

## Decision

Each LLM agent builds `ChatOpenAI(model=OPENAI_MODEL, temperature=0)` on first use through a module-level `_get_llm()` (comment: "Lazy initialization to avoid import-time API key validation"). `OPENAI_MODEL` defaults to `gpt-4o-mini`; `OPENAI_EMBED_MODEL` (`text-embedding-3-small`) is configured but unused. `.env.example` documents the variables. The design note created the client at import time; the committed code switched to lazy creation before the first commit.

## Consequences

**Positive**

- Importing the package (CLI help, tests, Streamlit) never needs a key.
- Temperature 0 makes outputs as repeatable as the provider allows.
- Model is swappable by env var.

**Negative**

- Locked to OpenAI's API; no local or alternative provider path.
- Three separate client instances (one per agent).
- Unused embedding setting suggests RAG plans that are not present (A-006).

## Alternatives considered

- Import-time client creation - shown in repostructure.md @ cff358b, replaced in the committed code.
- Other providers - not considered in the evidence.

## Evidence

- src/oscal_dtl/config.py
- src/oscal_dtl/agents/risk.py, mitigation.py, documentor.py (_get_llm)
- .env.example
- pyproject.toml (langchain-openai dependency)
