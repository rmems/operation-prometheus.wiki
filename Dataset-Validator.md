<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Dataset Validator

The Dataset Validator is a critical component of the Operation Prometheus project, responsible for ensuring that extracted engineering trajectories conform to strict structural and qualitative standards. It serves as the final gatekeeper in the data pipeline, validating JSONL trajectory records against established JSON schemas and optional project-wide data hygiene policies before they are committed to the repository.

The validator operates primarily through the `scripts/validate_jsonl.py` utility. It ensures that every record captures the essential elements of an engineering trajectory: the issue context, the implementation (patch), review signals, and validation evidence. By enforcing these standards, the tool facilitates the creation of high-signal training datasets for coding assistants and research agents.

Sources: [README.md:1-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L20), [AGENTS.md:1-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L1-L10), [scripts/validate_jsonl.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py)

## Validation Pipeline Architecture

The validation process is integrated into the project's collection and normalization workflow. After raw Pull Request (PR) data is collected and normalized into a schema-compliant JSONL format, the validator is invoked to verify the output.

```mermaid
flowchart TD
    A[Raw GitHub Data] --> B[Normalizer]
    B --> C[JSONL Trajectory]
    C --> D{Dataset Validator}
    D -- Validates against --> E[JSON Schema v0]
    D -- Optional --> F[Strict Policy Check]
    E -- Success --> G[Curated Dataset]
    F -- Failure --> H[Validation Error]
    E -- Failure --> H
```
The diagram above illustrates the position of the Validator within the data forge pipeline, processing output from the normalization stage.

Sources: [README.md:95-115](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L95-L115), [scripts/lib/normalize.py:1-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L1-L15)

## Core Validation Logic

The validator performs two primary levels of inspection: structural schema validation and "strict policy" hygiene.

### Schema Validation
The validator uses `jsonschema` (Draft 7) to enforce the structure defined in `schemas/pr_trajectory.schema.json`. This schema requires several mandatory fields to ensure trajectory integrity.

| Field | Description | Constraints |
| :--- | :--- | :--- |
| `id` | Stable identifier | Minimum length 1 |
| `repo` | GitHub repository | Regex: `owner/repo` pattern |
| `pr_number` | PR number | Integer >= 1 |
| `source_urls` | Provenance links | Must include canonical PR URL |
| `patch` | Unified diff | Non-empty string |
| `validation` | Evidence list | Minimum 1 event (ci, test, manual, etc.) |
| `training_use` | Signal type | Enum: repair, validation, review-to-patch, etc. |

Sources: [schemas/pr_trajectory.schema.json:10-150](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L10-L150), [tests/test_collect_and_normalize.py:75-85](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L75-L85)

### Schema selection (current code)

`scripts/validate_jsonl.py` now validates three schema lines per record, chosen by `schema_version`: v1.1 (`1.1`/`v1.1`) → `schemas/trajectory_v1_1.schema.json`; v1 → `schemas/trajectory_v1.schema.json`; anything else → `schemas/pr_trajectory.schema.json` (v0). The table above is the v0 schema. Every line is parsed strictly: duplicate JSON keys and non-finite numbers (`NaN`, `Infinity`, overflowing literals) are reported as invalid JSON, and a file with no non-empty records is an error. Exit code 1 on any error, 2 if `jsonschema` is missing.

### Strict Policy Hygiene
When the `--strict-policy` flag is used with `scripts/validate_jsonl.py`, the validator performs additional checks to ensure data hygiene and security:
*   **Secret Redaction:** Verifies that no sensitive information (GitHub tokens, home paths, or private keys) has leaked into the trajectory.
*   **Bot Filtering:** Ensures that high-noise automated comments (e.g., from CodeAnt or Macroscope) are stripped, while retaining actionable engineering signals from allowed bots like Gemini or Codex.
*   **Data Policy Compliance:** Checks against the `docs/data-policy.md` requirements, such as excluding raw chat logs or private material.
*   **Contract policy (added GH#76):** unique events, no blank licenses, validation evidence for v1 software records, no silent truncation, no false success on v1.1 records (`scripts/lib/ci_policy.py`), private-reference checks (`ci_private_refs.py`), and duplicate trajectory ids within a file (v1/v1.1 records must carry a stable id). v1.1 records containing hidden reasoning are rejected (`hidden reasoning is not allowed in v1.1`).

Sources: [scripts/validate_jsonl.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py), [AGENTS.md:25-35](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L25-L35), [scripts/lib/normalize.py:20-50](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L20-L50)

## Integration and Usage

The validator is designed to be run manually or as part of a verification checklist before committing data.

```bash
## Basic validation
python scripts/validate_jsonl.py datasets/jsonl/corinth-canal-v0.jsonl

## Strict policy validation (enforcing hygiene)
python scripts/validate_jsonl.py --strict-policy datasets/jsonl/*.jsonl
```

The system also supports per-PR overrides for `training_use` and `task_type` when the automated logic in `scripts/lib/normalize.py` requires manual correction to reflect the true nature of the engineering task.

### Sequence of Operation

```mermaid
sequenceDiagram
    participant User
    participant Script as validate_jsonl.py
    participant Schema as JSON Schema
    participant File as JSONL File
    
    User->>Script: Execute with --strict-policy
    Script->>File: Load records line by line
    loop For each record
        Script->>Schema: Validate structure
        Schema-->>Script: Validation status
        alt is Strict
            Script->>Script: Check for secrets/redaction
            Script->>Script: Verify bot filtering
        end
    end
    Script-->>User: Final Report (Pass/Fail)
```
The sequence diagram shows the iterative validation of records within a JSONL file, combining structural checks with policy enforcement.

Sources: [scripts/validate_jsonl.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/validate_jsonl.py), [tests/test_collect_and_normalize.py:10-30](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L10-L30), [AGENTS.md:20-30](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L20-L30)

## Summary of Validation Constraints

The validator ensures that the following technical properties are maintained across all datasets:
1.  **Provenance:** All trajectories must link back to a public GitHub PR.
2.  **Outcome:** The final state must be one of `merged`, `closed`, `superseded`, `abandoned`, or `open`.
3.  **Signal Quality:** Trajectories of type `review-to-patch` MUST contain at least one review signal.
4.  **Privacy:** Absolute home paths and secret-like tokens are redacted using sanitization logic.

Sources: [schemas/pr_trajectory.schema.json:155-180](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json#L155-L180), [scripts/lib/normalize.py:650-700](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L650-L700)

The Dataset Validator is essential for maintaining the high signal-to-noise ratio required for Operation Prometheus. It guarantees that datasets committed to the repository are structured, sanitized, and high-quality representations of real-world software engineering trajectories.

Sources: [AGENTS.md:5-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L5-L15), [README.md:120-130](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L120-L130)

### Bot Filtering Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [tests/test_bots_and_secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py)
- [tests/test_collect_and_normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py)
- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)
</details>

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0). Earlier page body from the Cubic AI Wiki mirror (2026-08-02) and KAI refresh (2026-09-16 @ `ecf551e`); re-checked against the code where it changed.*
