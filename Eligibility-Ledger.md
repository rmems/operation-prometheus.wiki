<!-- Added by KAI in the 2026-09-16 wiki refresh; grounded in docs/eligibility-ledger.md and scripts/build_eligibility_ledger.py @ main ecf551e -->

# Eligibility Ledger

**Added:** exhaustive eligibility and quality ledger for the v0.7 corpus (GH#64, 2026-09). Source of truth in-repo: `docs/eligibility-ledger.md`.

The v0.7 inventory accounts for **every public pull request** discovered under the `rmems` user and the `Limen-Neural` organization. It is an **eligibility ledger, not a released training split**: terminal candidates remain quarantined until their full engineering trajectory, policy result, and source license are supported by evidence.

## Trust boundary

1. `scripts/collect_source_inventory.py` queries GitHub read-only and writes **one frozen source snapshot** outside this repository.
2. `scripts/build_eligibility_ledger.py` performs all classification **offline** from that immutable snapshot and the versioned policy.
3. Only thin JSON/JSONL inventory records, duplicate reports, baseline evidence, and content hashes belong in `datasets/inventory/v0.7/`.

Schemas: `schemas/eligibility_ledger.schema.json`, `schemas/eligibility_manifest.schema.json`, `schemas/eligibility_policy.schema.json`, `schemas/eligibility_baseline_report.schema.json`, `schemas/source_inventory.schema.json`, `schemas/source_repository.schema.json`, `schemas/duplicate_group.schema.json`.

## Build

```bash
export PROMETHEUS_DATA_ROOT=/path/outside/operation-prometheus
export GITHUB_TOKEN=<redacted>

python scripts/collect_source_inventory.py
python scripts/build_eligibility_ledger.py \
  --snapshot "$PROMETHEUS_DATA_ROOT/inventory/github-source-snapshot.json" \
  --check-determinism \
  --strict-baseline
```

Rebuilding from the same retained snapshot is byte-identical (CI or a reviewer can verify without changing files):

```bash
python scripts/build_eligibility_ledger.py \
  --snapshot "$PROMETHEUS_DATA_ROOT/inventory/github-source-snapshot.json" \
  --check \
  --check-determinism \
  --strict-baseline
```

The snapshot itself may contain public PR text needed for source hashing and **must not be committed**. Never put a token on the command line, in a policy, in a shell transcript, or in a dataset card.

## Exhaustiveness and fail-closed behavior

- Collection includes **archived repositories** and **all PR states**, so closed-unmerged work and the mutable open watchlist cannot disappear behind a merged-only query.
- Any non-public repositories returned to the authenticated caller are counted as ignored, but their identities and metadata are not stored in the snapshot.
- The collector records a response hash and pagination position for every REST and GraphQL page.
- It **fails instead of emitting a partial snapshot** when: a repository, PR, or formally linked issue lacks an immutable node ID; pagination cannot be verified; or the baseline evidence cannot be reproduced.

## Candidate states

Work items flow through states such as `quarantined`, `included_positive`, `included_negative`, and `watchlist_open` — these are the `--states` selectors the [Event Collector](Event-Collector) consumes. Duplicate PRs are grouped via `duplicate_group.schema.json`; baseline reports capture the evidence the policy was evaluated against.

## Fleet inventory

The source-repo inventory was rewritten from a live 2026-08 scan (GH#41); per-repo docs live under `docs/source-repos/` (split one file per source repo so extract PRs can land in parallel, GH#37).

## See also

- [Event Collector](Event-Collector)
- [Corpus Shard Merge](Corpus-Shard-Merge)
- [Trajectory v1 Schema](Trajectory-v1-Schema)
- [Data Policy & Hygiene](Data-Policy-and-Hygiene)

---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip: `ecf551e` (main @ 0.6.0)*
