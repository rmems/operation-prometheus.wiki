<!-- Added by KAI in the 2026-09-16 wiki refresh; grounded in schemas/trajectory_v1.schema.json @ main ecf551e -->

# Trajectory v1 Schema

**Status:** defined in `schemas/trajectory_v1.schema.json` (GH#59, 2026-08); **evidence anchor** required per event since GH#70 (2026-09-16).

Trajectory v1 is the **lossless, event-sourced** trajectory format and provenance envelope. PR Trajectory v0 ([Trajectory JSON Schema](Trajectory-JSON-Schema)) remains for the v0 extract line; v1 is the forward format emitted by the inventory-driven event collector ([Event Collector](Event-Collector)).

## Design

An append-only **event log** plus a provenance envelope — every trajectory is a sequence of auditable events, each carrying its own evidence anchor, rather than a summarized record.

| Property | Role |
|----------|------|
| `schema_version` | Schema identifier (required) |
| `trajectory_id` | Stable trajectory id (required) |
| `trajectory_type` | `"software"` or `"research"` (required) |
| `provider_id`, `source_id` | Provenance of the producing pipeline (required) |
| `collector_version` | Collector that emitted the record (required; currently `0.6.0`) |
| `repository` | Source repo in `owner/repo` form (required) |
| `license` | Source license string (required) |
| `provenance` | Free-form provenance detail |
| `collection_policy` | Policy under which the record was collected (required) |
| `takedown_state` | Takedown/redaction state |
| `terminal_disposition` | `"successful"`, `"failed"`, `"reverted"`, `"falsified"`, `"null"`, `"invalid"`, `"interrupted"`, `"inconclusive"` (required) |
| `evidence_quality` | Aggregate evidence-quality signal |
| `artifacts` | Artifact list (required) |
| `events` | The event log (required) |
| `lineage` | Record lineage |
| `software_payload`, `research_payload` | Type-specific payloads |

## Event shape

Each event carries:

| Field | Role |
|-------|------|
| `event_id` | Stable event identifier |
| `timestamp` | Event time |
| `actor` | Who acted (human, bot, agent) |
| `event_type` | Event kind |
| `code_state` | Git object ids: `commit_oid`, `base_oid`, `head_oid`, `tree_oid`, `before_blob`, `after_blob` |
| `evidence_references` | List of evidence URLs |
| `disposition` | Per-event outcome |
| `content` | Event content |

## Evidence anchor (GH#70)

Closes the v1 fabrication loophole where an event could validate with empty artifacts, no evidence URLs, and no code-state git OID. **Every event must have at least one of:**

- a **non-empty `evidence_references`** URL list, or
- a **hex git object id** in `code_state` (`commit_oid` / `base_oid` / `head_oid` / `tree_oid`, or `before_blob` / `after_blob`).

`scripts/validate_jsonl.py` enforces this; strict policy rejects the same gap. See the fixtures under `tests/fixtures/v1/` (`empty_research_payload.jsonl`, `missing_snapshot.jsonl`, `research_no_disposition.jsonl`).

## Emitting v1

`scripts/collect_pr_records.py` emits v1 records in inventory-driven mode (`--inventory … --snapshots`); see [Event Collector](Event-Collector). Validation via `scripts/validate_jsonl.py`.

## Migrating v0 extracts (GH#71)

`scripts/migrate_v0_to_v1.py` converts `pr_trajectory_v0` JSONL into v1 envelopes (tool version `migrate-v0-to-v1/0.2.1`, `collection_policy` `migrated-from-pr_trajectory_v0`, import event type `v0_envelope_import`):

```bash
python scripts/migrate_v0_to_v1.py --out /tmp/corinth-canal-v1.jsonl \
  [--report /tmp/corinth-canal-v1.report.json] datasets/jsonl/corinth-canal-v0.jsonl
python scripts/validate_jsonl.py --strict-policy /tmp/corinth-canal-v1.jsonl
```

- Lossless: raw source values are kept, and each input's path, byte count and SHA-256 plus the tool version are recorded.
- Records that would need invented evidence (malformed timestamps, missing commit OIDs, missing review signal, unknown events, already-v1 input) are refused/quarantined into the report (default `<out>.migration-report.json`) with `admitted_count` / `refused_count`.
- The source file is never overwritten (exit 2 if `--out` or `--report` resolves to an input, or if they are the same path). Re-runs are byte-identical.
- Code: `scripts/lib/migrate_v0_*.py`; tests: `tests/test_migrate_v0_to_v1.py` with fixtures in `tests/fixtures/migrate/`.

## Trajectory v1.1

`schemas/trajectory_v1_1.schema.json` extends v1 for local-agent runs with required `execution` and `execution_provenance` blocks; `validate_jsonl.py` picks it for `schema_version` `1.1` / `v1.1`. See [Hermes Local-Agent Ingestion](Hermes-Local-Agent-Ingestion).

## See also

- [Trajectory JSON Schema](Trajectory-JSON-Schema) — PR Trajectory v0
- [Event Collector](Event-Collector)
- [Eligibility Ledger](Eligibility-Ledger)
- [Dataset Validator](Dataset-Validator)
- [Hermes Local-Agent Ingestion](Hermes-Local-Agent-Ingestion)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0). Earlier page body from the Cubic AI Wiki mirror (2026-08-02) and KAI refresh (2026-09-16 @ `ecf551e`); re-checked against the code where it changed.*
