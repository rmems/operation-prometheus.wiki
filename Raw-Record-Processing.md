<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Raw Record Processing

Raw Record Processing is the core data ingestion and transformation pipeline of Operation Prometheus. Its purpose is to extract high-signal engineering artifacts from public GitHub repositories—such as pull requests, reviews, and CI status—and transform them into structured, schema-compliant JSONL trajectory datasets. This processed data is designed to capture the reasoning, debugging, and validation steps behind software engineering for use in training coding assistants and research agents.

The process is divided into two primary phases: collection (gathering raw data from GitHub APIs) and normalization (cleaning, filtering, and mapping data to a standardized schema). The system prioritizes "read-only" operations to ensure repository safety and enforces strict data hygiene by redacting secrets and filtering out non-human bot noise.

Sources: [README.md:1-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L15), [scripts/lib/raw_record.py:84-88](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L84-L88)

## Data Collection Architecture

The collection phase utilizes a `GitHubClient` to fetch comprehensive pull request records. It aggregates data from multiple endpoints including pull request metadata, issue comments, review comments, commits, file changes, and unified diffs.

```mermaid
flowchart TD
    Start[collect_pr] --> GH_API{GitHub API}
    GH_API --> PR_Meta[Pull Request Data]
    GH_API --> Comments[Issue & Review Comments]
    GH_API --> Reviews[PR Reviews]
    GH_API --> Diff[Unified Diff]
    GH_API --> Checks[Check Runs & Status]
    PR_Meta --> Logic{Privacy Check}
    Logic -- Private --> Error[GitHubError]
    Logic -- Public --> Aggregate[Assemble Raw Record]
    Comments --> Aggregate
    Reviews --> Aggregate
    Diff --> Aggregate
    Checks --> Aggregate
    Aggregate --> Sanitize[Sanitize & Scan]
    Sanitize --> Output[Raw JSON Record]
```
The diagram illustrates the flow from initial GitHub API requests to the assembly of a sanitized raw record.
Sources: [scripts/lib/raw_record.py:165-225](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L165-L225), [scripts/lib/raw_record.py:270-285](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L270-L285)

### Key Collection Components
*   **Privacy Guard**: The system strictly refuses to collect data from private repositories, checking the `private` flag on both base and head repositories.
*   **Linked Issue Discovery**: It parses PR bodies and commit messages for GitHub closing keywords (e.g., "Closes #10", "Fixes #75") to establish provenance links.
*   **Slimming Functions**: Raw API payloads are reduced to essential fields using functions like `_slim_comment`, `_slim_review`, and `_slim_file` to keep records manageable.
*   **Sanitization**: Every collected record undergoes a scan to detect and redact potential secrets before being written to disk.

Sources: [scripts/lib/raw_record.py:46-77](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L46-L77), [scripts/lib/raw_record.py:186-196](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L186-L196), [scripts/lib/raw_record.py:255-275](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L255-L275)

## Normalization and Schema Mapping

Normalization transforms the raw, noisy GitHub data into a "trajectory" object compliant with the `pr_trajectory_v0` schema. This involves filtering automated bot noise, extracting structured validation evidence, and determining the primary engineering intent.

```mermaid
sequenceDiagram
    participant R as Raw JSON
    participant N as Normalizer
    participant B as Bot Filter
    participant S as Schema V0
    
    R->>N: normalize_record(raw, card)
    N->>B: strip_bot_boilerplate()
    B-->>N: Clean Markdown
    N->>N: extract_validation()
    N->>N: extract_patch() (filtering noise files)
    N->>N: training_use_for()
    N->>S: Validate against JSON Schema
    S-->>N: Success
    N-->>R: Trajectory JSON
```
This sequence shows the transformation steps from a raw record to a schema-validated trajectory.
Sources: [scripts/lib/normalize.py:614-650](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L614-L650), [tests/test_collect_and_normalize.py:59-67](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L59-L67)

### Noise Filtering and Bot Detection
Operation Prometheus maintains a list of `BOT_LOGIN_MARKERS` (e.g., dependabot, codecov) and boilerplate markers to remove non-human noise. However, it retains "engineering review" bots like `gemini-code-assist` via an allowlist, as they provide actionable review signals.

