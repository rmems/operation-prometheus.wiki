<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Training Uses & Future Research

Operation Prometheus is a software-engineering trajectory forge designed to extract high-signal engineering artifacts from public repositories. The project transforms these artifacts into structured training datasets intended for local coding assistants, research agents, and neuromorphic experiments. By focusing on the "engineering trajectory"—the path from issue identification to implementation, review, and validation—the system captures the underlying reasoning and repair processes often lost in raw source code training.

Sources: [README.md:3-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L15), [AGENTS.md:3-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L3-L8)

## Dataset Classification and Training Use Buckets

The project categorizes engineering data into specific "training use" buckets. These buckets define the primary signal that a given pull request (PR) trajectory provides for machine learning models. The normalization process maps raw PR categories to a strictly defined set of enums within the project's schema.

### Core Training Enums
The primary training signals currently supported in the `pr_trajectory_v0` schema include:

*   **repair:** Focused on issue-to-patch fix cycles, dequantization pathways, and bug resolution.
*   **validation:** Used for evidence checklists, multi-tier testing, and CI/CD discipline training.
*   **review-to-patch:** Captures the transformation of review signals (comments/suggestions) into code changes.
*   **autocomplete:** Standard code completion signal.
*   **bug-prediction:** Data for identifying potential fault locations based on historical trajectories.
*   **other:** A catch-all for features, refactors, and other tasks not covered by specific enums.

Sources: [schemas/pr_trajectory.schema.json:157-164](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L157-L164), [scripts/lib/normalize.py:44-52](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L44-L52), [datasets/cards/corinth-canal-trajectories-v0.md:36-41](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L36-L41)

### Logic Flow for Training Use Mapping
The `normalize.py` script contains the logic for determining the training use based on dataset "cards" or manual overrides.

```mermaid
flowchart TD
    Start[Raw PR Record] --> OverrideCheck{Is PR in Override Table?}
    OverrideCheck -- Yes --> UseOverride[Assign Manual Override Value]
    OverrideCheck -- No --> CardBucket{PR in Card Bucket?}
    CardBucket -- Yes --> MapBucket[Map Bucket to Schema Enum]
    CardBucket -- No --> DefaultOther[Default to 'other']
    
    MapBucket --> FinalValue[Final training_use Value]
    UseOverride --> FinalValue
    DefaultOther --> FinalValue
```
*The diagram illustrates the priority sequence for assigning a training use classification to a trajectory record.*
Sources: [scripts/lib/normalize.py:84-106](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L84-L106), [scripts/lib/normalize.py:126-132](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L126-L132)

## Research Applications

Operation Prometheus is explicitly built to support several advanced research initiatives, moving beyond simple Large Language Model (LLM) fine-tuning.

### SAAQ and Neuromorphic Research
A major goal of the project is to provide data for **SAAQ (Spiking Adaptive Activity Quantization)** and **Spikenaut** research. This involves:
*   Extracting trajectories related to Mixture of Experts (MoE) architecture and SNN (Spiking Neural Network) quantization.
*   Capturing hardware-specific signals, such as GPU-compute and CUDA validation ladders, as seen in the `corinth-canal` and `grok-ozempic` datasets.
*   Supporting neuromodulator gain curve research and SNN sensory preprocessing library development.

Sources: [README.md:17-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L17-L25), [datasets/cards/corinth-canal-v0.json:5-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json#L5-L15), [datasets/cards/limen-axon-encoder-v0.json:3-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-v0.json#L3-L10)

### Process Supervision for Coding Agents
The datasets are intended for Supervised Fine-Tuning (SFT) and process-supervision. This helps agents learn not just the final code state, but the **validation discipline**:
*   **Narrative Buckets:** Grouping PRs into narratives like "Quantization repair" or "CUDA validation discipline" to provide thematic training signals.
*   **Review Noise Filtering:** Scripts like `lib/bots.py` strip automated bot noise while retaining "high-signal" engineering review bots (e.g., Gemini Code Assist, Codex) to train agents on responding to actionable feedback.

Sources: [datasets/cards/corinth-canal-trajectories-v0.md:28-41](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md#L28-L41), [scripts/lib/bots.py:28-42](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L28-L42), [STATUS.md:34-38](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L34-L38)

## Future Development Roadmap

The project's evolution is tracked through sprint statuses, focusing on expanding the variety of engineering signals and the sophistication of the extraction pipeline.

### Upcoming Research & Engineering Gaps
| Feature/Gap | Description | Source |
| :--- | :--- | :--- |
| **Schema v0.1** | Adding `feature` as a first-class enum value in `training_use`. | [STATUS.md:46](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L46) |
| **SFT Export Adapter** | A tool to convert JSONL trajectories into chat/process-supervision pairs. | [STATUS.md:47](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L47) |
| **Review Deduplication** | Logic to deduplicate signals (Issue #18) for higher quality review-to-patch datasets. | [STATUS.md:43](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L43) |
| **Limen Wave B/C** | Expanding data extraction to include SpikeStream, kinetic-signals, and limbic-critic. | [STATUS.md:31-45](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L31-L45) |
| **Neuromorphic Experiments** | Future experiments leveraging the structured trajectories for neuromorphic model training. | [README.md:6-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L6-L15) |

Sources: [STATUS.md:27-47](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L27-L47), [README.md:6-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L6-L25)

### Trajectory Lifecycle Diagram
The project captures the following lifecycle to ensure future research models understand the "Outcome" of an engineering decision.

```mermaid
sequenceDiagram
    participant I as Issue/Motivation
    participant C as Code State (Before)
    participant R as Review Signal
    participant P as Patch/Fix
    participant V as Validation (CI/Manual)
    participant O as Outcome (Merge/Close)

    I->>C: Identifies need
    C->>P: Initial Implementation
    P->>R: Code Review
    R->>P: Revision based on feedback
    P->>V: Testing/CI Run
    V-->>P: If Fail: Fix
    V->>O: If Pass: Merge
```
*This sequence shows the trajectory of an engineering artifact from initial context to final merge outcome.*
Sources: [README.md:10-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L10-L15), [AGENTS.md:10-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L10-L12), [schemas/pr_trajectory.schema.json:11-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L11-L25)

## Conclusion
Operation Prometheus serves as a bridge between traditional software engineering history and advanced AI research. By prioritizing structured engineering trajectories over static code, it provides the necessary signal for training next-generation coding assistants capable of reasoning, debugging, and validating their own implementations in specialized domains like neuromorphic computing and ML infrastructure.

Sources: [README.md:3-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L8), [AGENTS.md:10-18](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L10-L18)


## Testing & Quality Assurance

### Testing Suite Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test_collect_and_normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py)
- [tests/test_bots_and_secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py)
- [tests/test_github_client.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_github_client.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)
</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
