# ADR 0012: Gate with a small GitHub Actions CI: CLI smoke tests, ruff on tests, dummy API key

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The project had no tests until 52cde81 (2026-02-23, "Add CI workflow and CLI smoke tests").

## Decision

`.github/workflows/ci.yml` runs on every push and pull request on ubuntu-latest with Python 3.11: `pip install -e .[dev]`, `ruff check tests`, `pytest -q`. It sets `OPENAI_API_KEY: test-key`. `tests/test_cli_smoke.py` has three tests: `--help` exits 0, `--json --skip-validation` with `build_graph` monkeypatched to a fake app returns parseable JSON, and a forced validation error returns 1 with "Configuration errors:" on stderr. No test touches the drift engine, SSP loader, scenarios or agents, and no test calls OpenAI.

## Consequences

**Positive**

- Cheap, network-free CI that guards the CLI contract.

**Negative**

- Core logic (expectation extraction, drift, scenario application) is untested, so the issues in ADR 0009/0010 are not caught.
- Ruff runs on tests only, not on src/.
- The only CI run on main (for 52cde81) is reported by GitHub as failed; the cause was not investigated tonight (unverified, A-015). Branch `main` has no protection, so CI is not a required check.

## Alternatives considered

- Full pipeline tests with recorded LLM responses - not done.
- Lint the whole package - not done.

## Evidence

- .github/workflows/ci.yml
- tests/test_cli_smoke.py
- Commit 52cde81
- `gh run list` output (main run for 52cde81: completed/failure; VulnOps PR #2 runs: success)
