<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Trajectory Extraction Pipeline

The Trajectory Extraction Pipeline is the core data engineering system of Operation Prometheus. Its purpose is to extract high-signal software engineering artifacts from public GitHub repositories—specifically Pull Requests (PRs)—and transform them into structured, schema-compliant JSONL datasets. These datasets capture the "engineering trajectory," which includes the progression from an issue or motivation through implementation, review, fix, and validation to a final outcome.

The pipeline operates in three distinct phases: collection of raw data, normalization into a unified schema, and validation against both structural schemas and data hygiene policies. This process ensures that training signals for coding assistants and research agents are high-quality, redacted of secrets, and focused on actionable engineering reasoning.

Sources: [README.md:3-13](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L13), [AGENTS.md:3-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L3-L8)

## Pipeline Architecture and Data Flow

The extraction process is designed as a linear, read-only pipeline that moves data from the public GitHub API to local, curated datasets.

```mermaid
flowchart TD
    A[GitHub API] -->|Collection| B[Raw PR Records]
    B -->|Normalization| C[Trajectory JSONL]
    D[Dataset Cards] -.->|Metadata Overlay| C
    C -->|Validation| E[Verified Datasets]
    
    subgraph Phase 1: scripts/collect_pr_records.py
    B
    end
    
    subgraph Phase 2: scripts/build_trajectory_jsonl.py
    C
    end
    
    subgraph Phase 3: scripts/validate_jsonl.py
    E
    end
```
The diagram shows the transformation of public engineering history into structured training data through three functional phases.
Sources: [README.md:76-88](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L76-L88), [scripts/lib/raw_record.py:127-210](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L127-L210), [scripts/lib/normalize.py:461-510](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L461-L510)

### Phase 1: Raw Collection
The collection phase uses `scripts/collect_pr_records.py` (supported by `scripts/lib/raw_record.py`) to fetch comprehensive metadata for a specific PR. This includes pull request details, issue comments, review comments, commits, files, diffs, and check-run status.

*   **Security Guardrails:** The collector explicitly rejects any PR associated with a private repository to ensure only public history is processed.
*   **Secret Redaction:** Raw records are scanned and sanitized for secrets before being written to disk.
*   **Storage:** Data is stored in `datasets/raw/` (gitignored) as `pr-N.json` files, with large diffs optionally moved to `.diff` sidecar files to keep JSON sizes manageable.

Sources: [scripts/lib/raw_record.py:133-145](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L133-L145), [scripts/lib/raw_record.py:228-245](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L228-L245)

### Phase 2: Normalization and Enrichment
The normalization phase, executed via `scripts/build_trajectory_jsonl.py`, transforms raw API dumps into the canonical "Trajectory v0" format.

