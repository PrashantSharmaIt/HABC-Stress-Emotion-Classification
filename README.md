# HABC – Hybrid Attention-Based CNN-BiLSTM Classifier

A deep learning research project investigating a hybrid CNN-BiLSTM architecture with temporal attention for stress and affect classification using WESAD and SWELL-KW benchmark datasets.

## Project Overview

This project was developed as part of my B.Tech research work at ABV-IIITM Gwalior.

The objective is to evaluate a hybrid deep learning architecture for stress classification, focusing on participant-independent generalization, architecture ablation, robustness and statistical analysis.

The experiments were reverified in December 2026 to address methodological concerns and inconsistencies in previously reported numerical results.

Both datasets use the same HABC model architecture, with dataset-specific input dimensions.

## Model Architecture

![HABC Model Architecture](HABC_Architecture.png)

The Hybrid Attention-Based CNN-BiLSTM Classifier consists of two parallel branches.

- **CNN Branch:** Extracts features using convolution, max pooling and flattening.
- **BiLSTM Branch:** Processes the input sequence using a bidirectional LSTM.
- **Attention Layer:** Computes attention weights over recurrent outputs and generates a weighted representation.
- **Feature Fusion:** Concatenates CNN and attention-based representations.
- **Dense Layer:** Learns the combined representation.
- **Softmax Layer:** Performs three-class classification.

### Architecture Configuration

| Component | Configuration |
|---|---|
| Architecture version | original_HABC_v1 |
| CNN filters | 6 |
| Convolution kernel | 3 × 3 |
| Convolution activation | ReLU |
| Convolution padding | Same |
| Max pooling | 1 × 2 |
| Pooling strides | 1 × 2 |
| BiLSTM units | 64 per direction |
| Attention | Trainable temporal attention |
| Feature fusion | Concatenation |
| Dense units | 64 |
| Dense activation | ReLU |
| Dropout | 0.3 |
| Output classes | 3 |
| Output activation | Softmax |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss function | Categorical cross-entropy |

The architecture is consistent across WESAD and SWELL-KW. Input dimensions and total trainable parameter counts differ according to the dataset.

## Datasets

| Parameter | WESAD | SWELL-KW |
|---|---|---|
| Data modality | Physiological signals | Behavioral features |
| Participants | 15 | 25 |
| Total samples | 6,569 windows | 2,688 records |
| Features / Channels | 8 | 156 |
| Time steps | 700 | 10 |
| Input shape | 700 × 8 | 10 × 156 |
| Classes | Baseline, Stress, Amusement | Neutral, Time Pressure, Interruption |
| Temporal representation | Physiological signal windows | Static feature-vector tiling |
| Primary evaluation | LOSO | LOSO |

### WESAD Preprocessing

- All eight chest sensor channels are used.
- Channels include three-axis acceleration, ECG, EDA, EMG, respiration and temperature.
- Window duration: 10 seconds.
- Window overlap: 50%.
- Original sampling frequency: 700 Hz.
- Sampling frequency after downsampling: 70 Hz.
- Windows are labeled using the dominant valid class.
- StandardScaler is fitted exclusively on training-subject samples in each split.

### SWELL-KW Preprocessing

- Dataset: Behavioral-features - per minute.xlsx.
- Original records: 3,139.
- Relaxation records excluded: 451.
- Final records: 2,688.
- Genuine participant identifiers are used.
- Participant identifiers, experimental metadata and questionnaire features are excluded from model inputs.
- Selected behavioral features: 156.
- Missing feature values: 44,286 (10.56%).
- Median imputation and standardization are fitted exclusively on training-subject samples.
- Each static feature vector is repeated across 10 time steps to accommodate the common HABC architecture.

The SWELL-KW representation is based on static feature tiling, not genuine temporal sequences.

Refer to the [Dataset Documentation](datasets/README.md) for further information.

## Training Configuration

