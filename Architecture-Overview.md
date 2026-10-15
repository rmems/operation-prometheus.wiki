<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Architecture Overview

Operation Prometheus is a software-engineering trajectory forge designed to extract high-signal engineering artifacts from public GitHub repositories and transform them into structured training datasets. The system shifts the focus from static source code to dynamic "trajectories" that capture the reasoning, debugging, validation, and repair processes inherent in software development. Sources: [README.md:3-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L12), [AGENTS.md:3-7](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L3-L7)

The project architecture is centered around a read-only pipeline that collects raw Pull Request (PR) data, filters out noise (such as bot comments and secrets), and normalizes the information into a schema-compliant JSONL format. This data is intended for use in SFT (Supervised Fine-Tuning) for coding assistants and research into neuromorphic experiments. Sources: [README.md:14-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L14-L25), [STATUS.md:12-23](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L12-L23)

## Core Pipeline Flow

The Operation Prometheus pipeline consists of three primary stages: Collection, Normalization, and Validation.

```mermaid
flowchart TD
    subgraph GitHub_Cloud
        GH_API[GitHub REST API]
    end

    subgraph Collection_Stage
        Collector[collect_pr_records.py]
        GH_Client[github_client.py]
        Raw_Storage[(datasets/raw/)]
    end

    subgraph Normalization_Stage
        Normalizer[build_trajectory_jsonl.py]
        Bot_Filter[bots.py]
        Secret_Redactor[secrets.py]
        Card_Metadata[Dataset Cards]
    end

    subgraph Output
        JSONL[datasets/jsonl/*.jsonl]
    end

    GH_API -- "GET Requests" --> GH_Client
    GH_Client --> Collector
    Collector -- "Save Raw JSON" --> Raw_Storage
    Raw_Storage --> Normalizer
    Card_Metadata --> Normalizer
    Normalizer --> Bot_Filter
    Normalizer --> Secret_Redactor
    Normalizer -- "Write Trajectory" --> JSONL
```
The diagram above illustrates the data flow from external GitHub sources through the local transformation scripts to the final curated dataset output. Sources: [README.md:65-85](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L65-L85), [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py), [scripts/lib/github_client.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py)

## v0.7 corpus line (new, 2026-09)

Alongside the v0 extract line above, the v0.7 exhaustive corpus runs a second pipeline:

```text
Source inventory (collect_source_inventory.py, read-only, frozen snapshot)
  → Eligibility ledger (build_eligibility_ledger.py, offline, fail-closed)
  → Event collector (collect_pr_records.py --inventory, resumable per-PR shards)
  → Corpus shard merge (merge_corpus_shards.py, deterministic → global manifest)
  → Trajectory v1 records (event-sourced, per-event evidence anchors)
```

Bulk data lives under `$PROMETHEUS_DATA_ROOT` outside the repo; only thin inventory records, manifests, and content hashes are committed. Details: [Eligibility Ledger](Eligibility-Ledger), [Event Collector](Event-Collector), [Corpus Shard Merge](Corpus-Shard-Merge), [Trajectory v1 Schema](Trajectory-v1-Schema).

## Local-agent line and exports (new, 2026-09/10)

GH#71–#84 added a migration path, a fail-closed local-model gate, a Hermes trace normalizer, CI consumer contracts, and a Hugging Face export:

```mermaid
flowchart TD
    subgraph Migration
        V0["datasets/jsonl/*-v0.jsonl"] --> MIG["migrate_v0_to_v1.py"] --> V1["trajectory v1 JSONL + refusal report"]
    end
    subgraph Local_agent["Local agent (offline, frozen inputs)"]
        CAND["admission candidate + rights + Ollama probe"] --> ADM["verify_local_model_admission.py"]
        ADM --> REP["local_model_admission_v1 report"]
        TR["Hermes JSONL trace"] --> NORM["normalize_hermes_trajectories.py"]
        MAN["run manifest (independent verifier)"] --> NORM
        REP --> NORM
        NORM --> V11["trajectory v1.1 JSONL"]
        NORM --> DEC["accepted / quarantined / rejected report"]
        V11 --> OBS["export_observable_actions.py"]
        DEC --> OBS
    end
    subgraph Consumers
        OBS --> AGO["Agoge Forger normalize_row<br/>(consumer-contract CI)"]
        ALL["datasets/jsonl/*.jsonl"] --> HF["export_hf_dataset.py"] --> HFD["datasets/hf/ → Hugging Face Hub"]
    end
```

Details: [Trajectory v1 Schema](Trajectory-v1-Schema) (migration), [Local Model Admission](Local-Model-Admission), [Hermes Local-Agent Ingestion](Hermes-Local-Agent-Ingestion), [CI Contracts and Consumers](CI-Contracts-and-Consumers), [Hugging Face Export](Hugging-Face-Export).

## Component Deep Dive

### 1. Data Collection (GitHub Client)
The collection layer utilizes a specialized `GitHubClient` that focuses on high-reliability, read-only extraction. Key features include rate-limit awareness, automatic backoff for secondary rate limits, and pagination handling. Sources: [scripts/lib/github_client.py:34-45](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L34-L45), [scripts/lib/github_client.py:112-140](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L112-L140)