```mermaid
sequenceDiagram
    participant B as build_trajectory_jsonl
    participant N as lib/normalize
    participant Q as lib/quality
    participant F as JSONL File
    
    B->>N: load_raw_record(path)
    B->>N: normalize_record(raw, card)
    activate N
    N->>N: extract_issue_context()
    N->>N: extract_patch()
    N->>N: extract_validation()
    N->>Q: score_quality(traj, raw)
    Q-->>N: float [0, 1]
    deactivate N
    N-->>B: trajectory_dict
    B->>B: validate_schema(trajectory_dict)
    B->>F: append_line(json_string)
```
The sequence demonstrates the internal logic of the normalizer as it processes raw records into schema-compliant trajectory lines.
Sources: [scripts/build_trajectory_jsonl.py:100-145](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/build_trajectory_jsonl.py#L100-L145), [scripts/lib/normalize.py:461-510](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L461-L510)

Key normalization tasks include:
*   **Bot Filtering:** Identifying and stripping automated review noise (e.g., Codecov, Dependabot) using `scripts/lib/bots.py` while retaining actionable engineering bots like Gemini or Codex.
*   **Validation Extraction:** Parsing PR bodies and CI check results to determine if a trajectory represents a "pass," "fail," or "flaky" outcome.
*   **Heuristic Quality Scoring:** Assigning a score between 0 and 1 based on the presence of reviews, issue context, and successful validation.

Sources: [scripts/lib/bots.py:13-88](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L13-L88), [scripts/lib/normalize.py:276-377](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L276-L377), [scripts/lib/quality.py:17-39](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/quality.py#L17-L39)

### Phase 3: Validation and Hygiene
The final phase uses `scripts/validate_jsonl.py` to ensure dataset integrity. It performs two types of checks:
1.  **Schema Validation:** Ensures the JSONL adheres to `schemas/pr_trajectory.schema.json`.
2.  **Strict Policy Enforcement:** Enforces data hygiene, such as verifying the presence of canonical PR URLs and ensuring no absolute local home paths (e.g., `/home/user`) or secret-like patterns remain in the text.

Sources: [scripts/validate_jsonl.py:58-95](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py#L58-L95)

### Phase 4: Inventory-driven event collection (v0.7 line)

For the v0.7 exhaustive corpus, collection is driven by the frozen [Eligibility Ledger](Eligibility-Ledger) rather than hand-picked PR lists (GH#72):

```bash
python scripts/collect_pr_records.py \
  --inventory datasets/inventory/v0.7 \
  --states quarantined,included_positive,included_negative,watchlist_open \
  --snapshots \
  --continue-on-error
```

Each PR becomes one content-addressed shard (atomic write + SHA-256 in the resume document); interruptions leave items `in_progress`/`failed` for retry. Raw output lives under `$PROMETHEUS_DATA_ROOT` outside the repo. This mode emits the event-sourced [Trajectory v1](Trajectory-v1-Schema) format with per-event evidence anchors. See [Event Collector](Event-Collector).

### Phase 5: Deterministic corpus shard merge

The three v0.7 shards (assigned by `sha256(repository_node_id) % 3`) are merged byte-identically into one global manifest via `scripts/merge_corpus_shards.py` (GH#73) — no recollection, no relabeling. See [Corpus Shard Merge](Corpus-Shard-Merge).

## Data Structures and Schema

The pipeline produces records that follow the PR Trajectory v0 schema. This schema is designed to provide all necessary signals for supervised fine-tuning (SFT) and process-supervision.

### Core Trajectory Fields
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | string | Stable identifier (e.g., `repo-pr-number`). |
| `repo` | string | GitHub repository in `owner/repo` format. |
| `pr_number` | integer | The PR number. |
| `language` | string | Primary programming language (e.g., Rust, Python). |
| `task_type` | enum | classification: `bugfix`, `feature`, `refactor`, etc. |
| `training_use` | enum | Intended signal: `repair`, `validation`, `review-to-patch`, etc. |
| `patch` | string | Unified diff representing the implementation or fix. |
| `validation` | array | List of CI/test events with `type`, `result`, and `detail`. |

Sources: [schemas/pr_trajectory.schema.json:23-146](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L23-L146)

### Validation Result Logic
The pipeline interprets complex engineering signals to determine validation outcomes:
*   **Pass:** CI success, 0 failures in test summaries, or prose confirming expected behavior.
*   **Fail:** CI failure, unchecked checkboxes in PR bodies, or prose indicating regression.
*   **Other:** Used when no structured evidence is found, or for supplemental review app signals.

Sources: [scripts/lib/normalize.py:276-377](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L276-L377)

## Implementation Details

### Secret and Noise Filtering
The pipeline employs aggressive filtering to remove non-engineering signal from patches and descriptions.

```python
## From scripts/lib/normalize.py:417-434
_NOISE_PATCH_BASENAMES = frozenset({
    "remotes.txt",
    ".env",
    ".env.local",
})

_NOISE_PATCH_DIRS = (".beads", ".claude", ".kilo")

def _is_noise_patch_path(path: str | None) -> bool:
    # Logic to identify local agent state and environment configs
    ...
```
Sources: [scripts/lib/normalize.py:417-440](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L417-L440)

### Bot Filtering and Section Extraction
`scripts/lib/bots.py` provides utilities to strip boilerplate and extract specific sections from Markdown text. It uses keyword matching to find headings like "Summary," "Testing," or "Motivation."

```python
## From scripts/lib/bots.py:186-215
def extract_section(markdown: str, heading_keywords: tuple[str, ...]) -> str | None:
    """Extract a markdown section whose heading title matches any keyword."""
    ...
```
Sources: [scripts/lib/bots.py:186-215](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L186-L215)

## Summary
The Trajectory Extraction Pipeline provides a robust, reproducible workflow for creating high-fidelity engineering datasets. By automating the collection from GitHub, normalizing disparate API responses into a unified trajectory schema, and enforcing strict data hygiene policies, the system ensures that the resulting datasets are suitable for training advanced software engineering models while maintaining security and signal purity.


## Core Features

### GitHub PR Collector

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/collect_pr_records.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/collect_pr_records.py)
- [scripts/lib/raw_record.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py)
- [scripts/lib/github_client.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