| Parameter | Value |
|---|---|
| Maximum epochs | 50 |
| Batch size | 64 |
| Early stopping patience | 5 |
| Early stopping monitor | Training loss |
| Base random seed | 42 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| TensorFlow version | 2.22.0 |
| Scikit-learn version | 1.6.1 |
| Best model weights | Restored |

Both notebooks support resuming completed experimental folds using persistent storage. SWELL-KW additionally supports epoch-wise checkpoint restoration.

### Actual Training Statistics

| Parameter | WESAD | SWELL-KW |
|---|---:|---:|
| Completed training runs | 54 | 84 |
| Total actual epochs | 1,701 | 2,831 |
| Recorded training duration | 87.39 min | 70.29 min |

Across both datasets, 138 unique training runs and 4,532 actual training epochs were recorded.

Recorded training durations exclude some checkpointing and other processing overhead.

## Reverified Experimental Results

### 1. Cross-Subject Generalization

LOSO refers to Leave-One-Subject-Out evaluation, where each participant is held out for testing while the remaining participants are used for training.

| Evaluation Protocol | WESAD Accuracy | WESAD Macro-F1 | SWELL-KW Accuracy | SWELL-KW Macro-F1 |
|---|---:|---:|---:|---:|
| Mean LOSO | 57.90% | 41.34% | 39.93% | 36.23% |
| Pooled LOSO | 57.95% | 46.41% | 39.92% | 39.50% |
| Fixed cross-subject holdout | 58.05% | 50.95% | 45.53% | 43.38% |
| Repeated cross-subject (5 splits) | 62.72% | 53.10% | 41.22% | 39.15% |

### Subject-Level LOSO Variability

| Dataset | Completed Folds | Mean Accuracy ± SD |
|---|---:|---:|
| WESAD | 15/15 | 57.90% ± 20.55% |
| SWELL-KW | 25/25 | 39.93% ± 13.06% |

Mean LOSO, pooled LOSO and cross-subject metrics represent different aggregation and evaluation protocols and should not be used interchangeably.

Results from different datasets should also not be treated as directly comparable measures of task difficulty.

### 2. Architecture Ablation

Five model variants were evaluated on a fixed participant-independent holdout split for each dataset.

| Model Variant | WESAD Accuracy | WESAD Macro-F1 | SWELL-KW Accuracy | SWELL-KW Macro-F1 |
|---|---:|---:|---:|---:|
| CNN Only | 57.04% | 47.13% | 41.86% | 41.09% |
| BiLSTM Only | 61.12% | 56.47% | 50.92% | 50.04% |
| BiLSTM + Attention | 56.35% | 48.39% | 50.11% | 47.86% |
| CNN + BiLSTM without Attention | 54.29% | 47.64% | 48.05% | 46.15% |
| HABC (Full Model) | 58.05% | 50.95% | 45.53% | 43.38% |

BiLSTM-only achieved the highest fixed cross-subject accuracy among the evaluated architectures on both datasets.

The results do not establish consistent superiority of the full HABC model over simpler architectures.

### 3. Robustness to Noise and Missing Data

Robustness experiments reuse the trained HABC checkpoint from the fixed cross-subject evaluation.

The same held-out samples are used for clean, noisy and missing-data predictions.

No additional model training is performed during robustness evaluation.

#### Gaussian Noise

| Noise Level | WESAD Accuracy | SWELL-KW Accuracy |
|---|---:|---:|
| Clean baseline | 58.05% | 45.53% |
| SNR 30 dB | 58.09% | 45.64% |
| SNR 20 dB | 58.05% | 45.76% |
| SNR 10 dB | 58.41% | 45.18% |
| SNR 5 dB | 57.82% | 44.84% |
| SNR 0 dB | 55.20% | 43.81% |

#### Missing Data Simulation

| Missing Percentage | WESAD Accuracy | SWELL-KW Accuracy |
|---|---:|---:|
| 0% | 58.05% | 45.53% |
| 5% | 58.00% | 45.53% |
| 10% | 57.59% | 45.53% |
| 15% | 57.36% | 45.76% |
| 20% | 56.81% | 45.18% |
| 30% | 55.80% | 45.87% |

