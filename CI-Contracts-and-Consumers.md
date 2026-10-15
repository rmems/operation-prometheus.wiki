# CI Contracts and Downstream Consumers

Added in GH#76 (`23dc033`). `.github/workflows/ci.yml` runs on pushes to `main` and on PRs to `main` (`opened`, `synchronize`, `reopened`, `labeled`, `unlabeled`), with read-only permissions by default and PR runs cancelled when superseded. All jobs use Python 3.12. The three contract jobs are CPU-only and offline: no model download, Ollama daemon, GPU, network call, or token.

## Jobs

| Job | When | What it runs |
| --- | --- | --- |
| `lint` | push + PR | `ruff check scripts/` (ruff 0.11.12) |
| `test` | push + PR | `pytest -q` (exit 5, "no tests", is treated as pass) |
| `validate` | push + PR | `python scripts/validate_jsonl.py --strict-policy datasets/jsonl/*.jsonl` |
| `trajectory-contract` | push + PR | `pytest -q tests/test_v1_schema.py tests/test_bots_and_secrets.py`, then `python scripts/trajectory_contract.py` |
| `local-agent-contract` | push + PR | `python scripts/local_agent_contract.py` with `CUDA_VISIBLE_DEVICES=-1` and HF offline env vars |
| `consumer-contract` | push + PR | Checks out `rmems/agoge-forger` at `60e9afb`, installs `.github/requirements/consumer-contract.txt`, runs `python scripts/consumer_contract.py --out-dir reports/consumer-contract`, uploads the `consumer-contract-sidecars` artifact |
| `status-up-to-date` | PR | `scripts/build_status.py --check` (data-labeled extract PRs only prove the generator rebuilds) |
| `status-refresh` | push | Regenerates `STATUS.md` + `docs/source-repos/_index.md` and commits them as `github-actions[bot]` if stale |
| `shared-files-guard` | PR labeled `data` (not `pipeline`/`schema`) | Rejects edits to shared files (`STATUS.md`, `README.md`, `schemas/`, `scripts/lib/normalize.py`, workflows, …) |

`qodana_code_quality.yml` is a separate workflow. `.coderabbit.yaml` (GH#78) configures CodeRabbit reviews.

```mermaid
flowchart LR
    PR["PR / push to main"] --> L["lint"]
    PR --> T["test"]
    PR --> V["validate (strict policy)"]
    PR --> TC["trajectory-contract"]
    PR --> LA["local-agent-contract"]
    PR --> CC["consumer-contract"]
    LA --> N["Hermes fixtures → normalize_files()"]
    N --> X["export_observable_actions"]
    X --> CC
    CC --> AG["agoge_forger.datasets.normalize_row<br/>(pinned checkout)"]
    AG --> SC["sidecar JSON per fixture"]
```

## trajectory-contract

`scripts/trajectory_contract.py` checks v0/v1 schemas, fixture round-trips, unique IDs, SHA-256 references, license/policy, sourced actors, secrets, private URIs, local paths, and nonterminal positives, using helpers in `scripts/lib/ci_contracts.py` → `ci_io.py`, `ci_policy.py`, `ci_private_refs.py`. Schema v1 software records need validation evidence (a validation outcome, independent verifier outcome, validation/CI event, or event disposition).

## local-agent-contract

`scripts/lib/local_agent_contract.py:run_contract()` fails if a GPU is visible, then for each scenario in `tests/fixtures/local_agent/` (`accepted`, `unverified`, `verifier_failed`; each with `input.jsonl`, `run_manifest.json`, `model_admission.json`, `expect.json`) normalizes the trace, validates against the v1.1 schema, compares accepted/quarantined/rejected counts with `expect.json`, and checks hidden reasoning, cloud fallback, hashes and trainable-text privacy. It also checks that an admission-digest mismatch is caught.

## Observable-action export

`scripts/export_observable_actions.py <inputs…> --decision-report <report.json> --out <rows.jsonl>` converts **only accepted** v1.1 trajectories (ids from the normalizer report's `records[].status == "accepted"`) to Agoge chat rows:

- `{"messages": [{"role", "content"}, …], "_prometheus": {"source_trajectory_id", "event_timestamps"}}`
- roles: `tool_call` events → `tool`; actor `human` → `user`; `agent`/`bot` → `assistant`; `application` → `system`
- hidden reasoning is stripped; leftover hidden markup or private text raises an error; the set of canonical ids must equal the admitted set exactly.

## consumer-contract

`scripts/consumer_contract.py` loads every `tests/fixtures/consumer/*.jsonl` (messages, instruction/input/output, observable-action rows; `negative/future_leakage.jsonl` must fail) through Agoge Forger's `normalize_row`, rejects out-of-order event timestamps ("future-event leakage"), and writes `agoge.consumer-sidecar.v1` sidecars (`<stem>-<digest>.sidecar.json`). `reports/` is gitignored.

## Local equivalent (AGENTS.md)

```bash
ruff check scripts/
pytest -q
python scripts/validate_jsonl.py --strict-policy datasets/jsonl/*.jsonl
python scripts/trajectory_contract.py
python scripts/local_agent_contract.py
```

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0)*
