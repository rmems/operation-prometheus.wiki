<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Agent Guidelines

Operation Prometheus serves as a software-engineering trajectory forge, designed to extract high-signal engineering artifacts from GitHub and transform them into structured [JSONL trajectory datasets](#schemas-and-data-policy). These guidelines define the constraints and operational requirements for agents and developers interacting with the codebase, specifically focusing on data hygiene, privacy, and the preservation of engineering reasoning.
Sources: [README.md:3-8](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L3-L8), [AGENTS.md:3-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L3-L5)

The primary directive for all agents is the preservation of the engineering trajectory: moving from an issue or review signal through code state and patches to validation and final outcome. This capture mechanism is prioritized over treating source code as a static training signal.
Sources: [AGENTS.md:7-9](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L7-L9), [README.md:12-23](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L12-L23)

## Prime Directive and Core Constraints

Agents must adhere to specific "Do Not" guidelines to maintain repository health and data privacy. Critical restrictions include the prohibition of committing secrets, local configurations, large raw datasets, or model weights directly to the repository.
Sources: [AGENTS.md:18-24](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L18-L24), [datasets/README.md:5-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L5-L10)

### Key Restrictions Table
| Restriction | Description | Source File |
|:---|:---|:---|
| **No Secrets** | Credentials, PATs, and private files must never be committed. | [AGENTS.md:18](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L18) |
| **No Large Raw Data** | `datasets/raw/` is gitignored; only small curated examples are allowed. | [datasets/README.md:7](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L7) |
| **No Model Weights** | Binary artifacts/weights must stay out of the repo. | [AGENTS.md:20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L20) |
| **Read-Only First** | Collection scripts must be read-only; no write automation to GitHub. | [AGENTS.md:15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L15) |

## Data Hygiene and Filtering

A significant portion of the agentic workload involves "cleaning" the engineering signal. This includes detecting automated bot noise and redacting sensitive information.
Sources: [scripts/lib/bots.py:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L1-L5), [scripts/lib/secrets.py:1-4](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L1-L4)

### Bot Filtering Logic
Agents must distinguish between "noise" bots (e.g., Dependabot, Codecov) and "engineering review" bots that provide actionable comments (e.g., Gemini Code Assist, ChatGPT Codex).
Sources: [scripts/lib/bots.py:9-32](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L9-L32), [scripts/lib/normalize.py:17-40](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L17-L40)

```mermaid
flowchart TD
    Start[User/Bot Login Detected] --> CheckAllowlist{In Allowlist?}
    CheckAllowlist -- Yes --> Keep[Keep Signal]
    CheckAllowlist -- No --> CheckMarker{Matches Bot Marker?}
    CheckMarker -- Yes --> Drop[Drop Signal]
    CheckMarker -- No --> UserType{User Type == Bot?}
    UserType -- Yes --> Drop
    UserType -- No --> Keep
```
*The diagram illustrates the logical flow for author filtering during review signal extraction.*
Sources: [scripts/lib/bots.py:96-107](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L96-L107), [scripts/lib/normalize.py:220-235](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L220-L235)

### Content Stripping
Agents must actively strip boilerplate and non-engineering context from PR bodies. This includes:
- **Product Footers**: Removing "Open in Devin Review" or "CodeAnt-AI Description" blocks.
- **Bot Delimiters**: Stripping content between specific HTML comments like `<!-- CURSOR_SUMMARY -->`.
- **Lifecycle Admonitions**: Removing Gemini Code Assist "sunset" notifications while preserving actionable human deprecation notes.
Sources: [scripts/lib/bots.py:35-85](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L35-L85), [scripts/lib/normalize.py:237-250](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L237-L250)

## Security and Privacy (Sanitization)

Agents are responsible for ensuring no PII or credentials enter the trajectory datasets. The project implements high-confidence regex patterns for redaction.
Sources: [scripts/lib/secrets.py:9-62](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L9-L62)

### Redaction Targets
1. **GitHub Tokens**: `ghp_`, `github_pat_`, etc.
2. **Cloud/API Keys**: AWS access keys, OpenAI `sk-` keys.
3. **Private Keys**: Full PEM blocks and truncated diff lines starting with `-----BEGIN`.
4. **Local Paths**: Absolute home paths for Linux (`/home/`), macOS (`/Users/`), and Windows (`C:\Users\`).
Sources: [scripts/lib/secrets.py:11-54](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L11-L54)

```mermaid
flowchart TD
    Raw[Raw Text Input] --> Secrets[redact_secrets]
    Secrets --> HomePaths[redact_home_paths]
    HomePaths --> Cleaned[Sanitized Output]
    
    subgraph Sanitization Process
    Secrets -- Pattern Match --> Redact["[REDACTED]"]
    HomePaths -- Pattern Match --> Placeholder["[HOME_PATH]"]
    end
```
*Sequence of sanitization applied to issue context, before context, and patches.*
Sources: [scripts/lib/secrets.py:65-88](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py#L65-L88), [scripts/lib/normalize.py:730-733](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L730-L733)

## Validation and Committing Workflow

Before any commitment of curated data, agents must execute the validation suite to ensure schema compliance and policy adherence.
Sources: [AGENTS.md:26-36](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L26-L36), [README.md:73-81](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L73-L81)

### Required Pre-Commit Commands
```bash
## Linting
ruff check scripts/

## Unit testing
pytest -q

## Schema Validation (Strict)
python scripts/validate_jsonl.py --strict-policy datasets/jsonl/*.jsonl

## Offline contracts
python scripts/trajectory_contract.py
python scripts/local_agent_contract.py

## Before admitting a local model provider (fail-closed, frozen evidence only)
# python scripts/verify_local_model_admission.py --admissions ... --rights ... \
#   --probe tests/fixtures/local_model_admission/ollama_probe.json --out report.json
```
PR CI also runs `trajectory-contract`, `local-agent-contract`, and `consumer-contract`; all are CPU-only and offline. See [CI Contracts and Consumers](CI-Contracts-and-Consumers).
Sources: [AGENTS.md:28-35](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L28-L35), [STATUS.md:65-69](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L65-L69)

## Extracts stay in their own lane

Extract PRs run in parallel, so an extract must touch **only its own files** — the one exception is a PR also labeled `pipeline` or `schema`, which may edit shared files because that is its job. The `shared-files-guard` CI job enforces this: a data-labeled PR that edits any file on its denylist is rejected unless it carries one of those exempt labels.

| Instead of editing… | Do this |
|---------------------|---------|
| `STATUS.md` | Nothing — generated from `datasets/manifests/`; do not commit it (the guard rejects that); CI refreshes it on `main` after your extract merges |
| `scripts/lib/normalize.py` override dicts | Put `domain_by_pr` / `task_type_by_pr` / `linked_issues_by_pr` on your dataset card |
| `scripts/lib/bots.py` / `scripts/lib/quality.py` | Nothing — bot stripping and quality scoring are pipeline code; label the PR `pipeline` if they genuinely need to change |
| `tests/test_collect_and_normalize.py` | Add `tests/test_overrides_<repo>.py` |

## Dataset Structure Guidelines

Agents must organize trajectories according to the established directory layout to keep the repository inspectable:
- **`datasets/cards/`**: Metadata cards describing datasets (safe to commit).
- **`datasets/jsonl/`**: Small, curated, schema-valid trajectories.
- **`datasets/raw/`**: Local temporary output (MUST NOT be committed).
Sources: [README.md:37-45](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L37-L45), [datasets/README.md:12-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L12-L25)

### Trajectory Metadata Mapping
Agents should use the following mapping when categorizing PRs into the `training_use` schema field:
| Card Bucket | Schema `training_use` |
|:---|:---|
| `repair` | `repair` |
| `validation` | `validation` |
| `feature` | `other` (Schema v0 limit) |
| `review-to-patch` | `review-to-patch` |
Sources: [scripts/lib/normalize.py:42-50](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L42-L50), [datasets/cards/corinth-canal-v0.json:15-19](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-v0.json#L15-L19)

## Conclusion
The Operation Prometheus Agent Guidelines prioritize the integrity of engineering history and the security of contributors. By strictly adhering to bot-filtering, secret redaction, and schema validation protocols, agents ensure that extracted trajectories are high-signal and safe for research and training applications.
Sources: [AGENTS.md:7-16](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L7-L16), [datasets/README.md:12-19](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L12-L19)


## System Architecture

### Architecture Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [scripts/lib/github_client.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/github_client.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
- [datasets/README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md)

</details>

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0). Earlier page body from the Cubic AI Wiki mirror (2026-08-02) and KAI refresh (2026-09-16 @ `ecf551e`); re-checked against the code where it changed.*
