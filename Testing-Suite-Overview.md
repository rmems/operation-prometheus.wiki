<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Testing Suite Overview

The Operation Prometheus testing suite is designed to ensure the integrity of engineering trajectory extraction, normalization, and sanitization. It focuses on validating that raw GitHub data is correctly transformed into schema-compliant JSONL formats while rigorously filtering bot noise and redacting sensitive information such as credentials and local paths.

The suite utilizes `pytest` as the primary test runner and `ruff` for linting. It leverages a combination of unit tests for logic validation and integration tests using mocked GitHub API clients and local fixtures to simulate data collection workflows.
Sources: [AGENTS.md:27-35](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L27-L35), [STATUS.md:38-42](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L38-L42), [tests/test_collect_and_normalize.py:1-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L1-L25)

## Test Architecture and Data Flow

The testing framework is structured to validate the pipeline from raw GitHub API responses to the final normalized trajectory. It relies heavily on local JSON fixtures that mimic GitHub REST API payloads.

```mermaid
flowchart TD
    subgraph TestEnvironment [Test Environment]
        FakeClient[Fake GitHub Client]
        Fixtures[(JSON Fixtures)]
        Schemas[JSON Schemas]
    end

    subgraph Logic [Scripts/Lib Logic]
        Normalize[normalize.py]
        Bots[bots.py]
        Secrets[secrets.py]
    end

    FakeClient -->|Loads| Fixtures
    Fixtures -->|Raw Record| Normalize
    Normalize -->|Filters Noise| Bots
    Normalize -->|Redacts| Secrets
    Normalize -->|Validates Against| Schemas
    Logic -->|Assertions| Pytest[Pytest Runner]
```
The diagram shows how `FakeClient` simulates the GitHub API by loading local fixtures, which are then processed by the normalization logic and validated against project schemas.
Sources: [tests/test_collect_and_normalize.py:28-66](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L28-L66), [tests/test_bots_and_secrets.py:10-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L10-L15)

## Key Components

### Collector and Normalizer Testing
This component validates the assembly of raw records and their conversion into `pr_trajectory` objects. A `FakeClient` class mocks the GitHub client, mapping specific API paths (e.g., `/repos/rmems/corinth-canal/pulls/89`) to local fixture files like `pull_89.json` and `files_89.json`.
Sources: [tests/test_collect_and_normalize.py:28-66](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L28-L66)

| Function/Class | Purpose |
| :--- | :--- |
| `FakeClient` | Mocks GitHub REST API methods `get_json`, `get_text`, and `get_all` using local files. |
| `test_collect_pr_fixture` | Verifies that the collector correctly assembles a raw record from mocked API responses. |
| `test_normalize_validates_against_schema` | Ensures normalized trajectories adhere to `pr_trajectory.schema.json`. |
| `test_extract_validation` | Validates logic for determining if CI/tests passed or failed based on prose and check status. |
Sources: [tests/test_collect_and_normalize.py:69-105](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L69-L105), [scripts/lib/normalize.py:348-439](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L348-L439)

### Bot Filtering and Boilerplate Stripping
The suite includes rigorous testing of the `bots.py` module to ensure that automated reviewer signals (e.g., from `CodeAnt`, `Macroscope`, or `Copilot`) are either stripped from descriptions or excluded from engineering review signals.
Sources: [scripts/lib/bots.py:1-137](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L1-L137), [tests/test_bots_and_secrets.py:18-87](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L18-L87)

```mermaid
sequenceDiagram
    participant T as Test Case
    participant B as bots.py (strip_bot_boilerplate)
    participant M as Matchers (Regex)

    T->>B: Input Markdown with Bot Footer
    B->>M: Apply _CURSOR_BLOCK / _DEVIN_BLOCK
    B->>M: Apply _NOTE_BLOCK (Macroscope)
    B->>M: Apply _GEMINI_IMPORTANT_BLOCK
    M-->>B: Cleaned Text Segments
    B-->>T: Stripped Markdown
```
The sequence diagram illustrates the multi-stage regex application used to clean bot-generated content from PR bodies.
Sources: [scripts/lib/bots.py:80-137](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L80-L137), [tests/test_bots_and_secrets.py:35-87](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L35-L87)

### Secret Redaction and Sanitization
Testing for `lib.secrets` ensures that no sensitive data is committed to the repository. The suite checks for the redaction of:
*   GitHub Tokens (`ghp_...`)
*   OpenAI API Keys (`sk-proj-...`)
*   Home directory paths (e.g., `/home/user/` or `/Users/alice/`)
*   Slack webhooks and PEM private keys
Sources: [tests/test_bots_and_secrets.py:112-166](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L112-L166), [scripts/lib/normalize.py:539-550](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L539-L550)

