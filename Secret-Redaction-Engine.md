<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Secret Redaction Engine

The Secret Redaction Engine is a critical hygiene and security component of the Operation Prometheus project. Its primary purpose is to scan, identify, and redact sensitive information—such as authentication tokens, private keys, and local environment paths—from GitHub engineering artifacts before they are stored in structured trajectory datasets. This ensures that the generated training data remains compliant with the project's data policies and prevents the accidental leak of credentials or private user information.

Sources: [scripts/lib/secrets.py:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L1-L5), [AGENTS.md:15-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L15-L20), [README.md:38-42](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L38-L42)

## Core Redaction Logic

The engine operates by applying a series of high-confidence regular expression patterns to text artifacts (e.g., PR bodies, issue comments, code patches). It performs three primary levels of sanitization: secret pattern matching, home path normalization, and noise path filtering.

### Secret Pattern Matching
The system identifies specific credential formats using a list of predefined regex patterns. When a match is found, the sensitive substring is replaced with the `[REDACTED]` placeholder.

| Pattern Name | Targeted Secret Types | Logic Description |
| :--- | :--- | :--- |
| `github_pat` | GitHub Personal Access Tokens | Matches `ghp_`, `gho_`, `ghu_`, `ghs_`, or `ghr_` prefixes. |
| `github_fine_grained` | Fine-grained GitHub PATs | Matches `github_pat_` followed by alphanumeric characters. |
| `aws_access_key` | AWS Access Keys | Matches the standard `AKIA` 20-character format. |
| `private_key` | PEM Blocks | Matches full `BEGIN/END PRIVATE KEY` blocks or truncated diff lines. |
| `openai_key` | OpenAI API Keys | Matches `sk-` prefixed keys, including `sk-proj-` variants. |
| `slack_webhook` | Slack Webhook URLs | Matches full `hooks.slack.com/services/` URLs. |
| `generic_api_assignment` | General Credentials | Matches variable assignments (e.g., `password=...`) for high-entropy strings. |

Sources: [scripts/lib/secrets.py:10-44](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L10-L44), [tests/test_bots_and_secrets.py:126-150](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L126-L150)

### Home Path Redaction
To protect local developer environment details, the engine scans for absolute file paths originating in user home directories across Linux, macOS, and Windows. These are replaced with the `[HOME_PATH]` placeholder.

```mermaid
flowchart TD
    Start[Input Text] --> PathScan{Match /home, /Users, or C:\Users?}
    PathScan -- Yes --> Replace[Replace with '[HOME_PATH]']
    Replace --> End[Sanitized Text]
    PathScan -- No --> End
```
The engine specifically targets `/home/`, `/Users/`, `/root/`, and standard Windows `Users` paths while ignoring common code expressions like `std::env::var`.

Sources: [scripts/lib/secrets.py:48-60](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L48-L60), [tests/test_bots_and_secrets.py:126-140](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L126-L140)

## Integration with Normalization Pipeline

The redaction engine is integrated into the `normalize.py` pipeline, ensuring that all fields in a `pr_trajectory` record are sanitized before being written to JSONL.

### Processing Flow
1. **Object Walking**: The `scan_and_sanitize_obj` function recursively traverses JSON-serializable structures.
2. **Text Sanitization**: For every string found, it calls `sanitize_text`, which executes both secret and path redaction.
3. **Warning Generation**: The system tracks the number of redactions performed and returns a list of warning strings (e.g., `redacted_1_secret_matches`).

```mermaid
sequenceDiagram
    participant N as Normalizer
    participant R as Redaction Engine
    N->>R: scan_and_sanitize_obj(raw_record)
    activate R
    Note over R: Recursive walk of record fields
    R->>R: sanitize_text(string_value)
    R->>R: redact_secrets()
    R->>R: redact_home_paths()
    R-->>N: (sanitized_obj, warnings)
    deactivate R
```

Sources: [scripts/lib/secrets.py:79-105](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L79-L105), [scripts/lib/normalize.py:734-740](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L734-L740)

## Noise and Patch Filtering

Beyond credential redaction, the engine filters "noise" from code patches. This includes files that are local-only or contain environment-specific metadata that should not enter the training corpus.

### Noise File Patterns
The `normalize.py` module maintains a list of noise basenames and directory patterns that are stripped from unified diffs:
*   **Basenames**: `remotes.txt`, `.env`, `.env.local`, `.env.development.local`. (Note: `.env.example` is explicitly preserved).
*   **Directories**: Agent state directories like `.beads`, `.claude`, and `.kilo`.

### Patch Truncation
To maintain manageable dataset sizes and avoid leaking massive artifacts, patches are truncated to a default maximum of 96 KiB (`DEFAULT_MAX_TRAJECTORY_PATCH`). If a patch is truncated, the engine appends a summary header listing the changed files and their addition/deletion counts.

Sources: [scripts/lib/normalize.py:15-46](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L15-L46), [scripts/lib/normalize.py:596-620](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L596-L620), [scripts/lib/normalize.py:688-710](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L688-L710)

## Bot Signal Filtering

The system distinguishes between automated "noise" and "engineering signals." While generic bot footers (e.g., CodeAnt-AI descriptions, Cursor summaries, Gemini sunset notices) are stripped via `strip_bot_boilerplate`, specific engineering-relevant bots like `gemini-code-assist` and `codex` are allowlisted to preserve their review comments in the `review_signals` field.

Sources: [scripts/lib/bots.py:12-45](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L12-L45), [scripts/lib/bots.py:84-135](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L84-L135)

## Conclusion

The Secret Redaction Engine serves as a robust defense-in-depth mechanism for Operation Prometheus. By combining regex-based secret detection, home path normalization, and selective noise filtering, it enables the transformation of public engineering history into high-quality training data without compromising developer privacy or system security.

Sources: [AGENTS.md:15-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L15-L20), [scripts/lib/secrets.py:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L1-L5)

### Trajectory Quality Scoring

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/lib/quality.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/quality.py)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [datasets/manifests/corinth-canal-v0.manifest.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/manifests/corinth-canal-v0.manifest.json)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)

</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
