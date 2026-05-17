# CICIoT2023 Dataset

This repository **does not** redistribute the CICIoT2023 dataset. You must download it directly from the source.

## Official source

**Canadian Institute for Cybersecurity (UNB)**
[https://www.unb.ca/cic/datasets/iotdataset-2023.html](https://www.unb.ca/cic/datasets/iotdataset-2023.html)

The dataset is licensed by the CIC; please review and accept their licence terms before use.

## Dataset description

- **Total flows**: 4,723,822 (after deduplication and label cleaning)
- **Classes**: 34 (1 benign, 33 attacks across 7 families)
- **Features**: 46 statistical flow features
- **Imbalance ratio**: 5,785 : 1 (largest : smallest class)
- **File format**: 169 CSV partitions (1 GB compressed)

## Where to place the data

After downloading, the CSV files must be accessible from the notebooks.

### Local execution

```
COVER-IDS/
└── data/
    └── CICIoT2023/
        ├── part-00000-...-c000.csv
        ├── part-00001-...-c000.csv
        └── ...  (169 CSV files)
```

In every notebook, update the `DATA_PATHS` glob list to point at this directory:

```python
DATA_PATHS = [
    './data/CICIoT2023/*.csv',
    # ... fallback paths
]
```

### Kaggle execution

A community mirror of CICIoT2023 is available on Kaggle:
[https://www.kaggle.com/datasets/madhavmalhotra/unb-cic-iot-dataset](https://www.kaggle.com/datasets/madhavmalhotra/unb-cic-iot-dataset)

Add it as an input dataset to your Kaggle notebook. The notebooks already include the Kaggle path in their `DATA_PATHS` fallback list and will pick it up automatically.

## Smoke test

For a fast end-to-end test you only need **one** CSV file. Set `DEBUG_MODE = True` at the top of any notebook; this restricts loading to:

- 1 file
- 50,000 rows
- 2 split seeds, 1 train seed
- Cap limit 5,000 per class

A full smoke run finishes in approximately 5 minutes on a laptop CPU.

## Attack taxonomy used in this paper

Following Neto et al. (2023), the 33 attack classes are partitioned into 7 families and 4 security tiers:

| Tier | Families | Classes | Total flows |
|------|----------|---------|-------------|
| Benign | — | 1 | 111,210 |
| Critical | DDoS, DoS, Mirai | 19 | 4,473,120 |
| Major | Spoofing, Web | 10 | 116,750 |
| Minor | Recon | 4 | 22,742 |

The exact class-to-tier mapping is encoded as `ATTACK_TAXONOMY` in every notebook; see `notebooks/01_main_experiment_v3.ipynb` for the full dictionary.

## Pre-processing applied in this paper

We do **not** distribute pre-processed data, but our pre-processing is fully deterministic and reproducible from the raw CSVs:

1. Concatenate all 20 CSV partitions, restricted to the 46 documented features and the `label` column.
2. Drop rows whose label is malformed.
3. Stratified three-way split (60 / 20 / 20 train / calibration / test), seed-controlled.
4. Cap-and-Base resampling on the **training set only** (cap 50,000 / class).
5. `RobustScaler` fit on the (resampled) training set, applied to all three subsets.
6. `nan_to_num` clipping for residual ±∞ / NaN values from the raw data.

The calibration and test sets are **never resampled**, preserving the original 5,785:1 imbalance.

## Citation

Please cite the dataset:

> Neto, E. C. P., Dadkhah, S., Ferreira, R., Zohourian, A., Lu, R., & Ghorbani, A. A. (2023).
> CICIoT2023: A real-time dataset and benchmark for large-scale attacks in IoT environment.
> *Sensors*, 23(13), 5941.