## Validation Logic Testing
A critical part of the suite is testing the complex heuristics used to determine the `result` of a validation event (pass/fail/flaky) from unstructured text in PR bodies.

### Expected Failure Heuristics
The normalizer must distinguish between a genuine test failure and a "negative test" where a failure is the expected and successful outcome.
Sources: [scripts/lib/normalize.py:293-345](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L293-L345), [tests/test_collect_and_normalize.py:390-488](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L390-L488)

| Scenario | Logic Checked | Expected Result |
| :--- | :--- | :--- |
| "Invalid fixture fails as expected" | `_EXPECTED_FAILURE_CUE` | `pass` |
| "Expected failure did not occur" | `_EXPECTED_FAILURE_CONTRADICTED` | `fail` |
| "CI checks failed on Linux" | `_FAIL_WORD` without cue | `fail` |
| "0 tests failed" | `zero_failures` regex | `pass` |
Sources: [scripts/lib/normalize.py:348-420](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L348-L420), [tests/test_collect_and_normalize.py:126-135, 471-488](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py#L126-L135)

## v1 pipeline tests (new)

The v0.7 pipeline added dedicated test coverage alongside the v0 tests:

| File / fixture | Covers |
|----------------|--------|
| `tests/test_eligibility_artifacts.py` + `tests/eligibility_fixtures.py` | Eligibility ledger build: determinism, strict baseline, fail-closed snapshot rules |
| `tests/fixtures/v1/` (`empty_research_payload.jsonl`, `missing_snapshot.jsonl`, `research_no_disposition.jsonl`) | v1 evidence-anchor enforcement: events without evidence references or git OIDs fail validation |
| `tests/corpus_shard_fixtures.py` | Corpus shard merge: byte-identical deterministic merges, shard/global manifest digests |
| `tests/test_build_manifest.py`, `tests/test_build_status.py`, `tests/test_card_overrides.py` | Manifest building, STATUS.md regeneration, dataset-card overrides |

## Local-agent, migration, and export tests (2026-09/10)

At `58ffcb3` there are 49 `tests/test_*.py` modules (about 520 test functions). New since the last refresh:

| File / fixture | Covers |
|----------------|--------|
| `tests/test_migrate_v0_to_v1.py`, `tests/fixtures/migrate/` | Lossless v0→v1 migration, refusals, byte-identical re-runs |
| `tests/test_hermes_normalize_core.py`, `_edges.py`, `_policy.py`, `tests/hermes_fixtures.py`, `tests/hermes_normalize_test_support.py`, `tests/fixtures/hermes/` | Hermes normalizer: success, interrupted, partial, malformed, truncated, duplicate keys/records, hidden reasoning, secret leaks, `completed=true` with a failing verifier |
| `tests/test_trajectory_v1_1_schema.py` | v1.1 schema |
| `tests/test_local_model_admission.py`, `_failclosed.py`, `tests/test_verify_local_model_admission_cli.py`, `tests/fixtures/local_model_admission/` | Admission decisions, fail-closed reasons, CLI exit codes |
| `tests/test_local_agent_contract.py`, `tests/fixtures/local_agent/` | Offline local-agent contract scenarios |
| `tests/test_ci_contracts.py`, `tests/fixtures/consumer/` | Trajectory/consumer contract policies, future-event leakage |
| `tests/test_export_hf_dataset.py` | HF export merge, dedupe, card, check mode |

See [CI Contracts and Consumers](CI-Contracts-and-Consumers) for which jobs run what.

## Execution Procedures

Developers are instructed to run the testing suite before every commit to ensure schema compliance and data hygiene.

```bash
## Run linting
ruff check scripts/

## Run unit and integration tests
pytest -q

## Run trajectory validation against strict policy
python scripts/validate_jsonl.py --strict-policy datasets/jsonl/*.jsonl

## Offline contracts (also PR CI jobs)
python scripts/trajectory_contract.py
python scripts/local_agent_contract.py
```
Sources: [AGENTS.md:27-35](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L27-L35), [STATUS.md:38-42](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L38-L42)

## Summary
The Testing Suite Overview demonstrates a robust framework for validating the lifecycle of a software engineering trajectory. By combining mocked API interactions, schema validation, and sophisticated text analysis for bot filtering and secret redaction, the suite ensures that only high-quality, sanitized data enters the project's datasets.

### Testing Collection & Normalization

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test_collect_and_normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_collect_and_normalize.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [tests/test_bots_and_secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)

</details>

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0). Earlier page body from the Cubic AI Wiki mirror (2026-08-02) and KAI refresh (2026-09-16 @ `ecf551e`); re-checked against the code where it changed.*
