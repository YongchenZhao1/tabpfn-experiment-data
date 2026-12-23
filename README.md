# tabpfn-experiment-data

Experimental results, trajectory data, dataset splits, and model checkpoints for our TabPFN-based experiments.

## Download

The complete package is attached to the **[data-v1.0](https://github.com/YongchenZhao1/tabpfn-experiment-data/releases/tag/data-v1.0)** release:

**➡ [Download data.zip (339 MB, 179 files)](https://github.com/YongchenZhao1/tabpfn-experiment-data/releases/download/data-v1.0/data.zip)**

Unzip and you get a top-level `data/` folder:

```bash
unzip data.zip
```

## Contents

| Path | Files | Size | Description |
| --- | ---: | ---: | --- |
| `data/exp_results/` | 39 | 0.2 MB | Aggregated experiment results: JSON summaries and CSV tables (cross-validation, LOFO, few-shot, ablations, significance tests, SHAP importance, learning curves, TabPFN / baseline comparisons, feature-system definitions, etc.) |
| `data/trajectories/` | 132 | 308.9 MB | Run trajectories stored as compressed NumPy archives (`.npz`), one per run |
| `data/ml_splits/` | 6 | 0.7 MB | Train / validation / test splits and design-dataset tables (`train.csv`, `val.csv`, `test.csv`, `design_dataset.csv`, `design_only.csv`, `run_targets.csv`) |
| `data/tabpfn_models/` | 1 | 42.3 MB | TabPFN v2 regressor checkpoint (`tabpfn-v2-regressor-v2_default.ckpt`) |
| `data/external_data/` | 1 | 0.05 MB | External reference data (`All-PBE+MBD-Stress-Strain.txt`, PBE+MBD stress–strain reference) |

Key entry point: `data/exp_results/all_results_summary.json` collects the main evaluation results across experiments.

## Notes

- The TabPFN checkpoint in `data/tabpfn_models/` is a third-party model weight; review its original license before reuse or redistribution.
- The release asset is not tracked in git history (the repository itself holds only this README).

## Citation

If you use this data, please cite the accompanying paper (to be added).
