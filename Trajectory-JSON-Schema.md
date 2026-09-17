<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Trajectory JSON Schema

Operation Prometheus utilizes a structured JSON schema, designated as **PR Trajectory v0**, to define the format of software-engineering trajectories extracted from public GitHub Pull Requests (PRs). The primary purpose of this schema is to transform raw engineering artifacts—such as issue descriptions, code patches, and review comments—into a standardized format suitable for training local coding assistants and research agents.
Sources: [README.md:3-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L8), [schemas/pr_trajectory.schema.json:4-6](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L4-L6)

The schema captures the lifecycle of a software change, following a "Prime Directive" of preserving the trajectory: `issue/review signal -> code state -> patch/fix -> validation -> outcome`. This structured data allows for specialized training tasks, including repair, autocomplete, and review-to-patch conversion.
Sources: [README.md:12-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L12-L20), [AGENTS.md:7-9](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L7-L9)

## Trajectory v1 (forward format)

**New:** [Trajectory v1 Schema](Trajectory-v1-Schema) (GH#59) is the lossless, event-sourced trajectory format with a provenance envelope — an append-only event log where every event carries an auditable evidence anchor (non-empty `evidence_references` or a hex git OID in `code_state`, enforced since GH#70). v1 is what the inventory-driven [Event Collector](Event-Collector) emits. This page documents the v0 line (`pr_trajectory_v0`) used by the 21 extracted datasets.

## Core Data Structure

The schema defines a top-level object with a set of mandatory properties that ensure each trajectory record contains sufficient metadata and engineering context for training.
Sources: [schemas/pr_trajectory.schema.json:7-22](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L7-L22)

### Required Fields
The following table outlines the essential fields required for a valid trajectory record according to the v0 schema:

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | string | A stable identifier for the record (e.g., `repo-pr-123`). |
| `repo` | string | GitHub repository in `owner/repo` format. |
| `pr_number` | integer | The specific pull request number. |
| `source_urls` | array | Public GitHub URLs for provenance (must include canonical PR URL). |
| `language` | string | Primary programming language (e.g., Rust, Python). |
| `domain` | string | Application domain (e.g., ML-infra, systems). |
| `task_type` | string | Classification of task (e.g., bugfix, feature, refactor). |
| `before_context`| string | Code or state description prior to the patch. |
| `patch` | string | Unified diff or structured patch representing the change. |
| `validation` | array | List of validation events (CI runs, test results). |
| `outcome` | string | Final state of the PR (e.g., merged, closed). |
| `training_use` | string | Intended training signal (e.g., repair, autocomplete). |

Sources: [schemas/pr_trajectory.schema.json:24-150](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L24-L150), [datasets/examples/trajectory-v0-example.json:2-27](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/examples/trajectory-v0-example.json#L2-L27)

### Relationship and Logic Flow
The schema enforces specific logical relationships between fields. For example, if the `training_use` is set to `review-to-patch`, the `review_signals` array becomes mandatory.
Sources: [schemas/pr_trajectory.schema.json:154-165](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L154-L165)

The following diagram illustrates the conceptual flow of data from raw GitHub extraction to a schema-compliant trajectory:

```mermaid
flowchart TD
    Raw[Raw GitHub PR Data] --> Extract[Extraction Script]
    Extract --> Norm[Normalization lib/normalize.py]
    
    subgraph Schema_v0 [PR Trajectory v0]
        Metadata[Repo, ID, Language]
        Context[Issue Context, Before Context]
        Patch[Unified Diff / Patch]
        Signals[Review Signals]
        Val[Validation Events]
    end
    
    Norm --> Metadata
    Norm --> Context
    Norm --> Patch
    Norm --> Signals
    Norm --> Val
    
    Metadata --> Valid{Validate}
    Context --> Valid
    Patch --> Valid
    Signals --> Valid
    Val --> Valid
    
    Valid -- Pass --> JSONL[Final JSONL Record]
```
The diagram shows how various components of a PR are mapped into the schema fields during normalization.
Sources: [scripts/lib/normalize.py:1020-1060](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L1020-L1060), [README.md:73-81](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L73-L81)

## Key Components and Sub-Schemas

### Task Classification and Training Use
The schema categorizes engineering work using predefined enums, allowing models to be trained on specific types of trajectories.
Sources: [schemas/pr_trajectory.schema.json:70-85](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L70-L85), [schemas/pr_trajectory.schema.json:134-145](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L134-L145)

*   **Task Types:** `bugfix`, `feature`, `refactor`, `docs`, `test`, `perf`, `security`, `chore`, `other`.
*   **Training Uses:** `repair`, `autocomplete`, `review-to-patch`, `bug-prediction`, `validation`, `other`.

### Validation and Review Signals
Validation events and review feedback are captured in structured arrays to provide "process-supervision" signals.
Sources: [schemas/pr_trajectory.schema.json:106-126](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L106-L126), [schemas/pr_trajectory.schema.json:88-105](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L88-L105)

```mermaid
classDiagram
    class Trajectory {
        +String id
        +String patch
        +String outcome
    }
    class Validation {
        +Enum type
        +Enum result
        +String detail
    }
    class ReviewSignal {
        +String author
        +String comment
        +String suggestion
    }
    Trajectory "1" -- "*" Validation : validation
    Trajectory "1" -- "*" ReviewSignal : review_signals
```
The class diagram represents the one-to-many relationship between a trajectory record and its associated validation events and review signals.
Sources: [schemas/pr_trajectory.schema.json:88-126](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L88-L126)

## Validation Policy and Hygiene

Beyond standard JSON Schema validation, the project implements a "strict policy" for data hygiene, enforced via `scripts/validate_jsonl.py`. This ensures that sensitive information is not committed to the repository.
Sources: [scripts/validate_jsonl.py:46-77](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py#L46-L77)

### Policy Constraints
*   **Canonical URL:** The `source_urls` field must contain the canonical GitHub PR URL.
*   **Secret Redaction:** No secret-like token patterns (e.g., AWS keys, GitHub PATs) are allowed in any string field.
*   **Path Anonymization:** Absolute user-home paths (e.g., `/home/user`, `/Users/name`, `C:\Users\`) are prohibited.
Sources: [scripts/validate_jsonl.py:53-76](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py#L53-L76), [AGENTS.md:15-18](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L15-L18)

```python
## Example of policy check in scripts/validate_jsonl.py
def policy_errors(record: dict, lineno: int, filename: str) -> list[str]:
    errors: list[str] = []
    # ... check for canonical URL ...
    # ... scan raw strings for home paths or secrets ...
    if home_hit:
        errors.append(f"  {filename}:{lineno} [policy] - absolute user-home path present")
    return errors
```
Sources: [scripts/validate_jsonl.py:46-77](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py#L46-L77)

## Implementation in the Workflow

The schema is central to the `build_trajectory_jsonl.py` script, which converts raw JSON records into the final format. Each record is validated against `pr_trajectory.schema.json` using the `jsonschema` library before being written to a `.jsonl` file.
Sources: [scripts/build_trajectory_jsonl.py:114-135](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/build_trajectory_jsonl.py#L114-L135)

```mermaid
sequenceDiagram
    participant S as Script (build_trajectory_jsonl.py)
    participant N as Normalizer (normalize.py)
    participant V as Validator (validate_jsonl.py)
    
    S->>N: Pass raw PR record
    N-->>S: Return schema-conforming dict
    S->>V: Validate against JSON Schema
    V-->>S: Return pass/fail
    alt is valid
        S->>S: Write to .jsonl file
    else is invalid
        S->>S: Report error/Skip record
    end
```
The sequence diagram illustrates the validation gate through which every trajectory record must pass.
Sources: [scripts/build_trajectory_jsonl.py:108-140](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/build_trajectory_jsonl.py#L108-L140), [scripts/validate_jsonl.py:133-146](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py#L133-L146)

## Summary

The Trajectory JSON Schema provides the rigorous structure necessary for Operation Prometheus to transform messy, public engineering history into high-signal training data. By enforcing mandatory fields like `patch`, `validation`, and `before_context`, and applying strict security and privacy policies, the schema ensures that the resulting datasets are both technically useful for machine learning and safe for public distribution.
Sources: [README.md:1-24](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L24), [schemas/pr_trajectory.schema.json:1-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L1-L8)

### Dataset Cards & Manifests

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [datasets/README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md)
- [datasets/cards/corinth-canal-v0.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json)
- [datasets/cards/corinth-canal-trajectories-v0.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md)
- [datasets/manifests/corinth-canal-v0.manifest.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [datasets/cards/limen-axon-encoder-v0.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/limen-axon-encoder-v0.json)

</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