Gaussian noise and element-wise zero masking are applied to normalized test inputs using a fixed perturbation seed.

Small increases in accuracy under some perturbations do not establish performance improvements or statistical significance.

#### Exact Robustness Evaluation Splits

| Parameter | WESAD | SWELL-KW |
|---|---|---|
| Protocol | Fixed cross-subject holdout | Fixed cross-subject holdout |
| Training participants | 10 | 17 |
| Test participants | 5 | 8 |
| Training samples | 4,388 | 1,816 |
| Test samples | 2,181 | 872 |
| Test participant IDs | S2, S7, S11, S14, S16 | PP1, PP2, PP9, PP10, PP12, PP14, PP17, PP24 |

Training participants:

- WESAD: S3, S4, S5, S6, S8, S9, S10, S13, S15, S17.
- SWELL-KW: PP3, PP4, PP5, PP6, PP7, PP8, PP11, PP13, PP15, PP16, PP18, PP19, PP20, PP21, PP22, PP23, PP25.

### 4. Statistical Significance Testing

Statistical comparisons use paired subject-level LOSO accuracies from corresponding held-out participants.

Matching test indices, prediction labels and training-only preprocessing statistics were checked.

| Dataset | Comparison | HABC Accuracy | Baseline Accuracy | Paired t-test p | Wilcoxon p |
|---|---|---:|---:|---:|---:|
| WESAD | HABC vs CNN | 57.90% | 45.69% | 0.027976 | 0.027708 |
| WESAD | HABC vs BiLSTM | 57.90% | 61.41% | 0.181181 | 0.132957 |
| SWELL-KW | HABC vs CNN | 39.93% | 38.32% | 0.249814 | 0.380984 |
| SWELL-KW | HABC vs BiLSTM | 39.93% | 38.75% | 0.511453 | 0.441837 |

The WESAD comparison against CNN is nominally significant before multiple-comparison adjustment.

None of the comparisons remains statistically significant at the 0.05 threshold after Holm correction for two comparisons within each dataset and test family.

### 5. Class-Wise Performance

#### WESAD – Pooled LOSO

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| Baseline | 74.30% | 73.22% | 73.75% | 3,502 |
| Stress | 47.71% | 56.49% | 51.73% | 1,972 |
| Amusement | 16.48% | 11.78% | 13.74% | 1,095 |
| Macro Average | 46.16% | 47.16% | 46.41% | 6,569 |

#### SWELL-KW – Pooled LOSO

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| Neutral | 44.15% | 45.91% | 45.02% | 1,028 |
| Time Pressure | 34.90% | 40.36% | 37.43% | 664 |
| Interruption | 39.13% | 33.43% | 36.06% | 996 |
| Macro Average | 39.39% | 39.90% | 39.50% | 2,688 |

Confusion matrices and class-wise metrics are calculated using saved predictions without additional model training.

## Methodological Corrections

The December 2026 reverification introduced the following corrections:

- Removed global normalization before dataset splitting.
- Used genuine participant identifiers for subject-independent evaluation.
- Applied training-only median imputation for SWELL-KW.
- Applied training-only standardization for both datasets.
- Excluded SWELL-KW questionnaire features from model inputs.
- Confirmed eight chest sensor channels for WESAD.
- Maintained a common HABC architecture across both datasets.
- Reduced maximum epochs to 50 and early stopping patience to 5.
- Verified corresponding LOSO folds and prediction alignment.
- Reused the fixed cross-subject HABC checkpoint for robustness testing.
- Reused saved predictions for confusion matrices and class-wise metrics.
- Distinguished mean LOSO, pooled LOSO and fixed cross-subject results.
- Implemented persistent checkpoint and experimental result storage.
- Preserved fold-level predictions and training histories for verification.

The corrected results replace the corresponding historical numerical claims for the current evaluation protocols.

However, the corrected experiments are not exact replications of the historical experiments. Preprocessing, training configuration and evaluation procedures were changed. The current SWELL-KW experiments also use behavioral features rather than the previously attempted HRV-based evaluation.

