# Hugging Face Export

Added in GH#81 (`f020ad1`), card fix in GH#82 (`ad509ea`). `scripts/export_hf_dataset.py` merges the committed per-repo extracts in `datasets/jsonl/*.jsonl` into one Hub-ready dataset under `datasets/hf/`.

## Commands

```bash
python scripts/export_hf_dataset.py           # regenerate datasets/hf/
python scripts/export_hf_dataset.py --check   # exit non-zero if datasets/hf/ is stale
python scripts/export_hf_dataset.py --upload --repo-id <user>/<dataset> --attested <name> [--private]
```

`--upload` needs `huggingface_hub`, `HF_TOKEN` in the environment, and `--attested` (the person who did the pre-publish manual inspection; recorded in the upload commit message). It creates the repo if missing, never changes an existing repo's visibility (a `--private` mismatch exits), and uploads only the three export files.

```mermaid
flowchart LR
    J["datasets/jsonl/*.jsonl<br/>(sorted by version)"] --> D["dedupe by id (later file wins)<br/>REPO_ALIASES rename"]
    D --> L["inject source_license<br/>from REPO_LICENSES"]
    L --> R["trajectories.jsonl (sorted by id)"]
    L --> C["README.md dataset card"]
    L --> M["manifest.json"]
    R & C & M --> U["--upload → Hub dataset repo"]
```

## Outputs (committed at `58ffcb3`)

| File | Content |
| --- | --- |
| `datasets/hf/trajectories.jsonl` | 96 records, sorted by `id`, each with an injected `source_license` (SPDX of the source repo) |
| `datasets/hf/README.md` | Dataset card: `license: other` / `license_name: mixed-per-record`, `configs: data_files: trajectories.jsonl` (pinned in GH#82 so `manifest.json` is not loaded as rows) |
| `datasets/hf/manifest.json` | `record_count` 96, 20 repos, `training_use_counts` (feature 39, repair 22, review-to-patch 21, validation 11, bug-prediction 3), `language_counts` (Rust 70, Python 14, Julia 7, SystemVerilog 5), sha256, license table |

`REPO_ALIASES` maps renamed repos (e.g. `rmems/worktrees-hives` → `rmems/writ`, `rmems/limbic-critic` / `rmems/myelin-accelerator` → `Limen-Neural/…`). STATUS.md counts 97 trajectories over 21 extracts; the export has 96 because re-extracts of the same PR share an `id` and are deduped (at `58ffcb3` the one duplicate is `rmems-grok-ozempic-42`, present in both `grok-ozempic-v0` and `grok-ozempic-v1`).

## Before publishing

`docs/data-policy.md` requires a manual inspection pass before any generated dataset is published or used for training. Tests: `tests/test_export_hf_dataset.py`.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `58ffcb3` (main @ 0.6.0)*
