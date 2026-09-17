<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Testing Collection & Normalization

The testing framework for collection and normalization ensures the integrity of software-engineering trajectories extracted from GitHub. Its primary purpose is to validate the transformation of raw GitHub API responses into structured, schema-compliant JSONL records while enforcing data hygiene policies like secret redaction and bot filtering.

The scope of this system includes mocking GitHub REST API responses via fixtures, verifying schema adherence using `jsonschema`, and testing edge cases in heuristic-based logic such as validation result extraction and "noise" path filtering in diffs.

Sources: [README.md:52-70](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L52-L70), [tests/test_collect_and_normalize.py:1-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L1-L25)

## Test Architecture and Mocking

The project uses a `FakeClient` to simulate GitHub API interactions. This class maps specific REST API paths to local JSON payloads stored in `tests/fixtures/github/`. This allows for deterministic testing of the `collect_pr` and `normalize_record` functions without requiring active network connections or consuming GitHub API rate limits.

### Components of the Test Environment

| Component | Description |
| :--- | :--- |
| `FakeClient` | A mock client that intercepts calls to `get_json` and `get_all`, returning fixture data. |
| GitHub Fixtures | Static JSON files representing Pull Requests, Issues, Comments, and Diff files. |
| Schema Validator | Uses `jsonschema.Draft7Validator` to ensure normalized output matches `pr_trajectory.schema.json`. |
| Dataset Cards | JSON metadata used to influence normalization (e.g., mapping PR numbers to training buckets). |

Sources: [tests/test_collect_and_normalize.py:28-66](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L28-L66), [tests/test_collect_and_normalize.py:84-100](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L84-L100)

### Data Flow for PR Collection and Normalization
This diagram illustrates how raw data is fetched via the mock client and transformed into a valid trajectory.

```mermaid
flowchart TD
    A[Test Trigger] --> B[FakeClient]
    B -->|Fetch JSON| C[(GitHub Fixtures)]
    C -->|Return Raw Data| D[collect_pr]
    D --> E[Raw PR Record]
    E --> F[normalize_record]
    F -->|Apply Card Logic| G[Dataset Card]
    F --> H[Normalized Trajectory]
    H --> I{Schema Validation}
    I -->|Valid| J[Test Success]
    I -->|Invalid| K[Test Failure]
```
Sources: [tests/test_collect_and_normalize.py:69-100](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L69-L100), [scripts/lib/normalize.py:535-585](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L535-L585)

## Normalization Logic Verification

The `normalize_record` function is the core of the transformation pipeline. Testing focuses on its ability to correctly derive fields required by the [Schema v0](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json).

### Task and Outcome Mapping
Tests verify that PR states are correctly mapped to trajectory outcomes and task types. For instance, a merged PR must result in an `outcome` of "merged", and titles starting with "feat" or "fix" are mapped to "feature" or "bugfix" respectively.

| Input Signal | Logic Source | Expected Outcome |
| :--- | :--- | :--- |
| `merged: True` | `outcome_for` | "merged" |
| `state: open` | `outcome_for` | "open" |
| `title: "fix(core): ..."` | `task_type_for` | "bugfix" |
| `title: "sec(rng): ..."` | `task_type_for` | "security" |

Sources: [scripts/lib/normalize.py:504-517](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L504-L517), [tests/test_collect_and_normalize.py:126-131](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L126-L131), [tests/test_collect_and_normalize.py:214-219](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L214-L219)

### Validation Evidence Extraction
A critical part of the normalization is the heuristic extraction of validation results from PR bodies and CI check runs. The system uses a `_EXPECTED_FAILURE_CUE` regex to identify "negative tests"—cases where a failure is expected and thus counts as a "pass" for validation purposes.

