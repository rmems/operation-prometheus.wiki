<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Testing Security & Hygiene

Testing Security and Hygiene within Operation Prometheus refers to the systematic process of validating software engineering trajectories while ensuring the removal of sensitive information and automated noise. The system is designed to extract high-signal artifacts from GitHub and normalize them into structured datasets for model training. A critical component of this process is the "Hygiene" layer, which redacts secrets and filters out bot-generated content to maintain dataset purity and security.

The hygiene protocols are governed by a strict data policy that excludes private configuration and raw chat logs, focusing instead on public engineering history. Validation involves both automated schema checks and specific logic to interpret engineering prose, ensuring that "pass/fail" signals are accurately captured even when negative testing is involved.

Sources: [README.md:3-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L8), [README.md:29-32](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L29-L32), [AGENTS.md:12-19](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L12-L19)

## Secret Redaction & Sanitization

The project implements a multi-stage sanitization pipeline to prevent the leakage of credentials and local environment details into the training datasets. This process targets specific patterns such as GitHub tokens, API keys, and local home directory paths.

### Redaction Logic
The system identifies and replaces sensitive strings with generic placeholders like `[REDACTED]` or `[HOME_PATH]`. 

*   **Credential Patterns:** Includes GitHub Personal Access Tokens (`ghp_...`), Slack webhooks, and generic API assignments (e.g., `sk-proj-...` or `password=...`).
*   **Path Redaction:** Automatically detects and redacts home directory structures across operating systems, including `/home/`, `/Users/`, and `C:\Users\`.
*   **Noise Prefixes:** In unified diffs, local-only files such as `remotes.txt`, `.env`, and `.env.local` are stripped entirely to avoid including local machine state.

Sources: [tests/test_bots_and_secrets.py:102-140](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L102-L140), [scripts/lib/normalize.py:539-556](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L539-L556), [scripts/lib/normalize.py:657-670](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L657-L670)

### Redaction Categories

| Target Type | Example Pattern | Placeholder |
| :--- | :--- | :--- |
| GitHub Token | `ghp_ABCDEFGHIJKLMNOP` | `[REDACTED]` |
| API Keys | `sk-proj-xxxxxxxx` | `[REDACTED]` |
| Home Paths | `/home/user/`, `C:\Users\Admin` | `[HOME_PATH]` |
| Noise Files | `remotes.txt`, `.env` | (Filtered out) |

Sources: [tests/test_bots_and_secrets.py:102-127](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L102-L127), [scripts/lib/normalize.py:539-545](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L539-L545)

## Bot Filtering & Boilerplate Removal

To maintain a high signal-to-noise ratio, Operation Prometheus filters out automated reviewers and product-specific boilerplate. The system distinguishes between "noise" bots (e.g., CodeAnt, Macroscope) and "engineering review" bots that provide actionable feedback (e.g., Codex, Gemini).

### Filtering Architecture
The filtering process uses a combination of login markers and regex-based block removal.

```mermaid
flowchart TD
    RawPR[Raw PR Body/Comments] --> BotCheck{Is Bot User?}
    BotCheck -- Yes --> Allowlist{In Engineering Allowlist?}
    Allowlist -- No --> Drop[Exclude from Review Signals]
    Allowlist -- Yes --> Keep[Retain Signal]
    BotCheck -- No --> Keep
    Keep --> Strip[Strip Boilerplate]
    Strip --> Result[Sanitized Trajectory]

    subgraph "Boilerplate Stripping"
    Direction[Cursor/Devin Blocks]
    Direction --> HTML[HTML Comments]
    HTML --> Product[Product Footers]
    end
```
*This diagram illustrates the logic for selecting valid engineering signals while discarding automated noise.*
Sources: [scripts/lib/bots.py:12-82](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L12-L82), [tests/test_bots_and_secrets.py:86-93](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L86-L93)

### Key Bot Markers
*   **Excluded Bots:** `dependabot`, `codecov`, `codeant`, `macroscope`, `copilot`, `sentry`, `linear-app`.
*   **Allowed Engineering Bots:** `gemini-code-assist`, `chatgpt-codex-connector`, `codex`.
*   **Boilerplate Blocks:** Specific regex filters remove Markdown blocks like `> [!NOTE]` attributed to Macroscope and Gemini Code Assist sunset warnings, while preserving human-written notes.

Sources: [scripts/lib/bots.py:12-32](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L12-L32), [scripts/lib/bots.py:90-112](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L90-L112)

## Validation Evidence Extraction

Validation logic interprets GitHub check runs and PR body prose to determine the outcome of the engineering task. A unique challenge handled by the system is the distinction between actual failures and "expected failures" in negative testing.

### Expected Failure Logic
The normalizer uses a `_EXPECTED_FAILURE_CUE` regex to detect if a failure was intentional (e.g., "Negative test confirms failure behavior"). If a failure is intentional and occurs as expected, it is treated as a `pass`. However, if the expected failure "did not occur" or "passed unexpectedly," the validation is marked as a `fail`.

```mermaid
flowchart TD
    Prose[Validation Prose] --> CueCheck{Intentional Failure?}
    CueCheck -- No --> RealFail{Fail Words Present?}
    RealFail -- Yes --> ResultFail[Result: fail]
    RealFail -- No --> ResultPass[Result: pass]
    
    CueCheck -- Yes --> Contradict{Contradicted?}
    Contradict -- Yes --> ResultFail
    Contradict -- No --> ResultPass
```
*Logic flow for determining validation results from PR prose.*
Sources: [scripts/lib/normalize.py:348-406](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L348-L406), [tests/test_collect_and_normalize.py:656-670](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L656-L670)

### Validation Types
*   **CI:** Results from GitHub Check Runs (e.g., GitHub Actions).
*   **Test:** Interpreted results from localized test runs described in the PR body.
*   **Manual/Other:** Manual verification steps or Review App signals.

Sources: [scripts/lib/normalize.py:461-510](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L461-L510), [schemas/pr_trajectory.schema.json:115-132](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L115-L132)

## Data Policy & Repository Guidelines

The repository maintains strict constraints on committed data to ensure security and maintainability.

*   **Prime Directive:** Preserve the engineering trajectory (Issue → Code → Patch → Validation → Outcome).
*   **Forbidden Content:** Secrets, local config, large raw datasets, and model weights must never be committed.
*   **Dataset Layout:** `datasets/raw/` is gitignored; only small, cleaned, schema-valid JSONL files or metadata cards are allowed in the repository.

Sources: [AGENTS.md:5-24](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L5-L24), [datasets/README.md:5-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L5-L15)

### Verification Commands
Developers are required to run the following checks before committing to ensure hygiene and schema compliance:
```bash
ruff check scripts/
pytest -q
python scripts/validate_jsonl.py --strict-policy datasets/jsonl/*.jsonl
```
Sources: [AGENTS.md:26-34](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L26-L34), [STATUS.md:61-65](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L61-L65)

## Summary
Testing Security & Hygiene in Operation Prometheus provides a robust framework for converting messy GitHub history into high-quality training data. By combining deep regex-based sanitization for secrets, sophisticated bot filtering that preserves actionable feedback, and a validation engine capable of understanding the nuances of engineering intent, the project ensures that extracted trajectories are both secure and technically accurate. These processes are enforced by mandatory verification scripts and a clear data policy that protects the integrity of the repository.

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
