<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Project Status & Roadmap

Operation Prometheus is a software-engineering trajectory forge designed to extract high-signal engineering artifacts from public GitHub repositories. Its primary purpose is to transform these artifacts into structured training datasets for coding assistants, research agents, and neuromorphic experiments by capturing the full lifecycle of a code change, from issue identification to final validation.
Sources: [README.md:1-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L10), [AGENTS.md:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L1-L5)

The project current focuses on the "trajectory" as the primary unit of training signal, documenting the path of: Issue → Implementation → Review → Fix → Validation → Merge.
Sources: [README.md:12-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L12-L20)

## Project Accomplishments

As of the latest sprint (2026-08-02), the project has established a functional data extraction and normalization pipeline. Key technical achievements include the implementation of a read-only GitHub collector and a normalizer capable of generating schema-valid JSONL files. These files incorporate quality scoring, bot filtering, and secret redaction to ensure high-signal data for model training.
Sources: [STATUS.md:6-14](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L6-L14)

### Current Extraction Statistics
The project has successfully extracted trajectories from several key source repositories to populate initial datasets.

| Dataset Name | Source Repository | PRs Extracted | Status |
|--------------|-------------------|---------------|--------|
| corinth-canal-v0 | rmems/corinth-canal | 6 | Merged |
| limen-axon-encoder-v0 | Limen-Neural/axon-encoder | 3 | Extracted |
| grok-ozempic-v0 | rmems/grok-ozempic | 7 | Extracted |

Sources: [STATUS.md:11-17](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L11-L17), [README.md:43-51](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L43-L51)

## Current System Architecture

The project architecture facilitates the flow of raw GitHub data into structured trajectories while maintaining strict data hygiene and schema compliance.

```mermaid
flowchart TD
    GH[Public GitHub Repos] --> COLL[collect_pr_records.py]
    COLL --> RAW[datasets/raw/ - Gitignored]
    RAW --> NORM[build_trajectory_jsonl.py]
    NORM --> LIB[lib/normalize.py]
    LIB --> VAL[validate_jsonl.py]
    VAL --> JSONL[datasets/jsonl/ - Merged]
    
    subgraph "Normalization Logic"
        LIB --> BF[Bot Filter]
        LIB --> SR[Secret Redactor]
        LIB --> QS[Quality Scorer]
    end
```
*The diagram illustrates the data flow from GitHub extraction to the final validated JSONL datasets.*
Sources: [README.md:58-75](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L58-L75), [STATUS.md:9-11](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L9-L11)

### Trajectory Lifecycle
The project defines a specific lifecycle for engineering data, ensuring the "Prime Directive" of preserving the engineering trajectory is met.

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant REC as Raw Record
    participant TRAJ as Schema Trajectory
    participant OUT as JSONL Dataset
    
    GH->>REC: Fetch PR Body, Reviews, Diffs
    REC->>TRAJ: Extract Issue Context
    REC->>TRAJ: Extract Review Signals
    REC->>TRAJ: Extract Validation Events
    TRAJ->>OUT: Normalize to JSONL (Schema v0)
```
*Sequence of capturing engineering signals into the final schema-compliant format.*
Sources: [AGENTS.md:7-9](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L7-L9), [scripts/lib/normalize.py:465-515](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L465-L515)

## Roadmap & Prioritized Gaps

The roadmap is divided into addressing current gaps in the data pipeline and expanding the scope of extracted data.

### Technical Gaps
*   **Schema Limitations:** Schema v0 currently lacks a `feature` enum value for `training_use`, which is currently mapped to `other`.
*   **Infrastructure:** Documentation for sibling data roots (e.g., `PROMETHEUS_DATA_ROOT`) to handle large patches is pending.
*   **Data Volume:** Large patches are currently truncated at approximately 96 KiB to maintain repository inspectability.
*   **Noise Reduction:** High levels of bot noise remain in some PR threads (specifically Limen PRs).

Sources: [STATUS.md:25-31](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L25-L31), [scripts/lib/normalize.py:16](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L16)

### Next Sprint Roadmap
1.  **Review Signal Deduplication:** Implementation of deduplication logic and per-PR language overrides.
2.  **Environment Configuration:** Finalizing the `PROMETHEUS_DATA_ROOT` implementation for full patches.
3.  **Limen Wave B Extraction:** Expanding extraction to `neuromod` and `SpikeStream` repositories.
4.  **Schema Evolution:** Updating to Schema v0.1 to explicitly support the `feature` training use bucket.
5.  **Export Adapters:** Creating adapters to convert JSONL into SFT (Supervised Fine-Tuning) pairs for chat and process-supervision models.

Sources: [STATUS.md:33-40](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L33-L40)

## Repository Guidelines

Operation Prometheus maintains strict rules to ensure the repository remains small and focused on high-signal metadata rather than raw data dumps.

*   **Raw Data:** All raw GitHub exports must reside in `datasets/raw/`, which is gitignored.
*   **Model Weights:** No model weights or large binary artifacts may be committed.
*   **Secrets:** Credentials and local configurations are strictly prohibited; the `sanitize_text` and `redact_secrets` utilities are used to prevent leakage.
*   **Validation:** All commits must pass `ruff` checks and schema validation using `scripts/validate_jsonl.py`.

Sources: [AGENTS.md:11-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L11-L20), [datasets/README.md:5-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L5-L15), [scripts/lib/normalize.py:516-520](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L516-L520)

## Summary

Project Operation Prometheus has established a robust baseline for engineering trajectory extraction, successfully processing high-signal PRs from the `corinth-canal`, `limen-axon-encoder`, and `grok-ozempic` projects. The immediate roadmap focuses on refining the normalization logic (deduplication and schema updates) and expanding the dataset variety to support more complex SFT training tasks for coding agents.
Sources: [STATUS.md:6-40](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L6-L40), [README.md:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L5)

### Agent Guidelines

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [scripts/lib/secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [datasets/README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `50ae733` (main @ 0.1.0)*
