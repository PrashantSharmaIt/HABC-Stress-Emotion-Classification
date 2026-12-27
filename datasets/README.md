# Datasets

The HABC research project evaluates stress and affect classification using two benchmark datasets: WESAD and SWELL-KW.

## Dataset Overview

| Dataset | Modality | Participants | Samples | Classes | Features |
|---|---|---:|---:|---:|---:|
| WESAD | Physiological signals | 15 | 6,569 | 3 | 8 |
| SWELL-KW | Behavioral features | 25 | 2,688 | 3 | 156 |

## 1. WESAD

Wearable Stress and Affect Detection dataset containing physiological recordings collected using wearable sensors.

### Dataset Configuration

| Parameter | Value |
|---|---|
| Participants | 15 |
| Original sampling rate | 700 Hz |
| Downsampled frequency | 70 Hz |
| Window duration | 10 seconds |
| Window overlap | 50% |
| Time steps | 700 |
| Chest channels | 8 |
| Total windows | 6,569 |

### Sensor Channels

- Three-axis acceleration (ACC × 3)
- Electrocardiogram (ECG)
- Electrodermal activity (EDA)
- Electromyography (EMG)
- Respiration (Resp)
- Temperature (Temp)

### Class Distribution

| Class ID | Class | Windows |
|---|---|---:|
| 0 | Baseline | 3,502 |
| 1 | Stress | 1,972 |
| 2 | Amusement | 1,095 |
| Total | | 6,569 |

### Preprocessing

1. Load subject-specific physiological recordings.
2. Select all eight chest sensor channels.
3. Extract 10-second windows with 50% overlap.
4. Retain windows containing at least 80% valid class labels.
5. Assign window labels using the dominant valid class.
6. Downsample signals by a factor of 10.
7. Create participant-independent evaluation splits.
8. Fit StandardScaler exclusively on training-subject windows.
9. Transform training and test windows using the training-fitted scaler.

Final input shape:

```text
(6569, 700, 8)
```

### Expected Directory Structure

```text
WESAD/
├── S2/S2.pkl
├── S3/S3.pkl
├── S4/S4.pkl
├── S5/S5.pkl
├── S6/S6.pkl
├── S7/S7.pkl
├── S8/S8.pkl
├── S9/S9.pkl
├── S10/S10.pkl
├── S11/S11.pkl
├── S13/S13.pkl
├── S14/S14.pkl
├── S15/S15.pkl
├── S16/S16.pkl
└── S17/S17.pkl
```

### Evaluation Protocols

- Leave-One-Subject-Out: 15 folds.
- Fixed cross-subject holdout: 10 training and 5 test participants.
- Repeated cross-subject evaluation: 5 splits.

### Dataset Source

[WESAD – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/465/wesad+wearable+stress+and+affect+detection)

## 2. SWELL-KW

The SWELL Knowledge Work dataset contains behavioral and other measurements collected during different experimental working conditions.

The corrected experiments use the behavioral feature dataset.

### Dataset Configuration

| Parameter | Value |
|---|---|
| Input file | Behavioral-features - per minute.xlsx |
| Original records | 3,139 |
| Original columns | 172 |
| Excluded relaxation records | 451 |
| Final records | 2,688 |
| Participants | 25 |
| Selected features | 156 |
| Missing feature values | 44,286 |
| Missing percentage | 10.56% |
| Time steps | 10 |

### Class Distribution

| Class ID | Condition | Class | Samples |
|---|---|---|---:|
| 0 | N | Neutral | 1,028 |
| 1 | T | Time Pressure | 664 |
| 2 | I | Interruption | 996 |
| Total | | | 2,688 |

Relaxation condition (R) is excluded from the three-class classification task.

### Preprocessing

1. Load the behavioral features Excel dataset.
2. Retain Neutral, Time Pressure and Interruption conditions.
3. Extract genuine participant identifiers (PP1–PP25).
4. Exclude participant identifiers and experimental metadata.
5. Exclude questionnaire-derived features.
6. Retain 156 behavioral features.
7. Create participant-independent evaluation splits.
8. Fit median imputation exclusively on training-subject samples.
9. Fit StandardScaler exclusively on training-subject samples after imputation.
10. Apply the fitted preprocessing transformations to held-out samples.
11. Repeat each feature vector across 10 time steps.

Excluded questionnaire features include:

- Valence_rc
- Arousal_rc
- Dominance
- Stress
- MentalEffort
- MentalDemand
- PhysicalDemand
- TemporalDemand
- Effort
- Performance_rc
- Frustration
- NasaTLX

Final input shape:

```text
(2688, 10, 156)
```

### Expected Directory Structure

```text
SWELL-KW/
└── Behavioral-features - per minute.xlsx
```

### Evaluation Protocols

- Leave-One-Subject-Out: 25 folds.
- Fixed cross-subject holdout: 17 training and 8 test participants.
- Repeated cross-subject evaluation: 5 splits.

### Temporal Representation Limitation

SWELL-KW behavioral records are represented as static feature vectors repeated over 10 time steps.

This representation supports the common HABC architecture but does not constitute a genuine temporal sequence.

### Dataset Source

[SWELL Knowledge Work Dataset](https://www.swell-project.net/)

## 3. Data Leakage Prevention

Both corrected experimental pipelines use participant-independent evaluation.

The following safeguards are applied:

- Training and test participants do not overlap.
- Genuine participant identifiers are used.
- Global feature normalization is not applied.
- Imputation and scaling are fitted only on training samples.
- Held-out participants are excluded from preprocessing estimation.
- Corresponding model variants use matching evaluation splits.
- Prediction labels and sample indices are saved for verification.
- Robustness experiments reuse identical held-out samples and trained checkpoints.

## 4. Dataset Availability

Raw datasets are not included in this repository.

Researchers must obtain the datasets through their authorized distribution channels and comply with applicable usage and redistribution agreements.

The following artifacts are also excluded from the public repository:

- Raw physiological recordings
- Dataset archives
- Preprocessed dataset caches
- Individual prediction files
- Model checkpoints
- Private experimental verification archives

## 5. Related Notebooks

- [WESAD Reverified Notebook](../notebooks/WESAD_Reverified_GitHub.ipynb)
- [SWELL-KW Reverified Notebook](../notebooks/SWELL_KW_Reverified.ipynb)

Both datasets use the same HABC architecture with dataset-specific input dimensions.

For numerical results and methodological details, refer to the main repository README and the corresponding reverified results documents.
