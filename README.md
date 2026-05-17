# COVER-IDS: Security-Cost-Aware Conformal Prediction for Reliable IoT Intrusion Detection

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/)
[![Paper](https://img.shields.io/badge/Paper-Computers%20%26%20Security-red)](#citation)
[![Dataset: CICIoT2023](https://img.shields.io/badge/Dataset-CICIoT2023-green)](https://www.unb.ca/cic/datasets/iotdataset-2023.html)

Reproducibility artefacts for the paper:

> **COVER-IDS: Security-Cost-Aware Conformal Prediction for Reliable IoT Intrusion Detection under Extreme Class Imbalance**
> Abubakr Al-Ashmali and Manjaiah D. H.
> Submitted to *Computers & Security*, 2026.

---

## What this is

COVER-IDS is a **model-agnostic, post-hoc reliability layer** for IoT intrusion detection. It wraps any probabilistic classifier with:

1. **SCA-CP** — Security-Cost-Aware Conformal Prediction. A class-conditional conformal procedure where each class's miscoverage budget is derived from a four-tier security severity matrix (`benign`, `critical`, `major`, `minor`).
2. **A four-action SOC decision policy** that maps prediction sets deterministically to one of four actions: auto-block, auto-allow, human-escalation, or anomaly-flag.
3. **Two operational metrics** (`DMR`, `HER`) that capture the deployment cost of an IDS more faithfully than aggregate accuracy.

On CICIoT2023 (4.72M flows, 34 classes, imbalance ratio 5,785:1), SCA-CP:

- meets the prescribed per-tier coverage targets to **four decimal places** across XGBoost, LightGBM, and Random Forest backbones,
- reduces the **Dangerous Miscoverage Rate** by an order of magnitude relative to APS / RAPS,
- keeps the **Human Escalation Rate** at 1.1–1.6 % of traffic (within typical SOC analyst-capacity envelopes),
- adds at most **0.24 s** of post-hoc cost on a 944,000-sample test set.

See the [paper](#citation) for the full presentation and the formal coverage guarantee.

---

## Repository layout

```
COVER-IDS/
├── README.md                            ← this file
├── LICENSE                              ← MIT
├── CITATION.cff                         ← machine-readable citation
├── requirements.txt                     ← exact dependency versions
├── .gitignore
│
├── notebooks/                           ← all experimental code
│   ├── 01_main_experiment_v3.ipynb            ← main 3-backbone × 6-method study (45 runs)
│   ├── 02_lightgbm_tuning_patch.ipynb         ← LightGBM hyperparameter recovery
│   ├── 03_lightgbm_inference_fix.ipynb        ← inference-path verification patch
│   └── 04_ablation_study.ipynb                ← 5-variant SCA-CP ablation (XGBoost, 15 runs)
│
├── data/
│   └── README.md                        ← how to obtain CICIoT2023
│
├── results/                             ← raw experimental outputs
│   ├── tables/                          ← CSV tables used in the paper
│   │   ├── 01_main_table.csv
│   │   ├── 02_per_tier_coverage.csv
│   │   ├── 03_dmr_bootstrap_ci.csv
│   │   ├── 04_wilcoxon_tests.csv
│   │   ├── 05_sca_cp_consistency.csv
│   │   ├── 06_ablation_summary.csv
│   │   ├── 07_ablation_wilcoxon.csv
│   │   ├── 08_per_class_metrics.csv
│   │   ├── 09_inference_fix_summary.csv
│   │   └── 10_runtime_profile.csv
│   └── figures/                         ← publication PNGs
│       ├── fig1_per_tier_3backbones_corrected.png
│       ├── fig2_dmr_3backbones_corrected.png
│       ├── fig3_pareto_3backbones_corrected.png
│       ├── fig4_sca_cp_consistency_corrected.png
│       ├── fig5_tier_decisions_3backbones_corrected.png
│       ├── fig_ablation_per_tier.png
│       ├── fig_ablation_dmr.png
│       └── fig_ablation_tradeoff.png
│
└── docs/
    └── methodology.md                   ← short methodology summary (extension of paper)
```

---

## Quick reproduction

### Option A: full re-run on Kaggle (recommended)

1. Create a new Kaggle notebook.
2. Add dataset *CICIoT2023* (Madhav Malhotra mirror works) as input.
3. Upload `notebooks/01_main_experiment_v3.ipynb`.
4. Set `DEBUG_MODE = True` for a 5-minute smoke run, or `False` for the full 226-minute run that produces the headline results.
5. Repeat for `02`–`04` in order, attaching the output of `01` as input to `02`–`04` where required.

Total Kaggle runtime, full configuration:

| Step | Time |
| --- | ---: |
| 01 — Main experiment (3 backbones × 15 runs) | ~226 min |
| 02 — LightGBM tuning patch | ~30 min |
| 03 — Inference fix | ~227 min |
| 04 — Ablation study | ~31 min |
| **Total** | **~8.5 hours** |

### Option B: smoke test locally (fast)

```bash
git clone https://github.com/<YOUR_USERNAME>/COVER-IDS.git
cd COVER-IDS
pip install -r requirements.txt
jupyter notebook notebooks/01_main_experiment_v3.ipynb
# inside the notebook: set DEBUG_MODE = True
```

A smoke run uses one CSV, ~50 K rows, two split seeds, and finishes in ≈ 5 minutes on a laptop.

---

## Reproducibility notes

- **Determinism**. All seeds (`SEED = 42`, multi-seed grid `range(42, 45) × range(4200, 4205)`) are fixed and logged. Each run records its full manifest (Python / NumPy / XGBoost / LightGBM versions, GPU model, date) in JSON.
- **Three-way split**. We use a *Lock-and-Key* 60 / 20 / 20 stratified split (train / calibration / test). The calibration set is never seen during training, the test set never sees calibration.
- **Multi-seed protocol**. 3 train seeds × 5 split seeds = 15 paired runs per (backbone, method). Bootstrap CIs use 10,000 resamples; method comparisons use the paired Wilcoxon signed-rank test.
- **Class imbalance**. Training uses Cap-and-Base sampling (cap 50,000 per class). Calibration and test sets are **never resampled** — they preserve the original 5,785:1 imbalance.

---

## Honest disclosures

We document operational findings that we believe to be useful to anyone deploying these methods.

- **LightGBM training collapse under default hyperparameters.** A first attempt produced macro-F1 ≈ 0.18–0.35 because LightGBM's leaf-wise growth strategy is sensitive to extreme multiclass imbalance. The patch in `02_lightgbm_tuning_patch.ipynb` (sqrt-balanced class weights, internal validation early stopping, `min_data_in_leaf = 50`, `λ₂ = 1.0`) recovers macro-F1 ≈ 0.78. See Section 7.3 of the paper.
- **LightGBM `predict_proba` vs `Booster.predict`.** As a paired inference-path check (see `03_lightgbm_inference_fix.ipynb`), we ran both the high-level `predict_proba` wrapper and the low-level `Booster.predict()` interface on the same 15 trained models. The two paths return **bit-exact identical probabilities** (max abs diff = 0 across all 15 runs), and the wall-clock difference between them was modest (~1.0–1.1× on Kaggle's 4-core environment). We report this as a verified inference-path check rather than a meaningful speed-up.
- **APS = RAPS empirically.** On a high-accuracy backbone (top-1 ≈ 0.99 on the bulk DDoS classes), the rank-regularisation in RAPS rarely engages, so APS, RAPS (default), and RAPS-Strict yield numerically identical sets. We report this as a finding; see Section 7.2 of the paper.

---

## How to cite

If you use this repository or the SCA-CP method, please cite the paper:

```bibtex
@article{alashmali2026coverids,
  title   = {{COVER-IDS}: Security-Cost-Aware Conformal Prediction for Reliable {IoT} Intrusion Detection under Extreme Class Imbalance},
  author  = {Al-Ashmali, Abubakr and Manjaiah, D. H.},
  journal = {Computers \& Security},
  year    = {2026},
  note    = {Submitted}
}
```

A machine-readable `CITATION.cff` is provided in the repository root.

---

## License

The code and notebooks in this repository are released under the [MIT License](LICENSE).
The CICIoT2023 dataset is distributed by the Canadian Institute for Cybersecurity under their own terms; see [the dataset page](https://www.unb.ca/cic/datasets/iotdataset-2023.html).

---

## Contact

For questions about the paper or the code:

- **Abubakr Al-Ashmali** — `abubakr.csc@gmail.com`
- **Manjaiah D. H.** — `drmdhmu@gmail.com`

Department of Computer Science, Mangalore University, Mangaluru, Karnataka, India.

---

## Acknowledgements

This work uses the publicly available **CICIoT2023** dataset, released by the Canadian Institute for Cybersecurity at the University of New Brunswick. We thank the dataset authors for making this benchmark available.
