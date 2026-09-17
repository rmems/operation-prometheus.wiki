<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Provider Integrations

## Introduction

Provider Integrations within Operation Prometheus encompass the configuration, thin clients, and adapters used to interface with external model and inference providers. Rather than hosting large model weights or artifacts within the repository, the project relies on external APIs—such as xAI, OpenAI-compatible endpoints, Anthropic, and local inference engines like Ollama or vLLM—to support evaluation harnesses and extraction agents. 

The primary goal of these integrations is to facilitate the transformation of GitHub engineering history into structured [PR Trajectories](#pr-trajectory-v0) while maintaining a small, inspectable repository footprint. This system ensures that engineering signals, such as review comments and validation outcomes, can be processed by agentic models without committing sensitive credentials or large binary files to version control.

Sources: [providers/README.md:1-11](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/providers/README.md#L1-L11), [README.md:1-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L15), [AGENTS.md:11-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L11-L20)

## Architecture and Scope

The `providers/` directory serves as the centralized location for integration logic. The architecture is designed to be lightweight, focusing on configuration schemas and thin adapter code.

### Components and Logic
*   **Provider Clients:** Wrappers for external APIs used for evals and future extraction agents.
*   **Config Schemas:** Definitions for endpoint configurations and environment variable mappings.
*   **Adapters:** Thin layers that normalize provider-specific responses into the project's internal formats.

Sources: [providers/README.md:12-25](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/providers/README.md#L12-L25)

### Data Flow Overview
The following diagram illustrates how provider integrations sit between the raw GitHub data extraction and the final dataset generation.

```mermaid
flowchart TD
    GH[GitHub API] -->|Raw Records| Coll[Collector Scripts]
    Coll -->|Local Raw JSON| Norm[Normalizer]
    Norm -->|Trajectory JSONL| Prov[Provider Integrations]
    Prov -->|Inference/Eval| Model[External Model Providers]
    Model -->|Refined Signal| DS[Final Datasets]
    
    subgraph External
    Model
    end
    
    subgraph Local_Project
    Coll
    Norm
    Prov
    end
```
The flow ensures that external models are used as utility services for processing engineering trajectories rather than being primary data sources.
Sources: [README.md:83-100](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L83-L100), [providers/README.md:1-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/providers/README.md#L1-L10)

## Supported Providers

The system is designed to support a variety of inference backends. Current and planned subdirectories include:

| Provider Type | Description | Directory |
| :--- | :--- | :--- |
| **xAI** | Integration for Grok models (Grok 4.5 used in current sprints). | `providers/xai/` |
| **OpenAI-Compatible** | Support for standard OpenAI API format. | `providers/openai/` |
| **Anthropic** | Integration for Claude-series models. | `providers/anthropic/` |
| **Local** | Local inference via Ollama or vLLM. | `providers/local/` |

Sources: [providers/README.md:3-5, 25-27](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/providers/README.md#L3-L5), [STATUS.md:3-6](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L3-L6)

## Integration Hygiene and Policy

Operation Prometheus enforces strict data policies regarding what can be included in the provider integration layer. This is governed by the "Prime Directive" to preserve engineering trajectories while maintaining repository security.

### Prohibited Items
To prevent repository bloat and security risks, the following items are strictly forbidden from the `providers/` directory:
*   **Secrets:** API keys, tokens, or credentials (must use environment variables).
*   **Large Artifacts:** Model weights, checkpoints, GGUF files, or safetensors.
*   **Raw Chat Logs:** Primary training should not rely on raw closed-model chat logs.

Sources: [providers/README.md:17-22](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/providers/README.md#L17-L22), [AGENTS.md:21-27](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L21-L27)

### Engineering Review Allowlist
While many automated bot signals are filtered out during normalization, specific provider-based "engineering review" bots are allowlisted because they provide actionable engineering signals.

```python
ENGINEERING_REVIEW_ALLOWLIST: tuple[str, ...] = (
    "gemini-code-assist",
    "chatgpt-codex-connector",
    "chatgpt-codex",
    "codex",
)
```
Sources: [scripts/lib/bots.py:34-40](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L34-L40)

## Implementation Details

### Normalization Integration
The `normalize.py` script identifies review signals from these providers and maps them into the `review_signals` field of the trajectory schema. This process involves stripping provider-specific boilerplate (e.g., Gemini "sunset" notices) to keep the data focused on code changes.

```mermaid
sequenceDiagram
    participant S as Scripts/Normalize
    participant B as Lib/Bots
    participant P as Provider Integration
    S->>B: strip_bot_boilerplate(markdown)
    B-->>S: Cleaned Engineering Signal
    S->>P: Map to Training Use (e.g., review-to-patch)
    P-->>S: Validated Trajectory
```
Sources: [scripts/lib/normalize.py:340-360](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L340-L360), [scripts/lib/bots.py:84-110](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L84-L110)

### Configuration Elements
Key environment variables and configurations are used to manage provider access without committing secrets:
*   `GITHUB_TOKEN`: Used for higher rate limits during data collection.
*   `PROMETHEUS_DATA_ROOT`: Environmental default for sibling data roots (large patches).

Sources: [README.md:88-90](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L88-L90), [STATUS.md:36-38](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L36-L38)

## Conclusion
Provider Integrations in Operation Prometheus provide the necessary interface to leverage advanced LLMs for software engineering research without compromising the project's lightweight and secure architecture. By utilizing thin adapters and strict filtering of bot noise, the project captures high-signal trajectories from external providers to build specialized datasets for the next generation of coding assistants.

Sources: [README.md:1-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L10), [providers/README.md:25-29](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/providers/README.md#L25-L29)

### Training Uses & Future Research

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [schemas/pr_trajectory.schema.json](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/schemas/pr_trajectory.schema.json)
- [STATUS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [datasets/cards/corinth-canal-trajectories-v0.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/cards/corinth-canal-trajectories-v0.md)
</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
