# HABC — WESAD reverified results

**Status:** Corrected experiments completed on 26 December 2026. This report accompanies [the reverified notebook](notebooks/WESAD_Reverified_GitHub.ipynb). The original [WESAD notebook](notebooks/WESAD.ipynb) is retained for historical provenance; its results must not be mixed with the corrected results.

## Data and evaluation protocol

- 15 participants: S2–S11 and S13–S17 (6,569 windows).
- Eight chest channels: three accelerometer axes, ECG, EDA, EMG, respiration and temperature.
- 10-second windows, 50% overlap; 700 Hz original sampling, decimation to 70 Hz (700 time steps per window). At least 80% valid labels per window; assign the modal valid label.
- Three classes: baseline (3,502), stress (1,972) and amusement (1,095).
- StandardScaler fitted independently on training-subject windows only, then applied to the held-out windows. No held-out subject is used to fit the scaler in the corrected evaluation.
- LOSO: 15 folds, holding out every subject once. Fixed holdout: GroupShuffleSplit, test_size=0.3, random_state=42; training 4,388 windows from subjects S3, S4, S5, S6, S8, S9, S10, S13, S15, S17; testing 2,181 from S2, S7, S11, S14, S16. Five repeated group holdouts are evaluated separately.

## Training configuration

Maximum 50 epochs (historical maximum 100), batch size 64, early stopping patience 5 (historical 10), monitor training loss, restore best weights, Adam learning rate 0.001, categorical cross-entropy, base random seed 42 (fold-specific seeds). TensorFlow 2.22.0, scikit-learn 1.6.1; Tesla T4 GPU recorded at final summary. Architecture preserved. There were 54 unique completed training runs, 1,701 actual epochs in total (mean 31.5 per run) and 87.39 recorded training minutes, excluding preprocessing and other overhead.

## Main results

All scores below are percentages; standard deviations are population standard deviations across subject folds or splits.

| Model | LOSO mean accuracy ± SD | LOSO mean macro-F1 | Fixed holdout accuracy | Fixed holdout macro-F1 |
|---|---:|---:|---:|---:|
| HABC | 57.90 ± 20.55 | 41.34 | 58.05 | 50.95 |
| CNN only | 45.69 ± 20.40 | 31.87 | 57.04 | 47.13 |
| BiLSTM only | 61.41 ± 21.81 | 47.37 | 61.12 | 56.47 |
| CNN + BiLSTM (no attention) | — | — | 54.29 | 47.64 |
| BiLSTM + attention | — | — | 56.35 | 48.39 |

HABC repeated five-split cross-subject accuracy: **62.72 ± 3.24%**; mean macro-F1: **53.10 ± 5.29%**. The first split is the fixed ablation holdout and reuses its predictions. HABC pooled LOSO (all 6,569 out-of-fold predictions) accuracy: **57.95%**, macro-F1: **46.41%**. Pooled metrics are not the arithmetic mean of subject-level metrics.

### Historical manuscript values versus corrected results

| Metric | Historical (%) | Corrected (%) | Interpretation |
|---|---:|---:|---|
| HABC LOSO accuracy | 63.06 | 57.90 | Mean of 15 subject folds |
| HABC fixed ablation accuracy | 55.11 | 58.05 | Single grouped holdout |
| HABC clean robustness | 54.15 | 58.05 | Same holdout; corrected run reuses ablation checkpoint |
| CNN-only ablation accuracy | 33.38 | 57.04 | Single grouped holdout |
| CNN-only statistical-table accuracy | 54.12 | 45.69 | Subject-level LOSO mean |
| BiLSTM-only ablation accuracy | 59.56 | 61.12 | Single grouped holdout |
| BiLSTM-only statistical-table accuracy | 58.78 | 61.41 | Subject-level LOSO mean |
| HABC LOSO macro-F1 | 49.98 | 41.34 | Mean of fold macro-F1 scores |
| HABC class-wise macro-F1 | 55.42* | 50.95 | Fixed holdout; corrected predictions reused |

\* Historical 55.42% could not be independently confirmed from the retained original prediction/output evidence. It should not be treated as verified. The historical WESAD code fitted global normalization before evaluation, which included held-out subjects. The corrected protocol fixes this leakage. Differences cannot be attributed solely to normalization because training limits, early stopping and randomization also changed.

## Statistical comparison (15 paired LOSO folds)

| Comparison | HABC mean | Baseline mean | Paired t-test p | Wilcoxon p |
|---|---:|---:|---:|---:|
| HABC vs CNN | 57.90% | 45.69% | 0.027976 | 0.027708 |
| HABC vs BiLSTM | 57.90% | 61.41% | 0.181181 | 0.132957 |

The CNN comparison is nominally significant at unadjusted alpha=0.05; after Holm correction for two comparisons within each test family (CNN adjusted p ≈ 0.05595 and 0.05542), neither comparison is significant. The tests use the same held-out subjects and matching test indices and labels. Overlapping training folds limit inferential interpretation. BiLSTM-only exceeds HABC in both LOSO and the fixed ablation holdout; no universal superiority claim is supported.

## Robustness (fixed holdout, 2,181 windows)

The same HABC checkpoint and normalized test windows as the ablation experiment were reused. No extra training was performed. Gaussian noise is added to normalized test inputs using global signal power and seed 42. Missingness uses random element-wise zero masking in normalized space (zero corresponds to the training-feature mean). Single perturbation seed; not a claim about performance under real-world sensor outages.

| SNR (dB) | Accuracy (%) |
|---|---:|
| Clean | 58.05 |
| 30 | 58.09 |
| 20 | 58.05 |
| 10 | 58.41 |
| 5 | 57.82 |
| 0 | 55.20 |

| Missing values (%) | Accuracy (%) |
|---|---:|
| 0 | 58.05 |
| 5 | 58.00 |
| 10 | 57.59 |
| 15 | 57.36 |
| 20 | 56.81 |
| 30 | 55.80 |

## Class-wise metrics

| Class | Pooled LOSO F1 (%) | Fixed holdout F1 (%) |
|---|---:|---:|
| Baseline | 73.75 | 65.48 |
| Stress | 51.73 | 57.89 |
| Amusement | 13.74 | 29.49 |
| Macro average | 46.41 | 50.95 |

Amusement classification remains weak. Subject-level variability and class imbalance are important limitations.

## Verification and publication boundary

The completed Colab notebook and private result archive were inspected. All 137 manifest entries matched the saved file hashes and sizes. For all 54 model training records, the training/test indices, ground-truth labels, predicted classes, probability argmax and saved accuracy/F1 matched; all 20 distinct split scalers were independently refitted from the supplied unnormalized window cache and matched the saved training-only statistics. The paired tests, 12 robustness prediction records and confusion matrices were recalculated and matched. This audit did not retrain models, regenerate their probabilities from weights, or re-extract windows from the original participant pickle recordings.

The repository-ready notebook preserves the historical corrected execution outputs; only headings, configurable paths, fresh-run fold limit, dynamic run IDs and removal of the unexecuted full-dataset sanity cell were changed for publication. The revised source was syntax-checked, not re-executed. For exact reruns, use the same environment and authorized dataset files; bitwise-identical GPU training is not guaranteed.

The source notebook, aggregate metrics and figures are suitable for research documentation. Keep dataset caches, raw physiological data, individual prediction files and checkpoints off the public repository unless the dataset terms explicitly permit redistribution. The full private evidence archive can be retained for authorized supervisor review.
