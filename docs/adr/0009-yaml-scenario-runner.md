# ADR 0009: Run what-if scenarios as YAML change-sets layered over the base live config

## Status

Accepted, retrospective, inferred 2026-12-05

Reviewed from `main` at 52cde81. Anything marked *inferred* is not written down in the repo and is logged in [docs/assumptions.md](../assumptions.md).

## Context

The design note's roadmap asked for a scenario runner for what-if config changes; it was built in the initial commit and ticked off in the README roadmap.

## Decision

A scenario file has `name`, `description` and a `changes` list of `{component, attribute, value}`. `scenario_runner.apply_scenario()` deep-copies the base live config, applies the changes (creating components if needed), writes the result to a temp YAML file and runs `calculate_drift(live_path=...)`. `--compare` prints a table of drift counts; `--json` emits machine output; `--full` additionally runs the LangGraph pipeline by temporarily reassigning `config.LIVE_CONFIG_PATH`. Five scenarios ship in `data/scenarios/`.

## Consequences

**Positive**

- Scenarios are data, not code; easy to add more.
- The base fixture is never modified.

**Negative**

- Scenarios are applied on top of an already-drifted base, so their drift counts include the base drift (e.g. TLS and password-length drift appear in the MFA scenario).
- `--full` most likely does not run the pipeline on the scenario: `twin_engine` imports `LIVE_CONFIG_PATH` by value, so reassigning `config.LIVE_CONFIG_PATH` does not change the default used inside `calculate_drift()` (finding from code reading, not run; A-009).
- `data/scenarios/encryption_disabled.yaml` repeats the `attribute`/`value` keys in one list item; PyYAML keeps the last pair, so the `encrypted_at_rest: false` change is dropped and only `connection_encryption: false` applies (A-010).
- README examples use `scenarios/...` paths in the epilog vs `data/scenarios/...` in the README body.

## Alternatives considered

- Mutate the live config file in place - avoided by design (temp file).
- Pass the scenario config through graph state - not done (see ADR 0004).

## Evidence

- src/oscal_dtl/scenario_runner.py
- data/scenarios/*.yaml
- README.md (Scenario Runner, Roadmap)
- repostructure.md at cff358b (closing suggestions)
