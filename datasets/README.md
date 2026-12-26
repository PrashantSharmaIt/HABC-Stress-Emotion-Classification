# Datasets

This project evaluates the Hybrid Attention-Based CNN-BiLSTM (HABC) architecture across four datasets.

## Dataset Overview

| Dataset | Data Type | Classification Task |
|---|---|---|
| SWELL-KW | Behavioral features | Stress condition classification |
| MuSe | Music emotion metadata | Emotion quadrant classification |
| WESAD | Physiological sensor signals | Stress and affect classification |
| UTD-MHAD | Skeleton-based motion data | Human action classification |

## Expected Directory Structure

    datasets/
    ├── SWELL_KW/
    │   └── Behavioral-features-per_minute.xlsx
    ├── MuSe/
    │   └── muse_v3.csv
    ├── WESAD/
    │   └── Subject pickle files
    └── UTD_MHAD/
        └── Skeleton .mat files

## Data Availability

Raw datasets are not included in this repository.

Users should obtain datasets from their respective authorized sources and comply with their usage terms.

Dataset paths can be configured within the respective experimental notebooks.

## Reproducibility

Evaluation methods and known dataset-specific limitations are documented in each notebook. Historical results may vary depending on dataset version, preprocessing and experimental configuration.

The UTD-MHAD loader requires compatibility verification with the original skeleton data format before rerunning.
