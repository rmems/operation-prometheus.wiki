<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# GitHub PR Collector

The GitHub PR Collector is a read-only tool designed to extract high-signal engineering artifacts from public GitHub repositories. Its primary purpose is to capture "engineering trajectories"—the reasoning, debugging, and validation processes behind software changes—rather than just the final source code. These extracted artifacts are transformed into structured training datasets for coding assistants and research agents.

Sources: [README.md:3-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L12), [scripts/collect_pr_records.py:3-7](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/collect_pr_records.py#L3-L7)

## System Architecture

The collector is part of a larger pipeline that follows a specific data flow: extraction of raw records, normalization to a schema-compliant format, and final validation. The collector specifically handles the first phase, interacting with the GitHub REST API to gather pull request data, comments, reviews, commits, and check runs.

```mermaid
flowchart TD
    CLI[CLI: collect_pr_records.py] --> Client[lib/github_client.py]
    Client --> GitHub[GitHub REST API]
    GitHub -- JSON/Diff --> Client
    Client -- Raw Data --> Record[lib/raw_record.py]
    Record --> Storage[(datasets/raw/)]
```
The diagram above illustrates the vertical flow from user input to local raw storage.
Sources: [scripts/collect_pr_records.py:102-132](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/collect_pr_records.py#L102-L132), [README.md:73-89](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L73-L89)

## Components and Data Flow

### GitHub Client (`github_client.py`)
The `GitHubClient` is a specialized, rate-limit-aware wrapper for the GitHub REST API. It strictly enforces HTTPS and provides methods for paginated data retrieval and automatic throttling based on `X-RateLimit-Remaining` headers.

Key functionalities include:
*   **Authentication:** Utilizes a `GITHUB_TOKEN` for higher rate limits.
*   **Throttling:** Automatically sleeps when rate limits are low to avoid 403 errors.
*   **Pagination:** Implements `paginate` and `get_all` to handle multi-page API responses using the `Link` header.

Sources: [scripts/lib/github_client.py:27-46](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L27-L46), [scripts/lib/github_client.py:117-130](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L117-L130)

### Raw Record Assembly (`raw_record.py`)
The `raw_record.py` module orchestrates the collection of multiple API endpoints into a single `raw_pr_record_v0` object. It performs a comprehensive sweep of a PR's history.

| Endpoint Category | Data Collected |
| :--- | :--- |
| **Pull Request** | Title, body, state, merge status, labels, and SHA hashes. |
| **Feedback** | Issue comments, review comments, and formal reviews. |
| **History** | Commits (messages and authors) and changed files (with patches). |
| **Validation** | Check runs (CI results) and combined commit statuses. |
| **Provenance** | Linked issues identified via "Closes" or "Fixes" keywords. |

Sources: [scripts/lib/raw_record.py:186-267](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L186-L267)

### Logic Flow for PR Collection
The collection process follows a sequence diagram to ensure all relevant signals (code, review, and validation) are captured.

```mermaid
sequenceDiagram
    participant C as Collector
    participant G as GitHub API
    participant FS as File System

    C->>G: GET /pulls/{number}
    G-->>C: PR Metadata
    C->>G: GET /comments & /reviews
    G-->>C: Review Signals
    C->>G: GET /commits & /files
    G-->>C: Code State/Patch
    C->>G: GET /check-runs
    G-->>C: Validation Evidence
    C->>FS: write_raw_record()
    Note right of FS: Saves to datasets/raw/
```
The sequence above shows the synchronous gathering of diverse engineering signals.
Sources: [scripts/lib/raw_record.py:133-184](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L133-L184)

## Data Collection Policies

The collector operates under strict "Prime Directives" to maintain data hygiene and repository size:
*   **Read-Only:** The tool performs no write operations to GitHub.
*   **Public History Only:** It explicitly rejects private repositories to ensure the training corpus is derived from public engineering history.
*   **Sanitization:** The `scan_and_sanitize_obj` function is called before saving to redact secrets, home paths, and sensitive tokens (e.g., `ghp_` tokens).
*   **Git Hygiene:** Raw dumps are saved to `datasets/raw/`, which is excluded from version control via `.gitignore`.

Sources: [AGENTS.md:7-13](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L7-L13), [scripts/lib/raw_record.py:171-180](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L171-L180), [scripts/lib/raw_record.py:268-271](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L268-L271)

## Key Implementation Details

### Linked Issue Extraction
The collector parses PR bodies and commit messages for GitHub closing keywords (e.g., `Closes: #10`, `Fixes: #74`) to link relevant issue context to the trajectory.

```python
## scripts/lib/raw_record.py:18-24
_CLOSE_KW = r"(?:close[sd]?|closing|fix(?:e[sd])?|fixing|resolve[sd]?|resolving)"
_CLOSE_SEP = r"(?:\*+)?(?::\*+|:)?\**\s+"
CLOSES_RE = re.compile(rf"(?i)\b{_CLOSE_KW}{_CLOSE_SEP}#(\d+)\b")
```
Sources: [scripts/lib/raw_record.py:18-35](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L18-L35)

### Storage and Sidecars
To keep the main JSON record manageable, unified diffs exceeding a specific threshold (default 256 KiB) are offloaded into a sidecar `.diff` file.

Sources: [scripts/lib/raw_record.py:284-297](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L284-L297)

## Inventory-driven mode (v0.7)

Since GH#72, `collect_pr_records.py` also runs in **inventory-driven batch mode** for the v0.7 exhaustive corpus: `--inventory` points at the frozen [Eligibility Ledger](Eligibility-Ledger) (a `candidates.jsonl` or ledger directory), `--states` selects candidate states, and `--snapshots` enables content-addressed snapshots. Work items are sorted by `(repo, pr_number, item_id)` for a deterministic collection order; per-PR shards with SHA-256 resume documents make the run resumable and idempotent. This mode emits [Trajectory v1](Trajectory-v1-Schema) records. Full detail: [Event Collector](Event-Collector).

## Conclusion
The GitHub PR Collector provides the foundational data layer for Operation Prometheus. By transforming unstructured GitHub interactions into structured, sanitized, and high-signal raw records, it enables the subsequent normalization and creation of trajectories suitable for advanced machine learning tasks.

### Trajectory JSONL Builder

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/build_trajectory_jsonl.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/build_trajectory_jsonl.py)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
- [scripts/validate_jsonl.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py)
- [scripts/lib/raw_record.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py)
- [tests/test_collect_and_normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
