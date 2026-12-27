# WESAD — reverified results

The historical experiment records are archived privately for provenance; the active repository retains only the corrected WESAD notebook. Historical normalization was fitted across all windows before splitting, including held-out subjects. Corrected results use fold-specific training-only normalization, different training limits and seed settings and should not be described as an exact historical reproduction.

## Protocol and model

15 subjects (S2–S11, S13–S17), 6,569 windows (baseline 3,502; stress 1,972; amusement 1,095). All eight chest channels: ACC×3, ECG, EDA, EMG, respiration and temperature. 10-second windows with 50% overlap; 700 Hz decimated to 70 Hz, giving 700 time steps. StandardScaler fitted on training subjects alone. Fixed first GroupShuffleSplit holdout (seed 42, test_size=0.3): S2, S7, S11, S14, S16, 2,181 test and 4,388 training windows. Train-only scaling used for each LOSO and group split.

Same model architecture as SWELL: CNN 6 filters, 3×3 kernel, 1×2 pooling; BiLSTM 64 per direction, custom attention, concatenation, Dense 64 ReLU, dropout .3 and three-class softmax. Maximum 50 epochs, batch 64, training-loss early stopping patience 5, Adam 0.001, seed 42. TensorFlow 2.22.0, scikit-learn 1.6.1, Tesla T4 recorded at final summary. 54 unique completed runs, 1,701 epochs, recorded training time 87.39 minutes.

## Main results

| Model | LOSO accuracy ± SD (%) | LOSO macro-F1 (%) | Fixed holdout accuracy (%) | Fixed holdout macro-F1 (%) |
|---|---:|---:|---:|---:|
| HABC | 57.90 ± 20.55 | 41.34 | 58.05 | 50.95 |
| CNN-only | 45.69 ± 20.40 | 31.87 | 57.04 | 47.13 |
| BiLSTM-only | 61.41 ± 21.81 | 47.37 | 61.12 | 56.47 |
| BiLSTM + attention | — | — | 56.35 | 48.39 |
| CNN + BiLSTM without attention | — | — | 54.29 | 47.64 |

HABC pooled LOSO accuracy 57.95%, macro-F1 46.41%; repeated five-subject-group splits mean accuracy 62.72 ± 3.24%, macro-F1 53.10 ± 5.29%. Mean-fold metrics, pooled LOSO and fixed holdout metrics are distinct.

| Historical manuscript metric | Historical (%) | Corrected (%) |
|---|---:|---:|
| HABC LOSO accuracy | 63.06 | 57.90 |
| HABC fixed ablation accuracy | 55.11 | 58.05 |
| Clean robustness accuracy | 54.15 | 58.05 |
| CNN ablation accuracy | 33.38 | 57.04 |
| CNN LOSO statistical accuracy | 54.12 | 45.69 |
| BiLSTM ablation accuracy | 59.56 | 61.12 |
| BiLSTM LOSO statistical accuracy | 58.78 | 61.41 |
| LOSO mean macro-F1 | 49.98 | 41.34 |
| Fixed holdout class-wise macro-F1 | 55.42 (unconfirmed) | 50.95 |

Historical ablation and robustness used separate training; the corrected robustness shares the ablation checkpoint. The historical 55.42% class-wise value could not be verified from retained original output/prediction evidence.

## Paired LOSO significance

| Comparison | Paired t p | Wilcoxon p |
|---|---:|---:|
| HABC vs CNN | 0.027976 | 0.027708 |
| HABC vs BiLSTM | 0.181181 | 0.132957 |

Neither comparison remains significant after Holm correction for the two comparisons within each test family. BiLSTM-only is more accurate than HABC on both LOSO and fixed holdout.

## Robustness and class-wise evaluation

Same fixed holdout HABC checkpoint, 2,181 test samples. Gaussian noise in normalized space, seed 42, random element-wise zero masking.

| SNR | Accuracy (%) |
|---|---:|
| Clean | 58.05 |
| 30 dB | 58.09 |
| 20 dB | 58.05 |
| 10 dB | 58.41 |
| 5 dB | 57.82 |
| 0 dB | 55.20 |

| Missing (%) | Accuracy (%) |
|---|---:|
| 0 | 58.05 |
| 5 | 58.00 |
| 10 | 57.59 |
| 15 | 57.36 |
| 20 | 56.81 |
| 30 | 55.80 |

| Class | Pooled LOSO F1 (%) | Fixed holdout F1 (%) |
|---|---:|---:|
| Baseline | 73.75 | 65.48 |
| Stress | 51.73 | 57.89 |
| Amusement | 13.74 | 29.49 |

Subject heterogeneity, class imbalance, weak amusement classification, overlapping LOSO training sets and single-seed perturbations limit claims.

## Verification

All 137 manifest entries matched hashes and sizes. All 54 saved training records matched their prediction metrics and corresponding train/test indices and labels. All 20 distinct training-split scalers independently refitted from the unnormalized window cache matched saved statistics. Paired tests, robustness prediction records, and confusion matrices matched. No retraining, independent model inference or raw-window re-extraction was performed for the audit.

The [publication notebook](notebooks/WESAD_Reverified_GitHub.ipynb) retains original outputs with headings, configurable paths, fresh-run fold limit and dynamic run IDs; the unexecuted sanity cell was removed. Publishing edits were syntax-checked, not re-executed. Keep raw data and private evidence off public GitHub.
