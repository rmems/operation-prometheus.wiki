<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# GitHub Client Integration

The GitHub Client Integration provides a read-only interface for extracting high-signal engineering artifacts from public GitHub repositories. Its primary purpose is to facilitate the collection of Pull Request (PR) data, including diffs, comments, reviews, and CI status, to build structured trajectory datasets for software engineering research.

This integration is designed to be rate-limit aware and strictly read-only, ensuring that extraction scripts do not modify source repositories. It handles complex data retrieval tasks such as pagination, automated retry logic for transient failures, and sanitization of bot-generated noise or sensitive information.

Sources: [scripts/lib/github_client.py:1-12](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L1-L12), [AGENTS.md:15-16](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L15-L16)

## Core Architecture

The architecture centers around the `GitHubClient` class, which serves as a minimal REST client built on Python's standard library. It interacts with the `raw_record.py` module to aggregate disparate GitHub API responses into a single, comprehensive JSON record.

### Data Flow for PR Collection
The following diagram illustrates the flow of data from the GitHub REST API through the client to a structured raw record.

```mermaid
flowchart TD
    Client[GitHubClient] -->|GET /pulls/N| PR[PR Metadata]
    Client -->|GET /comments| Comm[Issue & Review Comments]
    Client -->|GET /reviews| Rev[PR Reviews]
    Client -->|GET /files| Files[File Diffs & Status]
    Client -->|GET /check-runs| CI[CI/Status Checks]
    
    PR & Comm & Rev & Files & CI --> Assembly[raw_record.py Assembly]
    Assembly --> Sanitize[Secret Redaction & Bot Filtering]
    Sanitize --> JSON[Raw PR Record JSON]
```
The collection process is orchestrated by `collect_pr`, which calls multiple endpoints to ensure a complete engineering trajectory is captured. 
Sources: [scripts/lib/raw_record.py:112-250](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L112-L250), [scripts/lib/github_client.py:180-210](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L180-L210)

## GitHubClient Implementation

The `GitHubClient` implements a robust request loop that handles authentication, rate limiting, and HTTP errors.

### Configuration and Authentication
The client supports optional Bearer token authentication via the `GITHUB_TOKEN` environment variable. If no token is provided, it operates under unauthenticated rate limits (~60 requests/hour).

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `token` | `str` | `None` | GitHub Personal Access Token for higher rate limits. |
| `base_url` | `str` | `https://api.github.com` | The API root endpoint. |
| `max_retries` | `int` | `5` | Number of retries for 429 or 5xx errors. |
| `min_remaining` | `int` | `2` | Minimum rate limit buffer before auto-throttling. |

Sources: [scripts/lib/github_client.py:32-60](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L32-L60)

### Request Lifecycle and Error Handling
The client uses a retry loop to handle transient network errors and rate limiting (403/429). It calculates backoff times based on `X-RateLimit-Reset` headers or the `Retry-After` header.

```mermaid
sequenceDiagram
    participant C as GitHubClient
    participant G as GitHub API
    C->>G: GET Request (with Headers)
    alt Success (200 OK)
        G-->>C: Body + Headers
        C->>C: _maybe_throttle()
    else Rate Limit (403/429)
        G-->>C: Error + Reset Headers
        C->>C: Calculate Backoff
        C->>C: Sleep until reset
        C->>G: Retry Request
    else Fatal Error (404/Private)
        G-->>C: Error 404
        C->>C: Raise GitHubError
    end
```
Sources: [scripts/lib/github_client.py:80-160](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L80-L160)

## PR Assembly and Sanitization

The `raw_record.py` module transforms raw API responses into a "slim" format suitable for the Prometheus trajectory schema.

### Record Normalization
Key components of the PR are slimmed down to include only relevant metadata:
*   **Comments**: Strips metadata to keep `user_login`, `body`, and `created_at`.
*   **Files**: Identifies `patch_truncated` status for large diffs.
*   **Linked Issues**: Parses PR bodies for closing keywords (e.g., "Closes #10", "Fixes: #74") to link source motivation to the patch.

Sources: [scripts/lib/raw_record.py:65-110](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L65-L110), [scripts/lib/raw_record.py:252-280](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L252-L280)

### Bot Filtering and Boilerplate Removal
The `bots.py` module defines markers to identify and exclude non-engineering signals.

```python
BOT_LOGIN_MARKERS = (
    "[bot]", "dependabot", "renovate", "github-actions", 
    "codecov", "codeant", "copilot", "cursor"
)
```
While most bots are excluded, an `ENGINEERING_REVIEW_ALLOWLIST` (including `gemini-code-assist` and `chatgpt-codex-connector`) allows actionable AI-generated engineering feedback to be retained in the `review_signals`.
Sources: [scripts/lib/bots.py:10-38](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L10-L38), [scripts/lib/bots.py:107-120](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L107-L120)

### Security and Redaction
The integration includes a strict policy to prevent the accidental extraction of private data:
1.  **Public-Only Enforcement**: The collector explicitly checks if a repository is private and raises a `GitHubError` if so, preventing the creation of datasets from non-public history.
2.  **Secret Redaction**: During assembly, the `scan_and_sanitize_obj` function (called in `collect_pr`) identifies and redacts tokens, home paths, and other sensitive strings.

Sources: [scripts/lib/raw_record.py:145-155](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L145-L155), [scripts/lib/raw_record.py:314-316](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L314-L316), [tests/test_collect_and_normalize.py:420-440](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L420-L440)

## Pagination and Diffs

Retrieving large sets of comments or complex patches requires specific handling logic within the client.

*   **Pagination**: The `paginate` method follows `rel="next"` links in the `Link` header until all pages are exhausted.
*   **Diff Fetching**: The client uses the `application/vnd.github.v3.diff` header to retrieve unified diffs. If a diff exceeds `max_inline_diff_bytes` (default 256KB), it is written to a sidecar `.diff` file instead of being inlined in the JSON record.

Sources: [scripts/lib/github_client.py:215-240](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py#L215-L240), [scripts/lib/raw_record.py:320-340](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py#L320-L340)

## Conclusion
The GitHub Client Integration serves as the foundation for the Operation Prometheus data pipeline. By providing a safe, rate-limit-aware, and sanitizing interface to GitHub, it ensures that engineering trajectories are captured accurately while maintaining strict adherence to public-data-only policies.

### Raw Record Processing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/lib/raw_record.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/raw_record.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
- [tests/test_collect_and_normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `50ae733` (main @ 0.1.0)*
