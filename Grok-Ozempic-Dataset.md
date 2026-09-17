<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Grok Ozempic Dataset

The **Grok Ozempic Dataset** (`grok-ozempic-v0`) is a curated collection of software engineering trajectories extracted from the `rmems/grok-ozempic` repository. Within the broader Operation Prometheus project, this dataset serves to capture the reasoning, implementation, and validation cycles behind a Spiking Neural Network (SNN) logic ternary quantization pipeline designed for Grok-1 Mixture of Experts (MoE).

The dataset specifically focuses on high-signal engineering artifacts, including ternary quantization, SAAQ (Spiking Adaptive Activity Quantization) artifact validation, and Myelin CUDA backend boundaries. By transforming raw GitHub Pull Request (PR) data into structured JSONL records, it provides training signals for local coding assistants and research agents.
Sources: [README.md:1-26](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L26), [datasets/cards/grok-ozempic-v0.json:2-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/grok-ozempic-v0.json#L2-L10)

## Dataset Composition and Scope

The `grok-ozempic-v0` dataset consists of 7 high-signal merged pull requests. Each record represents a complete engineering trajectory conforming to the `pr_trajectory_v0` schema. The dataset primarily targets the Rust programming language and spans domains including ML infrastructure, quantization, and validation.
Sources: [datasets/cards/grok-ozempic-v0.json:11-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/grok-ozempic-v0.json#L11-L20), [datasets/manifests/grok-ozempic-v0.manifest.json:8-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/grok-ozempic-v0.manifest.json#L8-L10)

### PR Classification and Training Buckets
PRs are categorized into specific "training use buckets" to guide how coding models should utilize the data:

| PR Number | Domain | Task Type | Training Use | Quality Score |
|:---|:---|:---|:---|:---|
| 29 | validation | test | validation | 0.9 |
| 26 | validation | feature | validation | 0.95 |
| 24 | validation | feature | validation | 0.95 |
| 25 | ml-infra | feature | other | 0.95 |
| 11 | ml-infra | feature | other | 0.95 |
| 43 | ml-infra | feature | review-to-patch | 0.95 |
| 33 | testing | refactor | review-to-patch | 0.9 |

Sources: [datasets/cards/grok-ozempic-v0.json:21-30](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/grok-ozempic-v0.json#L21-L30), [datasets/manifests/grok-ozempic-v0.manifest.json:12-108](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/grok-ozempic-v0.manifest.json#L12-L108)

## Technical Architecture

The dataset is generated through the Operation Prometheus extraction and normalization pipeline. Raw PR records are collected from GitHub and subsequently transformed by a normalizer that applies quality scoring, bot filtering, and secret redaction.

### Data Flow for Grok-Ozempic Extraction
The following diagram illustrates the transition from raw repository history to a validated trajectory dataset.

```mermaid
flowchart TD
    subgraph GitHub_Source
        A[rmems/grok-ozempic PRs]
    end

    subgraph Operation_Prometheus_Pipeline
        B[collect_pr_records.py] --> C[datasets/raw/grok-ozempic]
        C --> D[build_trajectory_jsonl.py]
        E[grok-ozempic-v0.json Card] --> D
        D --> F[datasets/jsonl/grok-ozempic-v0.jsonl]
        F --> G[validate_jsonl.py]
    end

    subgraph Output_Artifacts
        G --> H[Validated JSONL]
        G --> I[grok-ozempic-v0.manifest.json]
    end
```
Sources: [README.md:65-88](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L65-L88), [STATUS.md:9-16](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L9-L16)

### Normalization Logic
The normalization process maps specific PRs to training signals based on predefined overrides in the pipeline scripts. For the Grok Ozempic dataset, the `normalize.py` script ensures that PRs involving inventory alignment are correctly typed.

```python
## From scripts/lib/normalize.py
TASK_TYPE_OVERRIDE: dict[tuple[str, int], str] = {
    # ...
    # Non-conventional title ("Verify grok-ozempic aligns with xai-dissect
    # inventory") falls through to "other"; the PR adds grok1_inventory.rs and
    # alignment.rs, so feature is the accurate label.
    ("rmems/grok-ozempic", 26): "feature",
}

LINKED_ISSUE_OVERRIDE: dict[tuple[str, int], tuple[int, ...]] = {
    ("rmems/grok-ozempic", 26): (22,),
    ("rmems/grok-ozempic", 29): (16, 22, 27),
    ("rmems/grok-ozempic", 33): (28, 20),
    ("rmems/grok-ozempic", 43): (38,),
}
```
Sources: [scripts/lib/normalize.py:61-80](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L61-L80)

## Data Schema (v0)

Each record in the dataset follows the `pr_trajectory_v0` schema, which captures both code state and the reasoning process (review signals).

### Core Schema Requirements
The schema mandates several fields to ensure high-fidelity engineering trajectories:
*   **Provenance**: `repo`, `pr_number`, and `source_urls`.
*   **Engineering Signal**: `issue_context`, `review_signals` (comments/suggestions), and `before_context`.
*   **Implementation**: The `patch` (unified diff).
*   **Verification**: The `validation` array (CI results, manual tests).
*   **Metadata**: `quality_score`, `language`, and `training_use`.

Sources: [schemas/pr_trajectory.schema.json:10-150](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L10-L150)

### Relationship Diagram: Trajectory Record
This diagram shows the relationship between different entities within a single Grok-Ozempic trajectory record.

```mermaid
erDiagram
    TRAJECTORY ||--o{ SOURCE_URL : "cites"
    TRAJECTORY ||--o{ REVIEW_SIGNAL : "includes"
    TRAJECTORY ||--o{ VALIDATION_EVENT : "verifies"
    TRAJECTORY {
        string id
        string repo
        int pr_number
        string language
        string patch
        string issue_context
        float quality_score
    }
    REVIEW_SIGNAL {
        string author
        string comment
        string suggestion
    }
    VALIDATION_EVENT {
        string type
        string result
        string detail
    }
```
Sources: [schemas/pr_trajectory.schema.json:17-150](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L17-L150)

## Implementation Notes and Limitations

The Grok Ozempic dataset contains specific characteristics and limitations noted during extraction:
*   **Review Signals**: Engineering review signals originate largely from allowlisted bots like `gemini-code-assist` and `chatgpt-codex-connector`, as `rmems` is the primary human account.
*   **Training Use Mapping**: Due to schema v0 limitations, PRs categorized as "feature" in the card are mapped to `other` in the `training_use` field.
*   **Deduplication**: As of the current sprint, the dataset is pending `review-signal-dedupe` and `language_by_pr` overrides, which block certain PRs like #42.
*   **Sanitization**: Secrets and absolute home paths are redacted from the trajectories.

Sources: [datasets/cards/grok-ozempic-v0.json:34-40](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/grok-ozempic-v0.json#L34-L40), [STATUS.md:32-35](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L32-L35)

## Summary
The Grok Ozempic Dataset provides 7 high-quality trajectories representing approximately 486 KB of structured engineering data. It effectively captures the development of SNN-logic quantization and SAAQ artifact validation, serving as a critical component for training neuromorphic research experiments and local coding agents within the Operation Prometheus framework.
Sources: [datasets/manifests/grok-ozempic-v0.manifest.json:2-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/grok-ozempic-v0.manifest.json#L2-L10), [datasets/cards/grok-ozempic-v0.json:34-40](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/grok-ozempic-v0.json#L34-L40)


## Model Integration

### Provider Integrations

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [providers/README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/providers/README.md)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)
</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
