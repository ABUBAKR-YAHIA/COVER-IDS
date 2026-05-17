# COVER-IDS Methodology Summary

A condensed, self-contained explanation of the framework. For the full presentation, please see the paper.

## 1. The problem

IoT intrusion-detection systems trained on CICIoT2023 routinely report aggregate accuracy above 99 %. Under an empirical class-imbalance ratio of 5,785 : 1, this number is consistent with the model failing on every minority class.

Standard split conformal prediction provides a marginal coverage guarantee — `P[Y ∈ C(X)] ≥ 1 − α` — but the marginal nature of the guarantee permits the same failure mode at the conformal layer. A procedure can satisfy `1 − α = 0.90` perfectly by covering majority classes always and minority classes never.

We need a reliability layer that:

1. Provides **per-class** coverage, not just marginal coverage.
2. Lets the security architect express **different cost** for missing different attack families, without retraining the underlying classifier.
3. Maps prediction sets to a **deterministic, auditable** SOC action.

## 2. The proposal

### 2.1 SCA-CP — Security-Cost-Aware Conformal Prediction

Group the K classes into security tiers `T = {benign, critical, major, minor}` according to the attack-family taxonomy of Neto et al. (2023). Assign each tier `t` a miscoverage budget `α_t`, with smaller `α_t` for more security-critical tiers. In our experiments:

| Tier | α |
|------|---|
| benign | 0.001 |
| critical (DDoS / DoS / Mirai) | 0.01 |
| major (Spoofing / Web) | 0.05 |
| minor (Recon) | 0.10 |

For each class `y ∈ Y`, set `α_y = α_{tier(y)}` and compute the class-conditional split-conformal threshold from the calibration set:

```
q̂_y = Quantile_{(n_y + 1)(1 − α_y) / n_y}({1 − π̂_y(x_i) : (x_i, y_i) ∈ D_cal, y_i = y})
```

The SCA-CP prediction set at test point `x` is

```
C_SCA-CP(x) = {y ∈ Y : 1 − π̂_y(x) ≤ q̂_y}
```

By the standard split-conformal argument applied within each class, this satisfies

```
P[y ∈ C_SCA-CP(X) | Y = y] ≥ 1 − α_y    for every class y
```

provided `n_y ≥ ⌈1 / α_y⌉`. The procedure is post-hoc and does not modify the classifier.

### 2.2 Four-action SOC decision policy

Every prediction set is mapped deterministically to one of four SOC actions:

| Set shape | Action | Tier |
|-----------|--------|------|
| `C(x) = ∅` | Anomaly-flag | D |
| `C(x) = {benign}` | Auto-allow | B |
| `benign ∉ C(x), \|C(x)\| ≥ 1` | Auto-block | A |
| `benign ∈ C(x), \|C(x)\| > 1` | Human-escalate | C |

The mapping has no learnable parameters and exposes a single auditable lever to the security architect: the tier matrix.

### 2.3 Operational metrics

In addition to the standard CP metrics (marginal coverage, per-class coverage, average prediction set size APSS), we introduce two metrics that capture deployment cost more faithfully:

- **DMR** (Dangerous Miscoverage Rate): `P[C(X) = {benign} | Y ≠ benign]`. The fraction of attacks the system would silently auto-allow.
- **HER** (Human Escalation Rate): `P[Action(C(X)) = C-Escalate]`. The fraction of traffic routed to a human analyst.

A reliable IDS minimises DMR while keeping HER under the SOC's analyst-capacity constraint (typically 1–3 % in production environments).

## 3. Why this works empirically

On CICIoT2023 with a 4.72 M-flow test set:

- **Per-tier targets met to four decimal places** across all three backbones (Table 3 of the paper).
- **DMR reduced ≈10× relative to APS / RAPS** (Figure 2 of the paper). At a 10⁴-flows-per-second gateway, this corresponds to roughly one auto-allowed attack every five seconds vs two every second.
- **HER held at 1.1–1.6 %** across all three backbones, well within typical SOC analyst budgets.
- **Model-agnostic**: Kruskal–Wallis test on the per-tier coverages across the three backbones returns p > 0.05 for every tier — the differences between backbones are not statistically discernible.
- **Ablation**: removing the tier matrix (variant 2) costs 0.02 in PCC_min at p = 0.005; removing per-class budgets (variant 3) costs 0.10 in APSS at p < 0.001.

## 4. What this does **not** address

We document these limitations explicitly so users do not over-extrapolate.

- **Adversarial robustness.** Conformal-prediction layers do not on their own provide adversarial robustness. An attacker who can sample model outputs can in principle neutralise parts of the guarantee.
- **Concept drift.** The exchangeability assumption of split CP requires a recalibration policy in deployments running for months/years. We do not address this; it is the subject of separate ongoing work.
- **Single-flow inference.** Some attacks (slow scans, low-and-slow exfiltration) only become evident across multiple flows. A second-stage temporal aggregator on top of per-flow SCA-CP decisions would be needed.
- **Tier-matrix elicitation.** The four budgets are deployment parameters set by the security architect. We do not yet automate this elicitation.

## 5. Reproduction summary

To verify any single number in the paper:

| Number | Source notebook | Output file | Column |
|--------|-----------------|-------------|--------|
| Per-tier coverage of SCA-CP | 01 + 02 | `02_per_tier_coverage.csv` | filter by `method = 'SCA-CP'` |
| DMR with bootstrap CI | 01 + 02 | `03_dmr_bootstrap_ci.csv` | `mean`, `ci_low`, `ci_high` |
| Wilcoxon p-values | 01 + 02 | `04_wilcoxon_tests.csv` | `p_value` |
| Model-agnostic claim | 01 + 02 | `05_sca_cp_consistency.csv` | (3 backbones × 4 tiers) |
| Ablation table | 04 | `06_ablation_summary.csv` | `marginal_coverage`, `pcc_min`, `apss`, `dmr_strict`, `her` |
| Ablation Wilcoxon | 04 | `07_ablation_wilcoxon.csv` | `p_value` |
| Per-class coverage | 04 | `08_per_class_metrics.csv` | one column per (method, statistic) |
| Inference time fix | 03 | `09_inference_fix_summary.csv` | `booster_predict_sec_mean` |
| Runtime profile | 01–03 | `10_runtime_profile.csv` | `train_mean`, `inf_mean` |
