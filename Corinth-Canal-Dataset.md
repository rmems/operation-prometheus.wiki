<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Corinth Canal Dataset

The Corinth Canal Dataset is a high-signal engineering trajectory collection extracted from the `rmems/corinth-canal` repository. Its primary purpose is to capture the reasoning, debugging, and validation processes involved in transforming Mixture of Experts (MoE) architectures into Spiking Adaptive Activity Quantization (SAAQ) for Spiking Neural Networks (SNN). Sources: [README.md:1-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L12), [datasets/cards/corinth-canal-trajectories-v0.md:10-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L10-L12)

This dataset serves as a curated training corpus for coding assistants and research agents. It focuses on the "engineering trajectory"—the transition from an issue or review signal through code implementation and validation to a merged outcome—rather than treating source code as an isolated signal. Sources: [README.md:14-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L14-L25), [datasets/cards/corinth-canal-trajectories-v0.md:43-52](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L43-L52)

## Dataset Composition

The `corinth-canal-v0` release contains 6 manually curated trajectories extracted from public GitHub Pull Requests (PRs). The data is structured using the `pr_trajectory_v0` schema and stored in JSONL format. Sources: [datasets/cards/corinth-canal-v0.json:2-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json#L2-L15), [STATUS.md:10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L10)

### Included Trajectories

The dataset categorizes PRs into specific narrative buckets based on their technical focus:

| PR # | Task Type | Domain | Training Use | Narrative Bucket |
| :--- | :--- | :--- | :--- | :--- |
| #82 | feature | gpu-compute | repair | Quantization repair |
| #89 | test | gpu-compute | validation | CUDA validation discipline |
| #91 | feature | ml-infra | other | Model onboarding / safetensors |
| #94 | feature | ml-infra | repair | Quantization repair (IQ3_M/Int4) |
| #95 | feature | ml-infra | other | SAAQ experiment operations |
| #96 | feature | tools | validation | Config/schema contract tooling |

Sources: [datasets/cards/corinth-canal-trajectories-v0.md:15-32](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L15-L32), [datasets/manifests/corinth-canal-v0.manifest.json:12-87](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json#L12-L87), [scripts/lib/normalize.py:53-76](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L53-L76)

### Data Structure and Flow

The trajectory extraction process follows a strictly defined pipeline involving collection, normalization, and validation.

```mermaid
graph TD
    subgraph GitHub_Source
        A[Public PR History] --> B[Raw PR Records]
    end
    
    subgraph Prometheus_Pipeline
        B --> C[collect_pr_records.py]
        C --> D[datasets/raw/corinth-canal]
        D --> E[build_trajectory_jsonl.py]
        E --> F[lib/normalize.py]
        F --> G[datasets/jsonl/corinth-canal-v0.jsonl]
    end
    
    subgraph Validation
        G --> H[validate_jsonl.py]
        H --> I[Schema-Valid Trajectories]
    end
```
*The diagram illustrates the flow from raw GitHub data to schema-compliant JSONL trajectories.* Sources: [README.md:65-80](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L65-L80), [datasets/cards/corinth-canal-trajectories-v0.md:58-73](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L58-L73)

## Technical Specifications

### Schema Overrides
The normalizer uses specific override tables for the Corinth Canal dataset to ensure accurate categorization, as standard heuristics may not capture the nuances of the SAAQ project.

*   **TRAINING_USE_OVERRIDE**: Maps specific PRs to training signals like `repair` or `validation`.
*   **TASK_TYPE_OVERRIDE**: Assigns labels such as `feature` or `test`.
*   **DOMAIN_OVERRIDE**: Categorizes work into `gpu-compute`, `ml-infra`, or `tools`.

Sources: [scripts/lib/normalize.py:53-88](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L53-L88)

### Redaction and Filtering
To maintain data hygiene and policy compliance, several automated filters are applied:
1.  **Bot Filtering**: Automated review noise from tools like CodeAnt, Macroscope, or Codecov is removed, while engineering signals from Gemini or Codex bots are retained. Sources: [datasets/cards/corinth-canal-trajectories-v0.md:54-57](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L54-L57), [scripts/lib/normalize.py:16-32](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L16-L32)
2.  **Secret Redaction**: Absolute home paths and secret-like tokens are redacted from the trajectories. Sources: [datasets/cards/corinth-canal-v0.json:20-22](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json#L20-L22), [scripts/lib/normalize.py:10-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L10-L12)
3.  **Patch Truncation**: Large patches are truncated to a ~96 KiB budget per trajectory to ensure processability. Sources: [datasets/cards/corinth-canal-trajectories-v0.md:54](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L54), [scripts/lib/normalize.py:9](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L9)

## Pipeline Execution

The dataset is generated and verified using a standard set of scripts.

```bash
## 1. Collect raw PR records
python scripts/collect_pr_records.py \
  --repo rmems/corinth-canal --pr 82,89,91,94,95,96 \
  --out-dir datasets/raw/corinth-canal

## 2. Normalize to schema-compliant JSONL
python scripts/build_trajectory_jsonl.py \
  --raw-dir datasets/raw/corinth-canal \
  --card datasets/cards/corinth-canal-v0.json \
  --out datasets/jsonl/corinth-canal-v0.jsonl

## 3. Validate against policy
python scripts/validate_jsonl.py --strict-policy datasets/jsonl/corinth-canal-v0.jsonl
```
Sources: [README.md:70-80](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L70-L80), [datasets/cards/corinth-canal-trajectories-v0.md:58-73](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L58-L73)

## Summary

The Corinth Canal Dataset provides a focused view into the development of SAAQ and SNN quantization. By preserving the engineering narrative across 6 high-signal PRs, it enables the training of models capable of understanding not just code, but the validation ladders and repair pathways specific to ML infrastructure and GPU computation. Sources: [README.md:1-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L12), [datasets/cards/corinth-canal-trajectories-v0.md:43-52](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L43-L52), [datasets/manifests/corinth-canal-v0.manifest.json:2-11](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json#L2-L11)

### Limen Axon Encoder Dataset

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [datasets/cards/limen-axon-encoder-trajectories-v0.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-trajectories-v0.md)
- [datasets/cards/limen-axon-encoder-v0.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-v0.json)
- [datasets/manifests/limen-axon-encoder-v0.manifest.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/limen-axon-encoder-v0.manifest.json)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `50ae733` (main @ 0.1.0)*
