<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Testing GitHub Structures

Testing GitHub structures within Operation Prometheus involves validating the extraction, normalization, and integrity of software engineering trajectories sourced from GitHub. The testing framework ensures that raw data from pull requests (PRs), issues, and diffs are accurately transformed into structured JSONL datasets conforming to the project's trajectory schema.

The scope of this testing includes verifying the behavior of the GitHub REST client, the normalization logic that handles edge cases like bot filtering and secret redaction, and the adherence of output data to the `pr_trajectory_v0` JSON schema.

## Core Testing Architecture

The testing architecture relies on mock clients and file-based fixtures to simulate GitHub API responses. This allows for reproducible unit tests without requiring active network connections or consuming API rate limits.

### Mocking and Fixtures
A `FakeClient` class is utilized in `tests/test_collect_and_normalize.py` to map GitHub REST paths to local JSON and diff payloads. This ensures that the collection logic can be tested against known high-signal engineering artifacts.

```mermaid
flowchart TD
    subgraph TestSuite[Test Suite]
        TC[test_collect_pr_fixture]
        TN[test_normalize_validates_against_schema]
    end
    
    subgraph Mocking[Mocking Layer]
        FC[FakeClient]
    end
    
    subgraph Fixtures[JSON/Diff Fixtures]
        P89[pull_89.json]
        F89[files_89.json]
        D89[diff_89.diff]
    end
    
    TC --> FC
    TN --> FC
    FC --> P89
    FC --> F89
    FC --> D89
```
The diagram shows how the test suite interacts with the `FakeClient` to retrieve static data from fixtures instead of hitting the live GitHub API.
Sources: [tests/test_collect_and_normalize.py:32-67](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L32-L67), [tests/fixtures/github/pull_89.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/fixtures/github/pull_89.json)

### Key Test Components

| Component | Description | Related File |
| :--- | :--- | :--- |
| `FakeClient` | Implements `get_json` and `get_all` to return fixture data. | [tests/test_collect_and_normalize.py:32-67](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L32-L67) |
| `GitHubClient` | The production client being mocked, featuring rate-limit awareness. | [scripts/lib/github_client.py:33-210](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L33-L210) |
| `pr_trajectory.schema.json` | The canonical JSON schema used to validate normalized records. | [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json) |

## Client Logic and URL Parsing

Tests for the `GitHubClient` and its helpers focus on the correct parsing of repository identifiers and pagination headers.

### Repo and Slug Validation
The system supports both short-form (`owner/repo`) and long-form (GitHub URL) strings. Slugs are transformed into filesystem-safe formats using underscores.

```mermaid
graph TD
    Input[Input String] --> P[parse_repo]
    P --> Result["(owner, repo)"]
    Result --> S[repo_slug]
    S --> Final["owner_repo"]
```
Sources: [tests/test_github_client.py:15-18](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_github_client.py#L15-L18), [scripts/lib/github_client.py:228-242](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L228-L242)

### Pagination Header Parsing
The `_parse_next_link` function is tested to ensure it correctly extracts the next page URL from the standard GitHub `Link` header, supporting iterative data collection via the `paginate` generator.
Sources: [tests/test_github_client.py:21-27](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_github_client.py#L21-L27), [scripts/lib/github_client.py:213-225](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L213-L225)

## Normalization and Schema Validation

Normalization is the process of converting raw GitHub API payloads into the final `trajectory` format. Testing ensures that various heuristics—such as determining the engineering "outcome" or "training use"—behave correctly.

### Trajectory State Logic
Testing validates how PR states (open, closed, merged, draft) map to the schema's `outcome` enum.

| PR State | Draft Status | Merged Status | Normalized Outcome |
| :--- | :--- | :--- | :--- |
| open | True/False | False | `open` |
| closed | True/False | False | `closed` |
| closed | True/False | True | `merged` |

Sources: [tests/test_collect_and_normalize.py:108-112](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L108-L112), [scripts/lib/normalize.py:843-855](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L843-L855)

### Validation Evidence Extraction
A critical part of testing involves verifying the `extract_validation` logic, which parses PR bodies and CI check runs to determine if a change passed or failed.

```mermaid
sequenceDiagram
    participant Raw as Raw PR Record
    participant Norm as lib.normalize
    participant Traj as Trajectory Output
    
    Raw->>Norm: extract_validation(raw)
    Note over Norm: Scans PR body for "Validation" section
    Note over Norm: Checks CI status (success/failure)
    Norm-->>Traj: validation: [{type: ci, result: pass, ...}]
```
The sequence illustrates the extraction of validation evidence from raw PR data into a structured trajectory field.
Sources: [tests/test_collect_and_normalize.py:115-124](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L115-L124), [scripts/lib/normalize.py:596-708](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L596-L708)

## Security and Privacy Constraints

Testing enforces strict data hygiene by verifying that secrets and local configuration files are redacted or filtered out during normalization.

### Path Filtering
Tests confirm that unified-diff hunks touching sensitive files (e.g., `.env`, `remotes.txt`) or agent-state directories (e.g., `.beads/`, `.claude/`) are excluded from the `patch` field.
Sources: [tests/test_collect_and_normalize.py:256-278](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L256-L278), [scripts/lib/normalize.py:993-1022](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L993-L1022)

### Secret Redaction
The sanitization logic is tested against synthetic fixtures containing patterns like GitHub tokens (`ghp_...`) and home paths (`/home/user/...`).
Sources: [tests/test_bots_and_secrets.py:106-135](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L106-L135)

## Conclusion
Testing GitHub structures in Operation Prometheus ensures that the transformation from public engineering history to structured training data is robust, secure, and accurate. By leveraging mocked clients and comprehensive schema validation, the project maintains high data quality for machine learning applications while strictly adhering to privacy policies regarding secrets and local configurations.

### Testing Security & Hygiene

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test_bots_and_secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [tests/test_collect_and_normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