```mermaid
flowchart TD
    Start[Analyze PR Body/Checks] --> A{Check Run Fail?}
    A -- Yes --> B{Review App?}
    B -- Yes --> C[Ignore/Other]
    B -- No --> D[Result: Fail]
    A -- No --> E{Prose Analysis}
    E --> F{Contains 'Expected Failure'?}
    F -- Yes --> G{Contradicted?}
    G -- Yes --> H[Result: Fail]
    G -- No --> I[Result: Pass]
    F -- No --> J{Prose result}
    J --> D
```
Sources: [scripts/lib/normalize.py:326-448](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L326-L448), [tests/test_collect_and_normalize.py:134-144](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L134-L144), [tests/test_collect_and_normalize.py:441-470](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L441-L470)

## Data Hygiene and Filtering

Tests in `tests/test_bots_and_secrets.py` ensure that sensitive or noisy data is stripped during normalization.

### Secret Redaction
The system identifies and redacts various sensitive patterns:
- GitHub Tokens (`ghp_...`)
- Home paths (e.g., `/home/user/` or `/Users/alice/`)
- Slack webhooks
- Private keys (PEM blocks)

Sources: [tests/test_bots_and_secrets.py:101-135](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L101-L135), [scripts/lib/normalize.py:581-584](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L581-L584)

### Bot and Noise Filtering
To maintain high-signal trajectories, automated bot noise is removed. This includes:
- **Boilerplate Stripping**: Removing footers from `CodeAnt-AI`, `Devin`, `Cursor`, and `Macroscope`.
- **Diff Cleaning**: Filtering "noise" files like `remotes.txt`, `.env`, and agent-specific directories like `.beads/`, `.claude/`, or `.kilo/`.
- **Bot Filter**: Comments from non-engineering bots (e.g., `codecov`) are excluded, while engineering assistants (e.g., `gemini-code-assist`) are retained if they provide review signals.

```python
## Example of noise path filtering logic
def _is_noise_patch_path(path: str | None) -> bool:
    # Logic to exclude .env, remotes.txt, and agent state dirs
    # Sources: [scripts/lib/normalize.py:469-485]
```

Sources: [scripts/lib/bots.py:23-45](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L23-L45), [scripts/lib/normalize.py:469-485](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L469-L485), [tests/test_collect_and_normalize.py:408-417](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L408-L417)

## Issue Linking and Context

Normalization enriches trajectories by parsing linked issues from PR bodies using keywords like "Closes", "Fixes", or "Resolves". Tests verify that multi-issue lists (e.g., `Closes #75, #76`) and cross-repo references are correctly parsed into `source_urls`.

### Linking Logic Sequence
```mermaid
sequenceDiagram
    participant Raw as Raw Record
    participant Parser as normalize.enrich_linked_issues
    participant Schema as Trajectory Object
    Raw->>Parser: PR Body + Commits
    Parser->>Parser: Regex Match Keywords (Closes, Fixes)
    Parser->>Parser: Apply LINKED_ISSUE_OVERRIDE
    Parser->>Parser: Drop Self-References (PR #X closing Issue #X)
    Parser-->>Schema: Populate source_urls
```
Sources: [scripts/lib/normalize.py:171-229](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L171-L229), [tests/test_collect_and_normalize.py:116-123](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L116-L123), [tests/test_collect_and_normalize.py:356-364](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L356-L364)

## Summary

Testing the collection and normalization pipeline ensures that raw GitHub data is accurately distilled into engineering trajectories. By employing a mock-driven architecture and extensive heuristic validation, the project maintains a high signal-to-noise ratio in its datasets while strictly adhering to data hygiene and schema requirements. This infrastructure supports the ultimate goal of creating structured training data for coding assistants and research agents.

Sources: [README.md:1-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L12), [AGENTS.md:1-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L1-L15)

### Testing GitHub Structures

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test_github_client.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_github_client.py)
- [tests/test_collect_and_normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py)
- [scripts/lib/github_client.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [tests/fixtures/github/pull_89.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/fixtures/github/pull_89.json)
- [tests/fixtures/github/files_89.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/fixtures/github/files_89.json)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