| Filter Type | Description | Markers / Rules |
| :--- | :--- | :--- |
| **User Filter** | Excludes comments from known automation accounts. | `dependabot`, `renovate`, `github-actions`, etc. |
| **Boilerplate** | Strips automated footers from PR descriptions. | `CodeAnt-AI Description`, `CURSOR_SUMMARY` |
| **Patch Noise** | Removes local configuration or ephemeral files. | `remotes.txt`, `.env`, `.beads/`, `.claude/` |
| **Review Apps** | Categorizes bot checks separately from CI validation. | `coderabbit`, `kilo`, `sonar`, `semgrep` |

Sources: [scripts/lib/bots.py:9-35](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L9-L35), [scripts/lib/normalize.py:14-38](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L14-L38), [scripts/lib/normalize.py:535-545](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L535-L545)

### Validation Extraction Logic
The system parses the `## Validation` or `## Testing` sections of a PR body to determine the outcome. It uses complex regex patterns to differentiate between real failures and "expected failures" in negative test cases.

*   **Positive Confirmation**: Terms like "0 tests failed" or "all green" result in a `pass` status.
*   **Expected Failures**: Phrases like "Negative test confirms failure behavior" are correctly identified as successful validations.
*   **Contradictions**: If a record says "Expected failure was not observed," the validation is marked as `fail` because the negative test did not trigger as intended.

Sources: [scripts/lib/normalize.py:355-385](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L355-L385), [scripts/lib/normalize.py:440-470](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L440-L470), [tests/test_collect_and_normalize.py:118-124](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L118-L124)

## Data Structures and Field Mapping

The following table summarizes how key fields from the `pr_trajectory_v0` schema are derived during processing.

| Schema Field | Source / Logic | Description |
| :--- | :--- | :--- |
| `id` | `repo-pr_number` | Unique identifier (e.g., `rmems-corinth-canal-89`). |
| `task_type` | `TITLE_TASK_HINTS` or Labels | Enum: `bugfix`, `feature`, `refactor`, `security`, etc. |
| `patch` | `_load_diff_text` | Filtered unified diff, truncated at ~96 KiB. |
| `training_use`| `TRAINING_USE_OVERRIDE` or Card | Primary signal: `repair`, `validation`, `review-to-patch`. |
| `quality_score`| `score_quality()` | Heuristic score (0-1) based on signal density. |

Sources: [schemas/pr_trajectory.schema.json:20-135](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L20-L135), [scripts/lib/normalize.py:73-100](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L73-L100), [scripts/lib/normalize.py:625-660](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L625-L660)

## Implementation Details

### Patch Processing
The normalizer filters unified diffs to remove sensitive or irrelevant files.
```python
## From scripts/lib/normalize.py
def _is_noise_patch_path(path: str | None) -> bool:
    if not path:
        return False
    # ... (header parsing)
    base = Path(cleaned).name.lower()
    if base in ("remotes.txt", ".env"):
        return True
    if any(seg in (".beads", ".claude", ".kilo") for seg in low.split("/")[:-1]):
        return True
    return False
```
Sources: [scripts/lib/normalize.py:532-550](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L532-L550)

### Linked Issue Extraction
The `raw_record.py` module uses regex to capture various forms of issue references.
```python
## From scripts/lib/raw_record.py
CLOSES_RE = re.compile(rf"(?i)\b{_CLOSE_KW}{_CLOSE_SEP}#(\d+)\b")
CLOSES_FULL_RE = re.compile(
    rf"(?i)\b{_CLOSE_KW}{_CLOSE_SEP}"
    r"https://github\.com/([\w.-]+)/([\w.-]+)/issues/(\d+)\b"
)
```
Sources: [scripts/lib/raw_record.py:22-30](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L22-L30)

Raw Record Processing serves as the foundation for the Operation Prometheus trajectory forge. By systematically gathering multi-modal data from GitHub and applying rigorous normalization and filtering, the project ensures that the resulting datasets represent high-quality engineering reasoning while remaining free from private data and automated noise.

### Data Policy & Hygiene

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [datasets/README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [scripts/lib/secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py)
- [tests/test_bots_and_secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `50ae733` (main @ 0.1.0)*
