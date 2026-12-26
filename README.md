# HABC – Hybrid Attention-Based CNN-BiLSTM Classifier

A deep learning research project exploring a hybrid neural network architecture for stress, emotion and human action classification across four benchmark datasets.

## Project Overview

This project was developed as part of my B.Tech research work at ABV-IIITM Gwalior.

The objective is to investigate how convolutional neural networks, bidirectional LSTMs and attention mechanisms can be combined for classification across different data modalities, alongside evaluating model robustness and generalization.

## Model Architecture

The HABC architecture combines:

- **CNN:** Feature extraction from structured inputs.
- **BiLSTM:** Bidirectional processing of sequential or structured representations.
- **Attention Mechanism:** Learning relative importance across the recurrent input sequence.
- **Feature Fusion:** Combining CNN and attention-based representations.
- **Dense and Softmax Layers:** Final multi-class classification.

```mermaid
flowchart TD
    A[Input Data] --> B[CNN Branch]
    A --> C[BiLSTM Branch]
    C --> D[Attention Layer]
    B --> E[Feature Fusion]
    D --> E
    E --> F[Dense Layer]
    F --> G[Softmax Classification]
```

## Datasets and Experimental Results

| Dataset | Classification Task | Evaluation Method | Accuracy | Status |
|---|---|---|---:|---|
| SWELL-KW | Stress condition | Random holdout | 98.78% | Historical |
| MuSe | Music emotion | Random holdout | 99.72% | Historical |
| WESAD | Stress and affect | LOSO | 57.90% | Reverified |
| UTD-MHAD | Human action | LOSO | 52.00% | Historical |

LOSO represents Leave-One-Subject-Out evaluation.

Since evaluation protocols and data modalities differ, accuracy values should not be directly compared across datasets.

Historical results are retained for research documentation and should not be interpreted as independently validated findings.

## WESAD – Reverified Experimental Results

The WESAD experiments were re-evaluated in December 2026 to address methodological concerns related to data normalization, evaluation protocols, statistical testing and consistency of reported numerical results.

### Dataset Configuration

| Parameter | Value |
|---|---|
| Participants | 15 |
| Total windows | 6,569 |
| Chest sensor channels | 8 |
| Classes | Baseline, Stress, Amusement |
| Window duration | 10 seconds |
| Window overlap | 50% |
| Sampling rate after downsampling | 70 Hz |
| Time steps per window | 700 |

### Training Configuration

| Parameter | Value |
|---|---|
| Maximum epochs | 50 |
| Batch size | 64 |
| Early stopping patience | 5 |
| Base random seed | 42 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| TensorFlow version | 2.22.0 |
| Scikit-learn version | 1.6.1 |
| Recorded GPU | NVIDIA Tesla T4 |
| Completed training runs | 54 |
| Total actual epochs | 1,701 |
| Recorded training duration | 87.39 minutes |

### Cross-Subject Generalization

| Evaluation Protocol | Accuracy | Macro-F1 |
|---|---:|---:|
| LOSO – Mean of 15 folds | 57.90% | 41.34% |
| Pooled LOSO | 57.95% | 46.41% |
| Fixed cross-subject holdout | 58.05% | 50.95% |
| Repeated cross-subject evaluation (5 splits) | 62.72% | 53.10% |

Mean LOSO metrics, pooled LOSO metrics and fixed cross-subject metrics represent different evaluation and aggregation procedures.

### Architecture Ablation

| Model | Fixed Cross-Subject Accuracy | Macro-F1 |
|---|---:|---:|
| CNN Only | 57.04% | 47.13% |
| BiLSTM Only | 61.12% | 56.47% |
| BiLSTM + Attention | 56.35% | 48.39% |
| CNN + BiLSTM without Attention | 54.29% | 47.64% |
| HABC (Full Model) | 58.05% | 50.95% |

BiLSTM-only achieved higher accuracy than the full HABC architecture in the reverified WESAD ablation and LOSO experiments.

### Statistical Significance Testing

| Comparison | HABC LOSO Accuracy | Baseline LOSO Accuracy | Paired t-test p-value | Wilcoxon p-value |
|---|---:|---:|---:|---:|
| HABC vs CNN | 57.90% | 45.69% | 0.027976 | 0.027708 |
| HABC vs BiLSTM | 57.90% | 61.41% | 0.181181 | 0.132957 |

The comparison against CNN is nominally significant at the unadjusted 0.05 threshold. Neither comparison remains significant after Holm correction for two comparisons within each test family.

