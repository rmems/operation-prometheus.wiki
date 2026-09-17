<!-- Added by KAI in the 2026-09-16 wiki refresh; grounded in docs/corpus-shard-merge.md and scripts/merge_corpus_shards.py @ main ecf551e -->

# Corpus Shard Merge

**Added:** deterministic merge of corpus shards into one global manifest (GH#73, 2026-09-16). Source of truth in-repo: `docs/corpus-shard-merge.md`.

The v0.7 corpus is extracted as three non-overlapping shards. This step consumes the shard outputs and the frozen eligibility inventory and produces one **global manifest** — it does not recollect GitHub, relabel records, delete near-duplicates, or publish to Hugging Face.

## Shard assignment

A repository belongs to exactly one shard, by content hash of its immutable GitHub identity:

```text
int(sha256(github_repository_node_id)[0:8], 16) % 3
```

`github_repository_node_id` is the immutable GraphQL repository ID stored as `repository_id` on inventory rows (e.g. `R_kgDOR-W7cg`). The first eight characters of the UTF-8 SHA-256 hex digest are interpreted as a base-16 integer.

## Shard contract

Each shard directory `shard-{n}/` contains:

- `manifest.json` — shard number, assignment rule, inventory revision, schema versions, sorted repository IDs, conserved counts, record file digest, and a self-digest (`manifest_sha256`);
- `records.jsonl` — one thin envelope per assigned inventory row. The envelope is either a materialized trajectory reference or an explicit quarantine/exclusion/watchlist outcome with reason codes.

Schemas: `schemas/corpus_shard_manifest.schema.json`, `schemas/corpus_shard_record.schema.json`, `schemas/corpus_global_manifest.schema.json`.

## Merge

```bash
python scripts/merge_corpus_shards.py \
  --inventory-dir datasets/inventory/v0.7 \
  --shards-dir datasets/shards/v0.7 \
  --out-dir datasets/corpus/v0.7 \
```

The merger copies record line bytes as-is — it does not canonicalize or relabel shard-owned JSON. Determinism: the same frozen inventory + the same shard outputs always produce the same global manifest (byte-identical), which is what makes the merge auditable and re-runnable in CI.

## Global manifest

The output is a single corpus manifest (`corpus_global_manifest.schema.json`) covering all three shards: inventory revision, schema versions, per-shard digests, conserved counts, and the global record digest. Consumers resolve the corpus through this one manifest instead of three shard manifests.

## See also

- [Event Collector](Event-Collector)
- [Eligibility Ledger](Eligibility-Ledger)
- [Trajectory v1 Schema](Trajectory-v1-Schema)
- [Dataset Cards & Manifests](Dataset-Cards-and-Manifests)

---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip: `ecf551e` (main @ 0.6.0)*
