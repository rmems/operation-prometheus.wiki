<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Limen Axon Encoder Dataset

The **Limen Axon Encoder Dataset (v0)** is a curated collection of software engineering trajectories extracted from the `Limen-Neural/axon-encoder` repository. As part of Operation Prometheus, this dataset transforms raw GitHub pull request (PR) history into structured JSONL records designed for training coding assistants, research agents, and neuromorphic experiment models. The dataset specifically focuses on Spiking Neural Network (SNN) sensory preprocessing, covering areas such as rate/delta/temporal/population encoders and neuromodulator gain curves.

Sources: [README.md:3-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L8), [datasets/cards/limen-axon-encoder-v0.json:4-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-v0.json#L4-L10)

## Dataset Composition and Scope

The dataset consists of high-signal engineering artifacts where the primary signal is the "trajectory" of a change—moving from an issue or review to a patch, validation, and finally a merge. The initial v0 release includes three specific PRs from the Rust-based `axon-encoder` library, categorized into training buckets such as `review-to-patch` and `repair`.

Sources: [README.md:12-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L12-L20), [datasets/cards/limen-axon-encoder-trajectories-v0.md:19-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-trajectories-v0.md#L19-L25)

### Included Trajectories (v0)

| PR # | Task Type | Training Bucket | Domain | Focus Area | Quality |
| :--- | :--- | :--- | :--- | :--- | :--- |
| #37 | feature | review-to-patch | snn | Neuromodulator gain curves | 0.95 |
| #41 | bugfix | review-to-patch | api | Encoder standardization | 0.95 |
| #50 | security | repair | security | RNG swap and security tests | 0.95 |

Sources: [datasets/cards/limen-axon-encoder-trajectories-v0.md:21-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-trajectories-v0.md#L21-L25), [datasets/manifests/limen-axon-encoder-v0.manifest.json:11-45](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/limen-axon-encoder-v0.manifest.json#L11-L45)

## Data Architecture and Schema

The dataset follows the `pr_trajectory_v0` schema. Each record is a single line in a JSONL file, capturing the reasoning, debugging, and validation process.

```mermaid
classDiagram
    class Trajectory {
        +String id
        +String repo
        +Int pr_number
        +String language
        +String domain
        +String task_type
        +String before_context
        +String patch
        +String outcome
        +String training_use
        +Float quality_score
    }
    class ReviewSignal {
        +String author
        +String comment
        +String suggestion
    }
    class ValidationEvent {
        +String type
        +String result
        +String detail
    }
    Trajectory "1" --* "1..*" ReviewSignal : contains
    Trajectory "1" --* "1..*" ValidationEvent : contains
```
The diagram above illustrates the relationship between a core trajectory record and its constituent signals and validation events as defined in the project schema.

Sources: [schemas/pr_trajectory.schema.json:10-135](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L10-L135), [datasets/cards/limen-axon-encoder-v0.json:7-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-v0.json#L7-L8)

### Key Data Fields

*   **training_use**: Categorizes the record's primary utility (e.g., `repair` for bug/security fixes or `review-to-patch` for iterative improvements).
*   **review_signals**: Captures actionable feedback from reviewers. In this dataset, engineering review bots (e.g., Gemini, Codex) are retained while noise bots are filtered.
*   **patch**: The unified diff representing the final implementation.
*   **validation**: A list of evidence items, such as CI pass/fail status or manual test results.

Sources: [schemas/pr_trajectory.schema.json:76-118](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L76-L118), [datasets/cards/limen-axon-encoder-trajectories-v0.md:41-43](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-trajectories-v0.md#L41-L43)

## Collection Pipeline

The dataset is generated through a multi-stage pipeline that ensures high signal-to-noise ratios by filtering bot noise and redacting sensitive information.

```mermaid
flowchart TD
    A[Raw GitHub PRs] --> B[scripts/collect_pr_records.py]
    B --> C[datasets/raw/ - Gitignored]
    C --> D[scripts/build_trajectory_jsonl.py]
    D --> E[datasets/jsonl/limen-axon-encoder-v0.jsonl]
    E --> F[scripts/validate_jsonl.py]
    F --> G[Validated Dataset Card & Manifest]
```
The pipeline moves data from public GitHub history to a normalized, schema-compliant format suitable for training.

Sources: [datasets/cards/limen-axon-encoder-trajectories-v0.md:45-55](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-trajectories-v0.md#L45-L55), [README.md:61-75](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L61-L75)

## Known Limitations and Metadata

*   **Review Noise**: While noise-heavy bots (CodeRabbit, Gitar, Devin) are filtered, engineering review bots are retained, leading to high bot-to-human ratios in some threads.
*   **Truncation**: Large patches may be truncated due to a ~96 KiB trajectory budget.
*   **Redaction**: The pipeline automatically strips absolute home paths, secrets, and Gemini sunset boilerplate.
*   **Provenance**: Extracted from public PR history under the MIT license of the source repository.

Sources: [datasets/cards/limen-axon-encoder-trajectories-v0.md:31-43](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-trajectories-v0.md#L31-L43), [datasets/cards/limen-axon-encoder-v0.json:28-30](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-v0.json#L28-L30)

## Implementation Example
The following snippet demonstrates the structure of a manifest record for the security repair trajectory within this dataset.

```json
{
  "id": "Limen-Neural-axon-encoder-50",
  "pr_number": 50,
  "training_use": "repair",
  "task_type": "security",
  "domain": "security",
  "quality_score": 0.95,
  "outcome": "merged",
  "has_issue_context": true,
  "review_signal_count": 8,
  "patch_chars": 20225,
  "validation_count": 4
}
```
Sources: [datasets/manifests/limen-axon-encoder-v0.manifest.json:35-46](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/limen-axon-encoder-v0.manifest.json#L35-L46)

## Conclusion
The Limen Axon Encoder Dataset provides a high-quality foundation for training models on SNN-related engineering tasks. By focusing on the trajectory of Rust-based changes in sensory preprocessing, it bridges the gap between raw code and the engineering reasoning process. Future updates (Wave B) are planned to expand coverage to neuromodulation and SpikeStream components.

Sources: [STATUS.md:27-31](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L27-L31), [README.md:3-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L8)

### Grok Ozempic Dataset

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [datasets/cards/grok-ozempic-v0.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/grok-ozempic-v0.json)
- [datasets/manifests/grok-ozempic-v0.manifest.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/grok-ozempic-v0.manifest.json)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `50ae733` (main @ 0.1.0)*
