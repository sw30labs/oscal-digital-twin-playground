# ADR 0010: Provide a Streamlit UI with live toggles and a code-based severity heuristic

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The design note's second suggestion was a small Streamlit UI to toggle configs and watch drift. It shipped in the initial commit; b321e7d switched it to absolute imports so it runs via `streamlit run src/oscal_dtl/app.py`, fixed card text colour, and added a screenshot.

## Decision

`app.py` renders sidebar widgets for every live attribute (checkbox/number/text by type, marked against SSP expectations), recomputes drift through a temp YAML file on each rerun, and assigns display severity with a fixed rule: IA-2* or SC-28 -> high, other SC-* or IA-5* -> medium, else low. Tabs show drift, live config, SSP expectations, and a button that runs the full LLM pipeline. The UI never writes the live config file.

## Consequences

**Positive**

- Instant, offline feedback on drift without an LLM.
- Same drift engine as the CLI, so results agree.

**Negative**

- Heuristic severities can differ from the LLM severities shown by the CLI for the same drift.
- The "Run Full Pipeline" button calls `build_graph().invoke({})`, which reads the base live config file, not the toggled config on screen (finding; A-011).
- "Apply Scenario" builds a local changes dict and then calls `st.rerun()`, and nothing stores it in session state, so the applied scenario likely does not survive the rerun (finding from code reading, not run; A-012).
- Card HTML uses `unsafe_allow_html=True` with values from local files; fine for a local demo.

## Alternatives considered

- CLI only - the README still offers the CLI; the UI was added as an extra.
- Persist toggles to the live config - not done.

## Evidence

- src/oscal_dtl/app.py
- Commit b321e7d (absolute imports, CSS colour, docs/streamlit-ui.png)
- README.md (Streamlit UI)