| Component | Responsibility | Relevant Logic |
| :--- | :--- | :--- |
| `GitHubClient` | Manages HTTP GET requests to GitHub | `_request`, `_maybe_throttle` |
| Rate Limiter | Monitors `x-ratelimit-remaining` headers | `_backoff_seconds`, `_maybe_throttle` |
| Paginator | Iterates through multiple pages of API results | `paginate`, `get_all` |

Sources: [scripts/lib/github_client.py:68-85](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L68-L85), [scripts/lib/github_client.py:188-210](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L188-L210)

### 2. Normalization and Cleaning
The normalization stage transforms raw GitHub JSON objects into the "Trajectory" format defined in `schemas/pr_trajectory.schema.json`. This involves heavy filtering to ensure only high-signal engineering data is retained. Sources: [scripts/lib/normalize.py:465-495](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L465-L495), [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)

*   **Bot Filtering:** The `bots.py` module identifies and strips boilerplate from automated tools like Dependabot, Renovate, and Codecov, while optionally retaining "Engineering Review" bots like Gemini Code Assist that provide actionable feedback. Sources: [scripts/lib/bots.py:9-38](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L9-L38), [scripts/lib/bots.py:86-115](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L86-L115)
*   **Secret Redaction:** Text is passed through `sanitize_text` to remove environment variables, absolute home paths, and credentials before storage. Sources: [scripts/lib/normalize.py:657-659](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L657-L659), [tests/test_bots_and_secrets.py:113-130](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L113-L130)
*   **Validation Extraction:** The system parses PR bodies and CI status checks to determine if a change passed, failed, or was flaky, specifically looking for "Validation" or "Testing" sections. Sources: [scripts/lib/normalize.py:346-425](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L346-L425)

### 3. Data Schema (Trajectory v0)
The output of the pipeline is a single JSON object per trajectory. The schema is designed to represent the "life cycle" of a change. Sources: [schemas/pr_trajectory.schema.json:17-105](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L17-L105)

```mermaid
classDiagram
    class PRTrajectory {
        +String id
        +String repo
        +Int pr_number
        +String language
        +String task_type
        +String issue_context
        +ReviewSignal[] review_signals
        +String before_context
        +String patch
        +Validation[] validation
        +String outcome
        +String training_use
    }
    class ReviewSignal {
        +String author
        +String comment
        +String suggestion
    }
    class Validation {
        +String type
        +String result
        +String detail
    }
    PRTrajectory *-- ReviewSignal
    PRTrajectory *-- Validation
```
The schema enforces requirements such as `patch` and `training_use` to ensure the data is suitable for machine learning. Sources: [schemas/pr_trajectory.schema.json:7-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L7-L15), [datasets/examples/trajectory-v0-example.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/examples/trajectory-v0-example.json)

## Repository Structure and Data Policy
Operation Prometheus maintains a strict data hygiene policy to keep the repository small and focused on metadata. Sources: [datasets/README.md:3-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L3-L15)

*   **`datasets/raw/`**: Local-only temporary storage for raw GitHub dumps. This directory is gitignored. Sources: [README.md:38](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L38), [datasets/README.md:12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L12)
*   **`datasets/jsonl/`**: Contains cleaned, schema-valid trajectories. Only small samples or curated cards are committed. Sources: [datasets/README.md:9-11](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L9-L11)
*   **`datasets/cards/`**: Lightweight JSON/Markdown metadata describing the datasets (e.g., `corinth-canal-v0`). Sources: [datasets/cards/corinth-canal-v0.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json), [datasets/README.md:13](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L13)

*   **`datasets/hf/`**: Committed Hugging Face export (`trajectories.jsonl`, `README.md` card, `manifest.json`) generated by `scripts/export_hf_dataset.py`.
*   **`schemas/`**: v0 (`pr_trajectory.schema.json`), v1, v1.1, `local_model_admission.schema.json`, `hermes_raw_trace.schema.json`, `hermes_run_manifest.schema.json`, plus the corpus/inventory schemas.
*   **`reports/`**: CI-generated reports (e.g. consumer-contract sidecars); gitignored.

## Conclusion
The Operation Prometheus architecture is a specialized ETL (Extract, Transform, Load) pipeline for software engineering history. By automating the extraction of PR trajectories and applying aggressive filtering for both noise and security, it provides a structured foundation for training advanced coding agents and neuromorphic models. Sources: [README.md:5-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L5-L15), [AGENTS.md:10-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L10-L15)

### Trajectory Extraction Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/build\_trajectory\_jsonl.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/build_trajectory_jsonl.py)
- [scripts/validate\_jsonl.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py)
- [scripts/lib/raw\_record.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [scripts/lib/quality.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/quality.py)
- [schemas/pr\_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
</details>

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0). Earlier page body from the Cubic AI Wiki mirror (2026-08-02) and KAI refresh (2026-09-16 @ `ecf551e`); re-checked against the code where it changed.*
