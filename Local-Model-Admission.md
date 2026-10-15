# Local Model Admission

Added in GH#75 (`f7977e8`), tightened in GH#84 (`58ffcb3`). Linear RM-1347. Before a locally served model (for example an Ollama-served Hermes weight) may produce trajectories, `scripts/verify_local_model_admission.py` must admit it. The gate is fail-closed: each candidate is `accepted`, `quarantined` (incomplete evidence) or `rejected` (contradictory evidence), with machine-readable reason codes. Rejected wins over quarantined.

## CLI

```bash
# Offline, recorded probe (what CI and AGENTS.md use)
python scripts/verify_local_model_admission.py \
  --admissions <candidates.jsonl> --rights <rights.json> \
  --probe <ollama_probe.json> --out <report.json> \
  [--inputs-manifest <manifest.json>] [--diagnostics <bundle.json>] [--check]

# Live probe, loopback only
python scripts/verify_local_model_admission.py \
  --admissions <candidates.jsonl> --rights <rights.json> \
  --live [--endpoint http://127.0.0.1:11434] --out <report.json>
```

| Flag | Meaning |
| --- | --- |
| `--admissions` (required) | JSONL with **exactly one** candidate; zero or several fail with exit 2 |
| `--rights` (required) | Frozen rights evidence (SPDX id or `LicenseRef-*` with a terms-text SHA-256) |
| `--probe` | Recorded Ollama probe; required unless `--live` |
| `--live` / `--endpoint` | Query `/api/version`, `/api/tags`, `/api/show` on a canonical loopback URL; mutually exclusive with `--probe`; proxies disabled, redirects refused |
| `--inputs-manifest` | Bind every frozen input file by SHA-256 |
| `--out` (required) | Singular `local_model_admission_v1` report; may not collide with an input (symlinks and hard links included) |
| `--diagnostics` | Optional aggregate bundle (`closed`, `counts`, `decisions[]`, `license_families`, `evidence_digests`, `bundle_errors`) |
| `--check` | Compare against an existing `--out` instead of rewriting |

Exit codes: **0** report closed (candidate accepted); **1** evaluated but quarantined/rejected, or inputs manifest disagreed; **2** input/usage error.

## Flow

```mermaid
flowchart TD
    C["--admissions (1 candidate)"] --> E["evaluate_admission()<br/>scripts/lib/model_admission.py"]
    RT["--rights"] --> E
    P["--probe file or --live loopback"] --> E
    E --> F["check_fields: config, endpoint,<br/>envelope, unsanitized strings"]
    E --> PR["check_probe: digest, quantization,<br/>runtime, license text vs terms_sha256"]
    E --> RI["check_rights: SPDX / LicenseRef + terms digest"]
    F --> DS{"rejected? quarantined? else accepted"}
    PR --> DS
    RI --> DS
    DS --> OUT["--out report + evidence_digest"]
    OUT --> H["Hermes normalizer binds its SHA-256"]
```

## The report (`schemas/local_model_admission.schema.json`)

Fields: `model {name, tag, ollama_digest, quantization, upstream_revision}`, `runtime {name, version, endpoint}`, `rights {identifier, terms_source, terms_sha256}`, `provider {name: "hermes-agent", config}`, `probe {timestamp, endpoint}`, plus `schema_version`, `decision`, `reasons`, `cloud_fallback_allowed`, `fallback_evidence`, `input_digests`, `evidence_digest` (SHA-256 of the report without that field). An `accepted` report must have every mandatory field set, empty `reasons`, literal `cloud_fallback_allowed: false` with coherent `fallback_evidence`, a canonical loopback endpoint (`127.0.0.1`, `localhost` or `[::1]`), and a closed, sanitized provider config with `no_cloud: true`.

## GH#84 changes

- Terms binding: when `/api/show` returns full license text, its SHA-256 must equal the frozen `terms_sha256`; a bare SPDX / `LicenseRef-*` id still matches directly. Long or multi-line license text without a valid frozen digest is rejected as `probe_license_conflict`.
- Live responses go through the same strict parser as frozen files (duplicate keys and non-finite numbers such as `1e999` rejected).

## Reason codes

The full lists are in `docs/local-model-admission.md` (rejection, quarantine, and envelope/integrity groups), for example `endpoint_not_loopback`, `cloud_fallback_not_disproven`, `terms_digest_mismatch`, `probe_quantization_mismatch` (reject); `license_unknown`, `probe_evidence_missing`, `digest_missing` (quarantine); `candidate_unknown_fields`, `inputs_manifest_mismatch`, `no_candidates` (envelope).

## Code map

| File | Role |
| --- | --- |
| `scripts/verify_local_model_admission.py` | CLI, single-candidate check, output collision guard |
| `scripts/lib/model_admission.py` | `evaluate_admission`, disposition, report and bundle |
| `scripts/lib/model_admission_check_fields.py`, `_check_probe.py`, `_check_rights.py` | Reason-code checks |
| `scripts/lib/model_admission_evidence.py`, `_rights.py`, `_rights_expr.py`, `_report.py` | Evidence parsing, SPDX expressions, report validation |
| `tests/test_local_model_admission.py`, `_failclosed.py`, `tests/test_verify_local_model_admission_cli.py` | Tests; fixtures in `tests/fixtures/local_model_admission/` |

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0)*
