<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Trajectory Quality Scoring

Trajectory Quality Scoring is a mechanism within Operation Prometheus used to evaluate the signal strength and research value of extracted software engineering trajectories. It provides a numerical heuristic, ranging from 0 to 1, that allows researchers and developers to filter datasets for high-signal artifacts such as meaningful bug fixes, detailed reviews, and validated implementation loops. 

The scoring system combines automated heuristics based on the structure of the normalized trajectory with manual overrides for curated shortlists. This ensures that trajectories capturing complex reasoning, debugging, and validation processes are prioritized for training coding assistants and research agents.

Sources: [README.md:5-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L5-L15), [scripts/lib/quality.py:22-24](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/quality.py#L22-L24)

## Scoring Architecture

The quality scoring logic is integrated into the normalization pipeline. When a raw Pull Request (PR) record is transformed into a schema-compliant JSONL trajectory, the `score_quality` function is invoked to assign a `quality_score`.

### Heuristic Components
The automated score starts at a baseline of **0.5** and is adjusted based on the presence of specific trajectory features:

| Feature | Score Adjustment | Logic Description |
| :--- | :--- | :--- |
| **Merged Outcome** | +0.1 | The PR was successfully merged into the codebase. |
| **Issue Context** | +0.1 | The trajectory includes a summary of the originating issue or motivation. |
| **Review Signals** | +0.1 | Key review comments or suggestions that drove changes are present. |
| **Passing Validation** | +0.1 | At least one validation event (CI, test, manual) resulted in a "pass". |
| **Commit Density** | +0.05 | The raw record contains at least 3 commits, indicating an iterative process. |
| **Redaction Warning** | -0.05 | A penalty is applied if the collection metadata contains "redacted" warnings. |

Sources: [scripts/lib/quality.py:32-49](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/quality.py#L32-L49), [schemas/pr_trajectory.schema.json:173-177](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L173-L177)

### Logic Flow

The following diagram illustrates how the scoring logic determines the final quality value for a trajectory:

```mermaid
flowchart TD
    Start([Start Scoring]) --> CheckShortlist{In Manual Shortlist?}
    CheckShortlist -- Yes --> ReturnOverride[Return Manual Score]
    CheckShortlist -- No --> SetBase[Set Base Score: 0.5]
    
    SetBase --> Outcome[Outcome == merged?]
    Outcome -- +0.1 --> Context[Has issue_context?]
    Outcome -- +0.0 --> Context
    
    Context -- +0.1 --> Reviews[Has review_signals?]
    Context -- +0.0 --> Reviews
    
    Reviews -- +0.1 --> Validation[Any Validation 'pass'?]
    Reviews -- +0.0 --> Validation
    
    Validation -- +0.1 --> RawMeta[Check Raw Metadata]
    Validation -- +0.0 --> RawMeta
    
    RawMeta --> Commits{Commits >= 3?}
    Commits -- +0.05 --> Redaction{Redacted Warning?}
    Commits -- +0.0 --> Redaction
    
    Redaction -- -0.05 --> Finalize[Clamp between 0.0 and 1.0]
    Redaction -- +0.0 --> Finalize
    
    Finalize --> End([Return Final Score])
```

The logic ensures that the highest possible heuristic score is 0.95 (before manual overrides) and the lowest is 0.45, providing a clear gradient of data quality.

Sources: [scripts/lib/quality.py:24-50](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/quality.py#L24-L50)

## Manual Shortlist Overrides

For high-signal engineering artifacts used in specific research waves (such as `corinth-canal`), manual quality scores are provided to override the heuristic calculation. These scores are typically higher for trajectories that demonstrate deep architectural changes or rigorous validation discipline.

### Corinth-Canal v0 Scores
Manual scores for the initial `corinth-canal` shortlist are defined in a mapping of `(repo, pr_number)` to a float value:

| Repository / PR | Manual Score | Focus / Significance |
| :--- | :--- | :--- |
| rmems/corinth-canal #94 | 0.94 | Repair: IQ3_M/Int4 dequantization pathways. |
| rmems/corinth-canal #89 | 0.92 | Validation: CUDA Compute Sanitizer & tier ladder. |
| rmems/corinth-canal #82 | 0.86 | Repair: Q6_K dequantization fixes. |
| rmems/corinth-canal #96 | 0.78 | Validation: Config/schema contract tooling. |
| rmems/corinth-canal #91 | 0.62 | Feature: Model onboarding experiment schemas. |
| rmems/corinth-canal #95 | 0.58 | Feature: Multi-model run matrix operations. |

Sources: [scripts/lib/quality.py:10-18](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/quality.py#L10-L18), [datasets/manifests/corinth-canal-v0.manifest.json:11-80](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json#L11-L80)

## Implementation Details

### The `score_quality` Function
The primary implementation resides in `scripts/lib/quality.py`. It accepts a normalized trajectory dictionary and an optional raw record dictionary.

```python
def score_quality(traj: dict[str, Any], raw: dict[str, Any] | None = None) -> float:
    """Heuristic quality score in [0, 1], with optional shortlist overrides."""
    repo = traj.get("repo") or ""
    pr = int(traj.get("pr_number") or 0)
    key = (repo, pr)
    
    # Check for manual overrides first
    if key in SHORTLIST_QUALITY:
        return SHORTLIST_QUALITY[key]

    score = 0.5
    # ... Heuristic adjustments ...
    
    return max(0.0, min(1.0, round(score, 2)))
```

Sources: [scripts/lib/quality.py:24-50](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/quality.py#L24-L50)

### Integration with Normalization
During the normalization process (managed in `scripts/lib/normalize.py`), the score is calculated and appended to the final trajectory object before it is serialized to JSONL.

```python
## scripts/lib/normalize.py
traj["quality_score"] = score_quality(traj, raw)
```

Sources: [scripts/lib/normalize.py:843](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L843)

## Summary
Trajectory Quality Scoring is essential for the "forge" aspect of Operation Prometheus. By quantifying the density of engineering signals—such as review loops, validation evidence, and issue provenance—the project enables the creation of high-fidelity datasets. These scores are persisted in dataset manifests, allowing for automated filtering during the training of coding assistants and neuromorphic models.

Sources: [STATUS.md:14-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L14-L20), [datasets/manifests/corinth-canal-v0.manifest.json:8-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json#L8-L10)


## Data Management & Flow

### GitHub Client Integration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/lib/github_client.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py)
- [scripts/lib/raw_record.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [tests/test_github_client.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_github_client.py)
- [tests/test_collect_and_normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py)

</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `50ae733` (main @ 0.1.0)*
