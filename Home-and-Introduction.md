<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Home & Introduction

Operation Prometheus is a specialized software-engineering trajectory forge designed to extract high-signal engineering artifacts from public GitHub repositories. Unlike traditional datasets that treat source code as the primary training signal, this project focuses on capturing the complete engineering reasoning process—from initial issue description to final validation and merge. The ultimate goal is to transform these structured trajectories into training data for local coding assistants, research agents, and neuromorphic experiments, specifically supporting SAAQ (Spiking Adaptive Activity Quantization) and Spikenaut research.
Sources: [README.md:1-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L12), [AGENTS.md:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L1-L5)

The project operates under a strict "Prime Directive" to preserve the logical flow of engineering: `issue/review signal → code state → patch/fix → validation → outcome`. By structuring data in this manner, the system provides models with a deeper context of how software is debugged, validated, and repaired, rather than just the final state of the code.
Sources: [AGENTS.md:7-9](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L7-L9), [README.md:14-23](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L14-L23)

## Project Objectives and Scope

The project focuses on several key engineering domains including GPU compute, ML infrastructure, and neuromorphic systems. Initial datasets are drawn from high-signal repositories such as `corinth-canal`, `grok-ozempic`, and `limen-axon-encoder`.
Sources: [README.md:31-43](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L31-L43), [datasets/cards/corinth-canal-v0.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json)

### Core Goals
*   **Trajectory Extraction:** Automate the collection of GitHub PR records and link them to originating issues.
*   **Dataset Building:** Construct structured Rust, Julia, and Python datasets for repair and autocomplete tasks.
*   **Research Support:** Provide high-quality signals for Spiking Adaptive Activity Quantization (SAAQ) experiments.
*   **Normalization:** Transform raw GitHub data into a schema-compliant JSONL format while filtering bot noise and redacting sensitive information.
Sources: [README.md:25-30](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L25-L30), [AGENTS.md:11-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L11-L15), [scripts/lib/normalize.py:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L1-L5)

## System Architecture and Data Flow

Operation Prometheus utilizes a pipeline-based approach to data processing, moving from raw external sources to cleaned, validated dataset artifacts.

### Data Processing Pipeline

```mermaid
flowchart TD
    subgraph External_Sources
        GH[Public GitHub Repos]
    end

    subgraph Collection_Layer
        Coll[collect_pr_records.py]
        Raw[(datasets/raw/)]
    end

    subgraph Transformation_Layer
        Norm[build_trajectory_jsonl.py]
        Lib[scripts/lib/normalize.py]
        Bot[scripts/lib/bots.py]
    end

    subgraph Output_Layer
        JSONL[(datasets/jsonl/)]
        Cards[datasets/cards/]
        Val[validate_jsonl.py]
    end

    GH -->|Read-only API| Coll
    Coll -->|Gitignored Dumps| Raw
    Raw --> Norm
    Lib --> Norm
    Bot --> Norm
    Norm -->|Schema v0| JSONL
    Norm -->|Metadata| Cards
    JSONL --> Val
```
The diagram above illustrates the trajectory from raw GitHub data to validated JSONL artifacts, highlighting the role of normalization and bot filtering.
Sources: [README.md:68-87](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L68-L87), [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py), [datasets/README.md:3-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L3-L12)

### Component Responsibilities

| Component | Path | Responsibility |
| :--- | :--- | :--- |
| **Collector** | `scripts/collect_pr_records.py` | Performs read-only collection of PRs, reviews, and comments from GitHub. |
| **Normalizer** | `scripts/lib/normalize.py` | Transforms raw data into the `pr_trajectory_v0` schema, handles mapping and quality scoring. |
| **Bot Filter** | `scripts/lib/bots.py` | Strips boilerplate and removes noise from automated agents (e.g., Dependabot, Codecov). |
| **Schema** | `schemas/pr_trajectory.schema.json` | Defines the canonical shape of a trajectory record. |
| **Dataset Cards**| `datasets/cards/` | Lightweight JSON/Markdown metadata describing dataset content and provenance. |
Sources: [README.md:46-57](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L46-L57), [scripts/lib/normalize.py:10-30](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L10-L30), [STATUS.md:8-13](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L8-L13)

## The Trajectory Schema (v0)

The `pr_trajectory.schema.json` defines the required fields for every training record. A valid trajectory must capture both the context of the change and the validation that proved the change was correct.

### Key Data Fields
*   **`issue_context`**: The motivation or problem description.
*   **`before_context`**: The state of the codebase prior to the patch.
*   **`patch`**: The unified diff representing the implementation.
*   **`validation`**: A list of evidence (CI runs, manual tests, reviews) showing the result (`pass`/`fail`).
*   **`training_use`**: The intended signal (e.g., `repair`, `review-to-patch`, `validation`).
Sources: [schemas/pr_trajectory.schema.json:10-140](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L10-L140)

### Trajectory Relationship Model

```mermaid
erDiagram
    TRAJECTORY ||--|{ SOURCE_URL : "provenance"
    TRAJECTORY ||--|{ REVIEW_SIGNAL : "contains"
    TRAJECTORY ||--|{ VALIDATION_EVENT : "verified_by"
    TRAJECTORY {
        string id
        string repo
        int pr_number
        string task_type
        string training_use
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
This diagram defines the relationships within a single trajectory record as specified by the JSON schema.
Sources: [schemas/pr_trajectory.schema.json:7-145](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L7-L145)

## Data Policy and Hygiene

Operation Prometheus maintains strict rules regarding repository size and data privacy. 

1.  **Read-Only Operations:** Extraction scripts perform no write operations to GitHub to ensure safety. Sources: [README.md:90-91](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L90-L91)
2.  **No Large Artifacts:** Raw datasets and model weights are explicitly forbidden from being committed to the main repository. Sources: [datasets/README.md:5-9](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L5-L9), [AGENTS.md:18-22](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L18-L22)
3.  **Secret Redaction:** The normalization pipeline automatically redacts absolute home paths, GitHub tokens, and other sensitive credentials found in PR bodies or patches. Sources: [scripts/lib/normalize.py:640-650](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L640-L650), [STATUS.md:9-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L9-L10)
4.  **Public Signal Only:** The project focuses on public engineering history and explicitly avoids raw closed-model chat log scraping. Sources: [README.md:63-66](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L63-L66)

## Summary

Operation Prometheus serves as a structured bridge between raw version control history and advanced machine learning models for software engineering. By centering its architecture on the "trajectory"—the full lifecycle of a code change—it ensures that training signals include not just the "what" (the code), but the "why" (issue context) and the "how" (validation and review signals). Through strict schema adherence and automated hygiene, the project maintains a high-signal corpus suitable for specialized SFT and research in neuromorphic computing.
Sources: [README.md:1-23](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L23), [STATUS.md:38-45](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L38-L45)

### Project Status & Roadmap

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [datasets/README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)

</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
