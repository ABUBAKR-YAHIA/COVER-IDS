# Results

This directory contains the **paper-ready** outputs of the experiments in `notebooks/`. Every CSV and figure here is referenced directly from the paper.

## Tables

Located in `tables/`. All numbers are means over 15 multi-seed runs (3 train seeds × 5 split seeds), unless noted otherwise.

| File | Paper reference | Description |
|------|-----------------|-------------|
| `01_main_table.csv` | Table 2 | Headline metrics for 6 methods × 3 backbones (marginal cov, PCC_min, APSS, DMR, HER) |
| `02_per_tier_coverage.csv` | Table 3, Figure 1 | Per-tier coverage (benign / critical / major / minor) for every method |
| `03_dmr_bootstrap_ci.csv` | Figure 2 | DMR with bootstrap 95% confidence intervals (10,000 resamples) |
| `04_wilcoxon_tests.csv` | Table 7 | Paired Wilcoxon signed-rank tests (SCA-CP vs each baseline) |
| `05_sca_cp_consistency.csv` | Figure 4 | Per-tier coverage of SCA-CP across backbones (model-agnostic claim) |
| `06_ablation_summary.csv` | Table 5 | Five SCA-CP ablation variants on XGBoost |
| `07_ablation_wilcoxon.csv` | Table 5 | Paired tests of each variant vs Full SCA-CP |
| `08_per_class_metrics.csv` | Table 4 | Per-class coverage for all 34 classes × all methods |
| `09_inference_fix_summary.csv` | Section 7.3 | LightGBM `predict_proba` vs `Booster.predict()` timing comparison |
| `10_runtime_profile.csv` | Table 6 | Training and inference times for the three backbones |

## Figures

Located in `figures/`.

| File | Paper reference | Description |
|------|-----------------|-------------|
| `fig1_per_tier_3backbones_corrected.png` | Figure 1 | Per-tier coverage of all 6 methods on 3 backbones |
| `fig2_dmr_3backbones_corrected.png` | Figure 2 | DMR comparison with bootstrap 95% CIs (log scale) |
| `fig3_pareto_3backbones_corrected.png` | Figure 3 | Coverage–efficiency Pareto front (PCC_min vs APSS) |
| `fig4_sca_cp_consistency_corrected.png` | Figure 4 | SCA-CP per-tier coverage consistency across backbones |
| `fig5_tier_decisions_3backbones_corrected.png` | Figure 5 | Distribution of the four SOC actions per method × backbone |
| `fig_ablation_per_tier.png` | Figure 6 | Per-tier coverage of the 5 SCA-CP ablation variants |
| `fig_ablation_dmr.png` | (suppl.) | DMR comparison across the 5 ablation variants |
| `fig_ablation_tradeoff.png` | (suppl.) | Coverage–efficiency trade-off across ablation variants |

## How these were produced

Every file in this directory is the output of the corresponding notebook in `notebooks/`. The mapping is:

- `01–05` come from `01_main_experiment_v3.ipynb` followed by `02_lightgbm_tuning_patch.ipynb`. The "_corrected" suffix on figure filenames indicates these are the post-LightGBM-tuning figures, which are the ones used in the published paper.
- `06–08` come from `04_ablation_study.ipynb`.
- `09` comes from `03_lightgbm_inference_fix.ipynb`.
- `10` is the final runtime table after the inference fix from `03`.

## Verifying any single number

Every CSV contains enough information to verify the corresponding paper number directly. For example, to check the DMR of SCA-CP on XGBoost reported as `0.0002 ± 0.0000` in Table 2:

```python
import pandas as pd
df = pd.read_csv('results/tables/03_dmr_bootstrap_ci.csv')
row = df[(df['backbone'] == 'XGBoost') & (df['method'] == 'SCA-CP')]
print(row[['mean', 'std', 'ci_low', 'ci_high']])
# Expected: mean ≈ 0.000226, ci_low ≈ 0.000214, ci_high ≈ 0.000239
```
