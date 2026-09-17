<!-- Added by KAI in the 2026-09-16 wiki refresh; grounded in docs/event-collector.md and scripts/collect_pr_records.py @ main ecf551e -->

# Event Collector

**Added:** inventory-driven, resumable event collector for the v0.7 exhaustive corpus (GH#72, 2026-09-16). Source of truth in-repo: `docs/event-collector.md`.

The collector reads public GitHub engineering history **read-only** — it never writes to source repositories, and all GitHub access goes through the existing GET-only client.

## Per-PR mode (unchanged)

```bash
python scripts/collect_pr_records.py \
  --repo rmems/corinth-canal \
  --pr 82,89,91
```

`--repo` / `--pr` still write `pr-N.json` under `--out-dir` or `$PROMETHEUS_DATA_ROOT/raw/<owner_repo>/`. `--skip-existing` still skips shards that already exist.

## Inventory-driven batches

Drive collection from the v0.7 eligibility ledger (both `rmems` and `Limen-Neural`) or a simple `{repo, pr}` JSONL:

```bash
export PROMETHEUS_DATA_ROOT=/path/outside/operation-prometheus
export GITHUB_TOKEN=<redacted>

python scripts/collect_pr_records.py \
  --inventory datasets/inventory/v0.7 \
  --states quarantined,included_positive,included_negative,watchlist_open \
  --snapshots \
  --continue-on-error
```

- `--inventory` accepts a `candidates.jsonl` file or a ledger directory.
- Work items are sorted by `(repo, pr_number, item_id)` so the same frozen inventory always produces the same collection order.
- `--snapshots` enables content-addressed snapshots; `--continue-on-error` keeps a batch alive past individual failures.

## Resume and idempotency

Interruptions and GitHub rate limits do not emit duplicate events:

- Each PR is **one shard**: raw JSON is written atomically, then the resume document records the item as `complete` together with the shard's **SHA-256**.
- A crash mid-PR leaves the item `in_progress` / `failed` so the next run retries it.
- Resume state defaults to `$PROMETHEUS_DATA_ROOT/collector-state.json`.
- A completed shard whose on-disk hash no longer matches is re-collected rather than trusted.

## v1 emit

Inventory-driven collection emits [Trajectory v1](Trajectory-v1-Schema) records: event-sourced trajectories with per-event evidence anchors, provenance envelopes, and terminal dispositions. Validation via `scripts/validate_jsonl.py`.

## Trust boundaries

- Raw collection output lives **outside the repository** under `$PROMETHEUS_DATA_ROOT` (sibling layout; see GH#22). Only thin inventory records, manifests, and content hashes are committed.
- The collector refuses to choose an in-repository default path — `PROMETHEUS_DATA_ROOT` must be set.
- The eligibility ledger is built offline from an immutable source snapshot; see [Eligibility Ledger](Eligibility-Ledger).

## See also

- [GitHub PR Collector](GitHub-PR-Collector)
- [Eligibility Ledger](Eligibility-Ledger)
- [Corpus Shard Merge](Corpus-Shard-Merge)
- [Data Policy & Hygiene](Data-Policy-and-Hygiene)

---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip: `ecf551e` (main @ 0.6.0)*
