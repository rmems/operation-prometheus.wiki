<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-08-02 -->

# Project Status & Roadmap

Operation Prometheus is a software-engineering trajectory forge designed to extract high-signal engineering artifacts from public GitHub repositories. Its primary purpose is to transform these artifacts into structured training datasets for coding assistants, research agents, and neuromorphic experiments by capturing the full lifecycle of a code change, from issue identification to final validation.
Sources: [README.md:1-10](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L10), [AGENTS.md:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L1-L5)

The project current focuses on the "trajectory" as the primary unit of training signal, documenting the path of: Issue → Implementation → Review → Fix → Validation → Merge.
Sources: [README.md:12-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L12-L20)

## Project Accomplishments

As of the 2026-09-16 refresh (main @ `ecf551e`), the project has moved well past the v0 extract line:

- **Trajectory v1** — lossless event-sourced schema with a provenance envelope (GH#59); every event requires an auditable evidence anchor (GH#70).
- **Inventory-driven resumable event collector** (GH#72) — collects the v0.7 exhaustive corpus from the frozen eligibility ledger with per-PR shards, SHA-256 resume documents, and v1 emit.
- **Exhaustive eligibility & quality ledger** (GH#64) — every public PR under `rmems` and `Limen-Neural` classified offline from an immutable source snapshot; fail-closed on partial data.
- **Deterministic corpus shard merge** (GH#73) — three non-overlapping shards merged byte-identically into one global manifest.
- **Fleet inventory rewritten** from a live 2026-08 scan (GH#41); per-repo docs split one file per source repo for parallel extracts (GH#37).
- **Licensing** — Apache-2.0 `LICENSE` + source-license `NOTICE` added (GH#62).
- **CI** — Qodana free Python Community kept; expired Ultimate Plus removed (GH#69). Qodana CI checks (GH#63).
- Collector/library version bumped to **0.6.0**.

### Since the 2026-09-16 refresh (main @ `58ffcb3`, 2026-10-08)

- **v0→v1 migration CLI** (GH#71) — `scripts/migrate_v0_to_v1.py`, lossless with a refusal report.
- **Hermes local-agent ingestion** (GH#74) — trajectory v1.1 schema and `scripts/normalize_hermes_trajectories.py`.
- **Local-model admission gate** (GH#75, GH#84; Linear RM-1347) — `scripts/verify_local_model_admission.py`.
- **CI contracts** (GH#76) — `trajectory-contract`, `local-agent-contract`, `consumer-contract` jobs and the observable-action export.
- **Hugging Face export** (GH#81, GH#82) — `scripts/export_hf_dataset.py`, `datasets/hf/` (96 deduped records).
- Tooling: CodeRabbit config (GH#78), Devin blueprint (GH#80), `.agents/setup` (GH#79).
- Version is still **0.6.0** (`scripts/lib/__init__.py`). STATUS.md was last regenerated 2026-09-04; extract counts are unchanged.

### Current Extraction Statistics

21 datasets · 97 trajectories (per STATUS.md, regenerated 2026-09-04):

| Dataset | Source repo | Records | Extracted |
|---------|-------------|---------|-----------|
| `corinth-canal-v0` | rmems/corinth-canal | 12 | 2026-08-16 |
| `grok-ozempic-v0` | rmems/grok-ozempic | 8 | 2026-08-16 |
| `limen-axon-encoder-v0` | Limen-Neural/axon-encoder | 3 | 2026-08-16 |
| `myelin-accelerator-v0` | rmems/myelin-accelerator | 5 | 2026-08-16 |
| `grok-ozempic-v1` | rmems/grok-ozempic | 5 | 2026-08-18 |
| `theseus-quarry-v0` | rmems/Theseus-Quarry | 5 | 2026-08-19 |
| `brainstem-daemon-v0` | Limen-Neural/brainstem-daemon | 4 | 2026-08-20 |
| `engram-parser-v0` | rmems/engram-parser | 1 | 2026-08-20 |
| `kinetic-signals-v0` | rmems/kinetic-signals | 5 | 2026-08-20 |
| `neuromod-v0` | Limen-Neural/neuromod | 5 | 2026-08-20 |
| `spike-viz-v0` | rmems/spike-viz | 3 | 2026-08-20 |
| `spikestream-jl-v0` | rmems/SpikeStream.jl | 4 | 2026-08-20 |
| `thalamic-relay-v0` | rmems/thalamic-relay | 3 | 2026-08-20 |
| `worktrees-hives-v0` | rmems/worktrees-hives | 5 | 2026-08-20 |
| `xai-dissect-v0` | rmems/xai-dissect | 4 | 2026-08-20 |
| `agoge-forger-v0` | rmems/agoge-forger | 4 | 2026-09-04 |
| `limbic-critic-v0` | rmems/limbic-critic | 4 | 2026-09-04 |
| `liquidcortex-jl-v0` | rmems/LiquidCortex.jl | 3 | 2026-09-04 |
| `nir-rs-v0` | Limen-Neural/nir-rs | 4 | 2026-09-04 |
| `silicon-hdl-v0` | rmems/silicon-hdl | 5 | 2026-09-04 |
| `synaptic-mesh-v0` | Limen-Neural/synaptic-mesh | 5 | 2026-09-04 |

All use the `pr_trajectory_v0` schema. STATUS.md is generated from `datasets/manifests/` — do not edit it by hand; CI refreshes it on `main`.

## Current System Architecture

The project architecture facilitates the flow of raw GitHub data into structured trajectories while maintaining strict data hygiene and schema compliance.

```mermaid
flowchart TD
    GH[Public GitHub Repos] --> COLL[collect_pr_records.py]
    COLL --> RAW[datasets/raw/ - Gitignored]
    RAW --> NORM[build_trajectory_jsonl.py]
    NORM --> LIB[lib/normalize.py]
    LIB --> VAL[validate_jsonl.py]
    VAL --> JSONL[datasets/jsonl/ - Merged]
    
    subgraph "Normalization Logic"
        LIB --> BF[Bot Filter]
        LIB --> SR[Secret Redactor]
        LIB --> QS[Quality Scorer]
    end
```
*The diagram illustrates the data flow from GitHub extraction to the final validated JSONL datasets.*
Sources: [README.md:58-75](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L58-L75), [STATUS.md:9-11](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L9-L11)

### Trajectory Lifecycle
The project defines a specific lifecycle for engineering data, ensuring the "Prime Directive" of preserving the engineering trajectory is met.

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant REC as Raw Record
    participant TRAJ as Schema Trajectory
    participant OUT as JSONL Dataset
    
    GH->>REC: Fetch PR Body, Reviews, Diffs
    REC->>TRAJ: Extract Issue Context
    REC->>TRAJ: Extract Review Signals
    REC->>TRAJ: Extract Validation Events
    TRAJ->>OUT: Normalize to JSONL (Schema v0)
```
*Sequence of capturing engineering signals into the final schema-compliant format.*
Sources: [AGENTS.md:7-9](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L7-L9), [scripts/lib/normalize.py:465-515](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L465-L515)

## Roadmap & Prioritized Gaps

The roadmap is divided into addressing current gaps in the data pipeline and expanding the scope of extracted data.

### Technical Gaps
*   **Schema Limitations (resolved):** `feature` was added to the `training_use` enum in schema v0.1 (GH#39); feature-bucket records labeled before then carried `other`.
*   **Infrastructure:** Documentation for sibling data roots (e.g., `PROMETHEUS_DATA_ROOT`) to handle large patches is pending.
*   **Data Volume:** Large patches are currently truncated at approximately 96 KiB to maintain repository inspectability.
*   **Noise Reduction:** High levels of bot noise remain in some PR threads (specifically Limen PRs).

Sources: [STATUS.md:25-31](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L25-L31), [scripts/lib/normalize.py:16](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L16)

### Next Sprint Roadmap
1.  **Review Signal Deduplication:** Implementation of deduplication logic and per-PR language overrides.
2.  **Environment Configuration:** Finalizing the `PROMETHEUS_DATA_ROOT` implementation for full patches.
3.  **Limen Wave B Extraction:** Expanding extraction to `neuromod` and `SpikeStream` repositories.
4.  **Schema Evolution:** Updating to Schema v0.1 to explicitly support the `feature` training use bucket.
5.  **Export Adapters:** Creating adapters to convert JSONL into SFT (Supervised Fine-Tuning) pairs for chat and process-supervision models. *(Partly done: v1.1 observable-action `messages` rows for Agoge and the merged Hugging Face export exist; v0/v1 PR extracts are not yet converted to chat rows.)*

Sources: [STATUS.md:33-40](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L33-L40)

## Repository Guidelines

Operation Prometheus maintains strict rules to ensure the repository remains small and focused on high-signal metadata rather than raw data dumps.

*   **Raw Data:** All raw GitHub exports must reside in `datasets/raw/`, which is gitignored.
*   **Model Weights:** No model weights or large binary artifacts may be committed.
*   **Secrets:** Credentials and local configurations are strictly prohibited; the `sanitize_text` and `redact_secrets` utilities are used to prevent leakage.
*   **Validation:** All commits must pass `ruff` checks and schema validation using `scripts/validate_jsonl.py`.

Sources: [AGENTS.md:11-20](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md#L11-L20), [datasets/README.md:5-15](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md#L5-L15), [scripts/lib/normalize.py:516-520](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L516-L520)

## Summary

As of the 2026-09-16 refresh, Project Operation Prometheus runs two dataset lines: the **v0 extract line** (21 PR-trajectory datasets, 97 trajectories, `pr_trajectory_v0` schema) and the **v0.7 exhaustive corpus** pipeline — eligibility ledger → inventory-driven event collection → deterministic shard merge → global manifest, emitting the event-sourced **Trajectory v1** format with per-event evidence anchors. The immediate roadmap focuses on completing the v0.7 corpus extraction and expanding dataset variety for SFT training of coding agents.
Sources: [STATUS.md:6-40](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/STATUS.md#L6-L40), [README.md:1-5](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md#L1-L5)

### Agent Guidelines

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [scripts/lib/secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py)
- [README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/README.md)
- [datasets/README.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/datasets/README.md)
</details>

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0). Earlier page body from the Cubic AI Wiki mirror (2026-08-02) and KAI refresh (2026-09-16 @ `ecf551e`); re-checked against the code where it changed.*
