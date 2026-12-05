# ADR 0007: Degrade the LLM agents to placeholder output when no OpenAI key is set

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

PR #1 ("Handle missing OpenAI key in offline mode", branch codex/review-project-for-bugs, commit 8e218bf, merged in 2d5b33e on 2025-12-06) addressed what happened when the pipeline ran without a key.

## Decision

Risk, Mitigation and Documentor each check `OPENAI_API_KEY` first. Without it, Risk returns score 0.0 with a "skipped" summary and the unassessed drift items; Mitigation returns a "skipped" narrative and no actions; Documentor returns `{"status": "llm_disabled"}` fragments. TwinSync still runs.

## Consequences

**Positive**

- The graph can run end to end offline, so drift is visible without a key.

**Negative**

- A score of 0.0 offline reads as "no risk" even when drift exists.
- The two entry points are inconsistent with this: the CLI's `validate_config()` still exits with code 1 when the key is missing unless `--skip-validation` is passed, and the Streamlit pipeline tab refuses to run without a key. So the offline path is reachable from the CLI only with that flag (finding; see A-008).

## Alternatives considered

- Fail when the key is missing - the earlier behaviour (the client would error on first call, inferred from the pre-8e218bf code).
- Use a local model as the offline fallback - not considered.

## Evidence

- Commit 8e218bf, merge 2d5b33e (PR #1)
- src/oscal_dtl/agents/risk.py, mitigation.py, documentor.py
- src/oscal_dtl/config.py (validate_config)
- src/oscal_dtl/cli.py (--skip-validation)
- src/oscal_dtl/app.py (render_pipeline_tab)