### Methodological Corrections

- Removed global normalization before dataset splitting.
- Fitted StandardScaler exclusively on training-subject data for each evaluation split.
- Verified corresponding LOSO folds, test indices and prediction labels.
- Confirmed the use of all eight chest sensor channels.
- Preserved the original five model architectures.
- Reduced maximum epochs from 100 to 50.
- Reduced early stopping patience from 10 to 5.
- Reused the fixed cross-subject HABC checkpoint for robustness testing.
- Reused saved predictions for confusion matrices and class-wise metrics.
- Distinguished mean LOSO, pooled LOSO and cross-subject evaluation results.
- Saved experimental predictions, training histories and fold-level results for verification.

### WESAD Reverified Resources

- [Reverified Experimental Notebook](notebooks/WESAD_Reverified_GitHub.ipynb)
- [Verified Results and Methodology](WESAD_Reverified_Results.md)
- [Original Historical Notebook](notebooks/WESAD.ipynb)

The corrected Colab execution results were audited using saved prediction files, training records, scaler statistics and evaluation summaries.

The repository-ready notebook preserves the completed execution outputs. Subsequent publishing edits were syntax-checked but were not independently retrained or executed end-to-end.

## Research Experiments

Dataset-specific experiments include:

- Cross-subject generalization
- Architecture ablation
- Feature ablation
- Noise and missing-data robustness
- Statistical significance testing
- Sequence-length sensitivity
- Attention visualization
- Confusion matrix analysis
- Class-wise precision, recall and F1-score

The availability of individual experiments varies across datasets.

## Technology Stack

- Python
- TensorFlow and Keras
- NumPy and Pandas
- Scikit-learn
- SciPy
- Matplotlib and Seaborn
- Jupyter Notebook and Google Colab

## Repository Structure

```text
HABC-Stress-Emotion-Classification/
├── notebooks/
│   ├── MuSe.ipynb
│   ├── SWELL_KW.ipynb
│   ├── WESAD.ipynb
│   ├── WESAD_Reverified_GitHub.ipynb
│   ├── UTD_MHAD.ipynb
│   └── README.md
├── datasets/
│   └── README.md
├── WESAD_Reverified_Results.md
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/PrashantSharmaIt/HABC-Stress-Emotion-Classification.git
cd HABC-Stress-Emotion-Classification
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure datasets

Refer to the [Dataset Documentation](datasets/README.md) for expected directory structures.

Datasets must be obtained through their authorized distribution channels.

### 4. Run experiments

Open the relevant notebook in Jupyter or Google Colab and configure the dataset paths before execution.

For the corrected WESAD experiments, use:

```text
notebooks/WESAD_Reverified_GitHub.ipynb
```

The reverified WESAD notebook is designed for Google Colab and supports resuming completed experimental folds using saved results.

GPU acceleration is recommended for deep learning experiments.

## Data Availability

Raw datasets, physiological recordings, preprocessed dataset caches, individual prediction files and model checkpoints are not included in this public repository.

Researchers should obtain datasets through their respective authorized sources and follow applicable dataset usage and redistribution agreements.

## Limitations and Future Work

- Historical SWELL-KW results use random holdout rather than participant-independent evaluation. Further reverification is in progress.
- MuSe emotion labels are derived from input features, limiting independent predictive validity.
- Historical WESAD experiments included global normalization before splitting. This issue has been corrected in the reverified experiments.
- WESAD corrected results differ from historical results in both preprocessing and training configuration.
- BiLSTM-only outperformed HABC in the reverified WESAD LOSO and fixed cross-subject ablation experiments.
- WESAD exhibits substantial subject-level performance variability and weak amusement-class classification.
- WESAD robustness experiments use a single fixed perturbation seed.
- Statistical comparisons should be interpreted cautiously because LOSO training sets overlap.
- UTD-MHAD requires loader compatibility verification with the original skeleton format.
- Reproducible end-to-end execution across different environments requires further validation.
- Future experiments should focus on subject-independent evaluation, class imbalance, multiple random seeds and improved temporal representations.

## Project Status

Research prototype with historical experimental outputs preserved and corrected subject-independent WESAD findings documented.

| Dataset | Reverification Status |
|---|---|
| WESAD | Completed |
| SWELL-KW | In Progress |
| MuSe | Historical Results |
| UTD-MHAD | Historical Results |

## Author

**Prashant Sharma**

Integrated B.Tech (Information Technology) + MBA  
ABV-IIITM Gwalior
