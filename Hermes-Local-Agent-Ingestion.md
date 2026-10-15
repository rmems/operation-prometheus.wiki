# Hermes Local-Agent Ingestion (Trajectory v1.1)

Added in GH#74 (`29c342c`). `scripts/normalize_hermes_trajectories.py` turns **deliberately supplied, bounded** local Hermes agent traces into canonical **trajectory v1.1** JSONL. It is a local-file tool: it does not start Hermes, pull models, or call any network service.

## CLI

```bash
python scripts/normalize_hermes_trajectories.py \
  --input <hermes-jsonl> \
  --run-manifest <manifest-json> \
  --model-admission <local_model_admission_v1 report> \
  --output <canonical-v1.1.jsonl> \
  --report <decision-report.json>
```

All five flags are required. Exit 0 after writing both files (the log line prints `accepted` / `quarantined` / `rejected` counts); exit 2 on file, OS, value, or runtime errors. Normalizer version: `hermes-normalize/0.1.0`; emitted `provider_id`: `hermes-agent`.

## Flow

```mermaid
flowchart LR
    T["Hermes JSONL trace"] --> N["normalize_files()<br/>scripts/lib/hermes_normalize.py"]
    RM["Run manifest JSON<br/>(schemas/hermes_run_manifest.schema.json)"] --> N
    AD["Admission report<br/>local_model_admission_v1"] --> N
    N --> B["hermes_binding: admission envelope,<br/>digest, cloud-fallback disproof"]
    N --> S["hermes_sanitize / hermes_safety:<br/>strip hidden reasoning, secrets, paths"]
    B --> D{"decision per run"}
    S --> D
    D -->|accepted| O["--output: canonical v1.1 JSONL"]
    D -->|"accepted / quarantined / rejected"| R["--report: decision report"]
    R --> X["export_observable_actions.py<br/>(accepted ids only)"]
```

## Schema v1.1

`schemas/trajectory_v1_1.schema.json` (`schema_version` `1.1` or `v1.1`). Required top-level fields: `schema_version`, `trajectory_id`, `trajectory_type` (`software` / `research`), `provider_id`, `source_id`, `collector_version`, `repository`, `license`, `collection_policy`, `terminal_disposition`, `execution`, `execution_provenance`, `events`, `artifacts`.

- `execution` requires `producer_completed` and `producer_partial` (JSON booleans copied from Hermes; execution metadata only).
- `execution_provenance` requires `run_id`, `session_id`, `task_id`, `raw_trace_id`, `producer`, `model`, `ollama`, `workspace`, `reasoning_retention`, `verifier`, `repository`, `input_sha256`, `admission_report_sha256`, `raw_trace_sha256`, `run_manifest_sha256`.
- `terminal_disposition` enum: `successful`, `failed`, `reverted`, `falsified`, `null`, `invalid`, `interrupted`, `inconclusive`.

Companion schemas: `schemas/hermes_raw_trace.schema.json`, `schemas/hermes_run_manifest.schema.json`.

## Success comes from the verifier, not Hermes

`terminal_disposition` is set only from the independent verifier in the frozen run manifest (identity distinct from the producer, version, outcome, exact run/session/task/raw-trace subject, and at least one artifact whose content matches its declared SHA-256):

| Verifier outcome | `terminal_disposition` |
| --- | --- |
| pass / successful / verified | `successful` |
| fail / failed / error | `failed` |
| interrupted / timeout / incomplete | `interrupted` |
| missing / null / unknown | run quarantined as unverifiable |

A run with Hermes `completed=true` and a failing verifier is a **failed** trajectory. In strict validation, v1.1 records also go through `false_success_errors` (`scripts/lib/ci_policy.py`).

## Fail-closed rules

- Hidden reasoning (`<think>…</think>` and keys such as `reasoning`, `hidden_reasoning`, `thinking`, `thought`, case-folded) is stripped before emit and the policy is recorded on `execution_provenance.reasoning_retention`; anything left after stripping rejects the record.
- Duplicate JSON keys, duplicate run identities, malformed/truncated/empty JSONL, manifest or admission errors, secret/credential or home-path leakage, admission-digest mismatch, and output/input collisions (hard links included) never become accepted rows.
- The admission report must be `local_model_admission_v1`, `decision: accepted`, empty `reasons`, a valid `evidence_digest`, and its SHA-256 must equal the manifest's `admission_report_sha256`. See [Local Model Admission](Local-Model-Admission).
- Output is canonical sorted JSON, UTF-8, explicit LF; the same frozen inputs give byte-identical output and report.

## Custody

Only small synthetic fixtures (`tests/fixtures/hermes/`, `tests/fixtures/local_agent/`), canonical v1.1 JSONL, and decision reports may be committed. Raw Hermes session dumps, Ollama prompt caches, and verifier working trees stay outside Git (for example under `$PROMETHEUS_DATA_ROOT/hermes/raw/`). In-repo docs: `docs/hermes-raw-trace-custody.md`, `docs/hermes-reasoning-retention.md`.

## Code map

| File | Role |
| --- | --- |
| `scripts/normalize_hermes_trajectories.py` | CLI |
| `scripts/lib/hermes_normalize.py` | `normalize_files()`, per-run decisions, atomic write of output + report |
| `scripts/lib/hermes_binding.py` | Manifest/admission binding, fallback disproof |
| `scripts/lib/hermes_output.py` | v1.1 record construction (`NORMALIZER_VERSION`, `PROVIDER_ID`) |
| `scripts/lib/hermes_sanitize.py`, `hermes_safety.py`, `hermes_json.py` | Hidden-reasoning stripping, secret/path checks, strict JSON parsing |
| `tests/test_hermes_normalize_core.py`, `_edges.py`, `_policy.py`, `tests/test_trajectory_v1_1_schema.py` | Tests |

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0)*
