# Notebooks

Four notebooks reproduce every result in the paper. They are intended to be executed **in order**, with the output of each step feeding the next.

## Execution order

### `01_main_experiment_v3.ipynb` — main multi-seed multi-backbone study

Reproduces **Tables 2, 3, 4, 7** and **Figures 1–5** of the paper.

- 3 backbones (XGBoost, LightGBM, Random Forest)
- 6 conformal-prediction methods (Standard, Classwise, APS, RAPS, RAPS-Strict, SCA-CP)
- 3 train seeds × 5 split seeds = **15 runs per (backbone, method)** = 45 runs total
- Bootstrap CIs with 10,000 resamples
- Paired Wilcoxon tests on the 15 runs

**Runtime**: ~226 minutes on Kaggle (4-core CPU + T4 GPU). Set `DEBUG_MODE = True` for a 5-minute smoke run.

**Outputs** (saved to `/kaggle/working/`):
- `main_table_v3.csv` — headline metrics (Table 2)
- `per_tier_long.csv` — per-tier coverage (Table 3, Figure 1)
- `dmr_bootstrap_ci.csv` — DMR with 95% CIs (Figure 2)
- `wilcoxon_tests.csv` — significance tests (Table 7)
- `sca_cp_consistency_mean.csv` — model-agnostic consistency (Figure 4)
- `all_runs.json` — every individual run, fully traceable
- `fig1_per_tier_3backbones.png`, `fig2_dmr_3backbones.png`, etc.

> **Note.** When this notebook was first run, LightGBM produced macro-F1 of 0.18–0.35 because of a training-time interaction with extreme multiclass imbalance. The recovery is implemented as a separate patch (`02_lightgbm_tuning_patch.ipynb`) for transparency. In an end-to-end re-run from scratch, replace the LightGBM trainer in this notebook with the tuned trainer from notebook 02 before executing.

---

### `02_lightgbm_tuning_patch.ipynb` — LightGBM hyperparameter recovery

Patches the LightGBM trainer to recover macro-F1 ≈ 0.78 (matching XGBoost). Re-runs the conformal evaluation for the LightGBM rows of Table 2 only; XGBoost and Random Forest rows are unchanged.

**Key tuning changes**:
- `class_weight = "sqrt"`-balanced (less aggressive than `"balanced"`)
- Internal validation split with `early_stopping(stopping_rounds = 100)`
- `num_leaves = 31`, `min_data_in_leaf = 50`
- `lambda_l1 = 0.1`, `lambda_l2 = 1.0`
- `learning_rate = 0.03`

**Runtime**: ~30 minutes on Kaggle.

**Outputs**:
- `main_table_v3_corrected.csv` — Table 2 with the recovered LightGBM rows
- `per_tier_long_v3_corrected.csv`
- `dmr_bootstrap_ci_v3_corrected.csv`
- `wilcoxon_tests_v3_corrected.csv`
- All five figures, regenerated with the corrected LightGBM data

This notebook depends on the input dataset from notebook 01 only via the dataset path. It does not require notebook 01 to have run first.

---

### `03_lightgbm_inference_fix.ipynb` — paired inference-path verification

Documents a paired comparison of LightGBM's high-level `predict_proba` wrapper (~217 µs/sample) against the low-level `Booster.predict()` interface (~213 µs/sample on the same 4-core Kaggle environment). The measured wall-clock difference is modest (1.0–1.1×); the value of this notebook is the verification, not the speed-up.

**Key verification**: probabilities are **bit-exact identical** between the two APIs (max abs diff = 0 across all 15 runs). Therefore, all conformal-prediction-derived metrics (DMR, coverage, APSS, etc.) are **mathematically unaffected** by the choice of API path. The notebook records the `Booster.predict` timing into the `inference_time_sec` field of the runtime profile reported in Table 6 of the paper.

**Runtime**: ~227 minutes on Kaggle (because re-training LightGBM is required to obtain a model to time).

**Outputs**:
- `runtime_profiling_corrected_fast.csv` — the runtime numbers in **Table 6** of the paper
- `lightgbm_inference_fix_summary.csv` — aggregated inference-time comparison
- `manuscript_inference_disclosure.tex` — the LaTeX disclosure paragraph used in §7.3 of the paper

---

### `04_ablation_study.ipynb` — five-variant SCA-CP ablation

Reproduces **Table 5** and **Figures 6–7** of the paper.

Five SCA-CP variants on the XGBoost backbone, 15 multi-seed runs each:

1. **SCA-CP (Full)** — the proposed method.
2. **SCA-CP (No tier matrix)** — collapse the four-tier matrix to a single attack budget α = 0.05.
3. **SCA-CP (Uniform α)** — single α = 0.10 for all classes.
4. **SCA-CP (Binary security)** — two tiers (benign vs all attacks).
5. **SCA-CP (No decision policy)** — same prediction sets as Full, no four-action mapping.

**Runtime**: ~31 minutes on Kaggle.

**Outputs**:
- `ablation_summary_variants.csv` — Table 5
- `ablation_wilcoxon_tests.csv` — paired tests vs Full SCA-CP
- `ablation_per_class.csv` — full 34-class breakdown
- `fig_ablation_per_tier.png`, `fig_ablation_dmr.png`, `fig_ablation_tradeoff.png`

---

## Dependency graph

```
                CICIoT2023 (raw CSVs)
                          │
                          ▼
            ┌────────────────────────────┐
            │ 01_main_experiment_v3      │
            └──────────────┬─────────────┘
                           │ all_runs.json
            ┌──────────────┼──────────────┐
            ▼              ▼              ▼
    02_LGB_patch      03_inference_fix    04_ablation
    (LGB rows of      (runtime table      (Table 5,
     Table 2 only)     of Table 6)         5 variants × 15)
            │              │              │
            └──────────────┼──────────────┘
                           ▼
                  Paper tables & figures
```

## Smoke test recipe

For a 5-minute end-to-end check on a laptop:

1. Download **one** CICIoT2023 CSV file from the [Kaggle mirror](https://www.kaggle.com/datasets/madhavmalhotra/unb-cic-iot-dataset).
2. Place it under `data/CICIoT2023/`.
3. Open `01_main_experiment_v3.ipynb` and set:
   ```python
   DEBUG_MODE = True
   ```
4. Run all cells.
5. Output is saved to the working directory; you should see `main_table_v3.csv` populated and the per-tier figure rendered.
