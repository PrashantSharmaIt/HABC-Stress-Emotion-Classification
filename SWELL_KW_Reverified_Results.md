# SWELL-KW — reverified behavioral-feature results

## Scope and historical discrepancy

The uploaded original HRV notebook used a different feature table, fell back to synthetic participant identifiers, fitted global normalization, and did not retain a completed LOSO output supporting the manuscript. The reported 99.65% LOSO, 99.57% clean robustness, 99.59% class-wise and 99.73% BiLSTM figures are historical claims, not verified subject-independent findings. The behavioral-feature experiment below does not reproduce the historical HRV dataset. The old 98.78% random-holdout behavioral notebook also used a different model and excluded many records via complete-case deletion.

## Data and protocol

- 3,139 per-minute Excel rows, 25 genuine participants. Excluded 451 relaxation records; 2,688 records remain (neutral 1,028, time pressure 664, interruption 996).
- 156 sensor/behavioral features after excluding participant, block, condition, timestamp and 12 questionnaire columns. 44,286 missing values (10.56%).
- 10 identical time steps per row; this is static tiling, not actual temporal observations.
- Median imputation and standardization fitted only on the training subjects for each split.
- 25 LOSO folds; five repeated subject-grouped holdouts (GroupShuffleSplit seed 42, test_size=0.3).
- Fixed holdout: PP1, PP2, PP9, PP10, PP12, PP14, PP17, PP24 (872 test samples); training PP3, PP4, PP5, PP6, PP7, PP8, PP11, PP13, PP15, PP16, PP18, PP19, PP20, PP21, PP22, PP23, PP25 (1,816 samples).
- Common architecture with WESAD: CNN 6 filters (3×3), max pool (1×2), flatten; BiLSTM 64 per direction with temporal attention; concatenate; Dense 64 ReLU, dropout 0.3, three-class softmax.
- Maximum 50 epochs, batch size 64, training-loss early stopping patience 5, Adam 0.001, base seed 42, TensorFlow 2.22.0, scikit-learn 1.6.1. Epoch-specific deterministic shuffle and full-model checkpointing were used; resumption is not guaranteed bitwise identical.

## Main results

| Model | LOSO mean accuracy ± SD (%) | Mean macro-F1 (%) | Fixed holdout accuracy (%) | Fixed holdout macro-F1 (%) |
|---|---:|---:|---:|---:|
| HABC | 39.93 ± 13.06 | 36.23 | 45.53 | 43.38 |
| CNN-only | 38.32 ± 12.49 | 33.19 | 41.86 | 41.09 |
| BiLSTM-only | 38.75 ± 13.71 | 34.76 | 50.92 | 50.04 |
| BiLSTM + attention | — | — | 50.11 | 47.86 |
| CNN + BiLSTM (no attention) | — | — | 48.05 | 46.15 |

HABC pooled LOSO: accuracy 39.92%, macro-F1 39.50%, weighted F1 39.82%. Fixed holdout: accuracy 45.53%, macro-F1 43.38%, weighted F1 44.86%. Mean LOSO weighted F1: 36.59%.

| HABC repeated split | Accuracy (%) | Macro-F1 (%) |
|---|---:|---:|
| 1 (reused ablation checkpoint) | 45.53 | 43.38 |
| 2 | 43.91 | 39.50 |
| 3 | 36.61 | 36.23 |
| 4 | 37.24 | 35.98 |
| 5 | 42.79 | 40.68 |
| Mean ± SD | 41.22 ± 3.61 | 39.15 ± 2.79 |

## Paired significance tests

| Comparison | Paired t p | Wilcoxon p | Holm t p | Holm W p |
|---|---:|---:|---:|---:|
| HABC vs CNN | 0.249814 | 0.380984 | 0.499628 | 0.761967 |
| HABC vs BiLSTM | 0.511453 | 0.441837 | 0.511453 | 0.761967 |

No statistically significant difference at 0.05. The training-majority diagnostic baseline was 38.32%. HABC's mean LOSO accuracy is slightly higher than both neural baselines but the BiLSTM-only model wins on the fixed holdout. Overlapping training folds limit statistical interpretation.

## Robustness

Fixed holdout of 872 samples; same trained HABC checkpoint and clean predictions as ablation. Noise is Gaussian, calculated using global signal power in normalized inputs with seed 42. Missingness is element-wise zero masking in normalized tiled inputs, not full sensor dropout. One perturbation seed only.

| SNR | Accuracy (%) |
|---|---:|
| Clean | 45.53 |
| 30 dB | 45.64 |
| 20 dB | 45.76 |
| 10 dB | 45.18 |
| 5 dB | 44.84 |
| 0 dB | 43.81 |

| Missing (%) | Accuracy (%) |
|---|---:|
| 0 | 45.53 |
| 5 | 45.53 |
| 10 | 45.53 |
| 15 | 45.76 |
| 20 | 45.18 |
| 30 | 45.87 |

Small fluctuations do not establish improvements under corruption.

## Class-wise F1

| Class | Pooled LOSO (%) | Fixed holdout (%) |
|---|---:|---:|
| Neutral | 45.02 | 52.29 |
| Time pressure | 37.43 | 32.73 |
| Interruption | 36.06 | 45.12 |
| Macro average | 39.50 | 43.38 |

## Verification

The private results export contains 287 files including a manifest with 286 entries. All manifest hashes and byte sizes matched. The cache was independently reconstructed from the supplied original Excel file and its features, labels, participants and Excel row IDs matched. Across 84 unique training records (75 LOSO + five ablation + four additional group splits), actual indices and labels, prediction probability argmax, reported metrics and training histories matched; all 30 distinct training-split imputer/scaler statistics were independently refitted and matched. Paired tests, 12 robustness prediction files, and pooled/fixed confusion matrices matched. The saved fixed HABC checkpoint's layer configuration was inspected and agrees with the implemented model. We did not retrain models or rerun inference from the checkpoint independently. The student's original Colab log reports matching restored clean predictions.

Total actual epochs: 2,831; mean 33.70 per run; recorded training time 70.29 minutes (excludes checkpoint overhead). GPU at final summary time was not detected; the GPU identity for the original training is not independently established.

The public notebook is a publication copy with duplicate HABC cells removed, compact logs, configurable paths and headings. It retains final results and plots. Only syntax validation was performed after these changes. Raw cache, individual predictions, checkpoints and the full export remain private.