The previously reported near-99% SWELL-KW results are not treated as independently verified participant-independent findings.

## Experimental Resources

### WESAD

- [Reverified WESAD Notebook](notebooks/WESAD_Reverified_GitHub.ipynb)
- [WESAD Results and Methodology](WESAD_Reverified_Results.md)

### SWELL-KW

- [Reverified SWELL-KW Notebook](notebooks/SWELL_KW_Reverified.ipynb)
- [SWELL-KW Results and Methodology](SWELL_KW_Reverified_Results.md)

The corrected Colab execution results were audited using saved predictions, training records, preprocessing statistics and evaluation summaries.

This audit does not constitute independent model retraining or rerunning inference directly from all saved checkpoints.

The repository-ready WESAD notebook was syntax-checked following publishing edits but was not independently executed end-to-end after those edits.

## Technology Stack

- Python
- TensorFlow and Keras
- NumPy and Pandas
- Scikit-learn
- SciPy
- Matplotlib and Seaborn
- Jupyter Notebook
- Google Colab
- Google Drive for persistent experimental storage

## Repository Structure

```text
HABC-Stress-Emotion-Classification/
├── datasets/
│   └── README.md
├── notebooks/
│   ├── README.md
│   ├── WESAD_Reverified_GitHub.ipynb
│   └── SWELL_KW_Reverified.ipynb
├── HABC_Architecture.png
├── WESAD_Reverified_Results.md
├── SWELL_KW_Reverified_Results.md
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/PrashantSharmaIt/HABC-Stress-Emotion-Classification.git
cd HABC-Stress-Emotion-Classification
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Obtain and Configure Datasets

Obtain WESAD and SWELL-KW through their authorized distribution channels.

Refer to the [Dataset Documentation](datasets/README.md) for expected file formats and directory structures.

### 4. Execute the Notebooks

Open the relevant notebook in Google Colab.

- Enable a GPU runtime if available.
- Mount Google Drive.
- Configure the dataset and results paths.
- Execute the setup and preprocessing cells.
- Run the required experiments.
- Use the same persistent results directory and configuration when resuming interrupted experiments.

GPU acceleration is recommended.

Refer to the [Notebook Documentation](notebooks/README.md) for detailed execution instructions.

## Data Availability

Raw datasets, physiological recordings, preprocessed dataset caches, individual prediction files and model checkpoints are not distributed through this public repository.

Researchers must obtain the datasets through authorized sources and comply with applicable dataset usage and redistribution agreements.

Detailed experimental verification artifacts are maintained separately for authorized research review.

## Limitations and Future Work

- HABC does not consistently outperform simpler CNN and BiLSTM architectures.
- BiLSTM-only achieves higher fixed cross-subject accuracy on both datasets.
- WESAD exhibits substantial participant-level variability and weak amusement-class classification.
- SWELL-KW LOSO performance is close to the training-majority diagnostic baseline of 38.32%.
- Static feature tiling in SWELL-KW does not represent genuine temporal behavior.
- Robustness experiments use a single fixed perturbation seed.
- Element-wise missing-data simulation does not represent every real-world sensor failure scenario.
- Statistical comparisons require cautious interpretation because LOSO training sets overlap.
- Early stopping monitors training loss rather than an independent validation set.
- Historical and corrected experimental results are not directly comparable because of methodological differences.
- Reproducible end-to-end execution across different hardware and software environments requires further validation.

Future research should investigate genuine temporal representations, class imbalance, multiple random seeds, participant-independent validation and improved model generalization.

## Project Status

| Dataset | Reverification Status |
|---|---|
| WESAD | Completed |
| SWELL-KW | Completed |

Both datasets have completed subject-independent evaluation, architecture ablation, robustness analysis, paired statistical testing and class-wise evaluation.

This repository documents a research prototype and its corrected experimental findings. It does not claim state-of-the-art performance or consistent superiority over baseline architectures.

## Author

**Prashant Sharma**

Integrated B.Tech (Information Technology) + MBA  
ABV-IIITM Gwalior
