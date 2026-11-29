<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Dataset Cards & Manifests

Dataset Cards and Manifests serve as the primary metadata layer for Operation Prometheus. Because the project enforces a policy against committing large raw datasets or model weights directly to the repository, these lightweight artifacts provide the necessary references, quality scores, and provenance required for auditability and research. 

Dataset cards act as human-readable and machine-parseable descriptions of extracted engineering trajectories, while manifests provide high-fidelity summaries and cryptographic hashes for specific dataset versions. These files ensure that data residing in external object storage remains linked to the canonical schemas and project status.
Sources: [README.md:38-46](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L38-L46), [datasets/README.md:3-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L3-L12)

## Dataset Metadata Architecture

The system utilizes three distinct file types to manage dataset metadata within the `datasets/` directory: machine-parseable JSON cards, human-readable Markdown cards, and version-specific JSON manifests.

```mermaid
flowchart TD
    subgraph Repository
        MD_Card[Markdown Card] -- documents --> JSON_Card[JSON Card]
        JSON_Card -- references --> Manifest[JSON Manifest]
        Manifest -- validates --> JSONL[JSONL Trajectories]
    end
    subgraph External_Storage
        Raw[Raw PR Dumps] -.-> JSONL
    end
    JSON_Card -.-> Raw
```
The diagram above illustrates the relationship between metadata files and the trajectory data they describe.
Sources: [datasets/README.md:16-24](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L16-L24), [datasets/cards/corinth-canal-v0.json:20-22](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json#L20-L22)

### Machine-Parseable Cards (.json)
Machine cards located in `datasets/cards/` provide the configuration for the normalization pipeline. They define how specific Pull Requests (PRs) should be categorized into "training buckets" (e.g., repair, validation, feature) and specify the primary programming language and application domains.

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | string | Unique identifier for the dataset version. |
| `source_repo` | string | The GitHub owner/repository slug. |
| `schema_version` | string | The version of the `pr_trajectory` schema used. |
| `training_use_buckets`| object | Mapping of training categories to lists of PR numbers. |
| `domain_by_pr` | object | (Optional) Per-PR domain overrides for multi-domain repos. |
| `sha256` | string | (Manifest only) Cryptographic hash of the resulting JSONL file. |

Sources: [datasets/cards/corinth-canal-v0.json:2-16](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json#L2-L16), [datasets/manifests/corinth-canal-v0.manifest.json:2-9](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json#L2-L9)

### Human-Readable Cards (.md)
Markdown cards provide narrative context that cannot be easily captured in JSON. They include "Narrative Buckets" that explain the engineering significance of the included PRs, such as specific dequantization pathways or validation disciplines.
Sources: [datasets/cards/corinth-canal-trajectories-v0.md:18-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L18-L25)

## Data Normalization Flow

The normalization script `scripts/build_trajectory_jsonl.py` consumes the JSON card to transform raw GitHub exports into schema-compliant trajectories. The `normalize.py` library uses the card's `training_use_buckets` to map engineering tasks to their intended training signal.

```mermaid
sequenceDiagram
    participant Raw as Raw JSON (gitignored)
    participant Card as JSON Card
    participant Lib as lib/normalize.py
    participant JSONL as Output JSONL
    
    Card->>Lib: Load buckets & domains
    Raw->>Lib: Provide raw PR/Issue data
    Note over Lib: Map PR# to training_use
    Note over Lib: Filter bots & redact secrets
    Lib-->>JSONL: Write schema-valid record
```
The normalization logic ensures that `feature` tasks are mapped to the `other` training signal if the schema (v0) lacks a specific feature enum.
Sources: [scripts/lib/normalize.py:53-62](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L53-L62), [scripts/lib/normalize.py:129-140](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L129-L140), [datasets/cards/corinth-canal-trajectories-v0.md:46-56](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L46-L56)

## Versioning and Manifests

Manifests are generated after the extraction and normalization process to provide a snapshot of the resulting dataset. Unlike cards, which act as configuration, manifests are summaries of the final output.

### Manifest Record Structure
A manifest contains a `records` array where each entry summarizes a single trajectory. This allows for rapid inspection of dataset quality without parsing the entire (potentially large) JSONL file.

```json
{
  "id": "rmems-corinth-canal-89",
  "pr_number": 89,
  "training_use": "validation",
  "quality_score": 0.92,
  "patch_chars": 30415,
  "validation_count": 3
}
```
Sources: [datasets/manifests/corinth-canal-v0.manifest.json:25-36](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json#L25-L36)

### Corpus manifests (v0.7 line)

The v0.7 corpus uses a separate manifest family, distinct from per-dataset v0 manifests:

| Schema | Role |
|--------|------|
| `schemas/corpus_shard_manifest.schema.json` | Per-shard manifest: shard number, assignment rule, inventory revision, schema versions, sorted repository IDs, conserved counts, record-file digest, self-digest (`manifest_sha256`) |
| `schemas/corpus_shard_record.schema.json` | Thin per-record envelope (materialized trajectory reference, or explicit quarantine/exclusion/watchlist outcome with reason codes) |
| `schemas/corpus_global_manifest.schema.json` | Single global manifest covering all three shards (per-shard digests, global record digest) |

Produced by `scripts/merge_corpus_shards.py`; see [Corpus Shard Merge](Corpus-Shard-Merge).

### Hugging Face card and manifest

`scripts/export_hf_dataset.py` writes a merged Hub dataset card (`datasets/hf/README.md`) and `datasets/hf/manifest.json` (record/repo/bucket/language counts, sha256, license table) from all per-repo extracts. See [Hugging Face Export](Hugging-Face-Export).

### Quality and Validation
Both manifests and cards track the status of extraction. The `quality_score` (ranging from 0 to 1) is a heuristic or human-assigned value that denotes the signal-to-noise ratio of the trajectory, primarily influenced by the presence of review signals and validation evidence.
Sources: [datasets/manifests/corinth-canal-v0.manifest.json:29](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json#L29), [datasets/cards/limen-axon-encoder-trajectories-v0.md:20-24](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-trajectories-v0.md#L20-L24)

## Summary
Dataset Cards and Manifests provide a controlled metadata layer that enables Operation Prometheus to scale without polluting the repository with binary data. By separating configuration (Cards) from verification (Manifests), the project maintains a clear audit trail from raw engineering history to structured training artifacts.

### Corinth Canal Dataset

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [datasets/cards/corinth-canal-trajectories-v0.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md)
- [datasets/cards/corinth-canal-v0.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json)
- [datasets/manifests/corinth-canal-v0.manifest.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)
</details>

---

*Last updated: 2026-10-15*
*Sources: package tip `58ffcb3` (main @ 0.6.0). Earlier page body from the Cubic AI Wiki mirror (2026-08-02) and KAI refresh (2026-09-16 @ `ecf551e`); re-checked against the code where it changed.*

## Open-SWE-Traces curated v0

The checked-in extraction contains 300 resolved upstream Python and Rust trajectories from a pinned NVIDIA Open-SWE-Traces revision. The card records the filter funnel, contamination checks, dataset license, and per-row SPDX provenance. Use the matching manifest and card when consuming the JSONL artifact so the subset can be traced to its source and filtering policy.

[docs/source-repos/open-swe-traces.md](https://github.com/rmems/operation-prometheus/blob/9835ae0698efc6a43feef8df44d9b96fce0b3e0a/docs/source-repos/open-swe-traces.md) | [datasets/cards/open-swe-traces-trajectories-v0.md](https://github.com/rmems/operation-prometheus/blob/9835ae0698efc6a43feef8df44d9b96fce0b3e0a/datasets/cards/open-swe-traces-trajectories-v0.md) | [datasets/manifests/open-swe-traces-v0.manifest.json](https://github.com/rmems/operation-prometheus/blob/9835ae0698efc6a43feef8df44d9b96fce0b3e0a/datasets/manifests/open-swe-traces-v0.manifest.json)
