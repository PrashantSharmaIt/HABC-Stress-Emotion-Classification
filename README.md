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

| Dataset | Classification Task | Evaluation Method | Accuracy |
|---|---|---|---:|
| SWELL-KW | Stress condition | Random holdout | 98.78% |
| MuSe | Music emotion | Random holdout | 99.72% |
| WESAD | Stress and affect | LOSO | 63.06% |
| UTD-MHAD | Human action | LOSO | 52.00% |

LOSO represents Leave-One-Subject-Out evaluation.

These are historical experimental results. Since the evaluation protocols and data modalities differ, the accuracy values should not be directly compared.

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

## Technology Stack

- Python
- TensorFlow and Keras
- NumPy and Pandas
- Scikit-learn
- SciPy
- Matplotlib and Seaborn
- Jupyter Notebook and Google Colab

## Repository Structure

    HABC-Stress-Emotion-Classification/
    ├── notebooks/
    │   ├── MuSe.ipynb
    │   ├── SWELL_KW.ipynb
    │   ├── WESAD.ipynb
    │   ├── UTD_MHAD.ipynb
    │   └── README.md
    ├── datasets/
    │   └── README.md
    ├── requirements.txt
    ├── .gitignore
    └── README.md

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

### 4. Run experiments

Open the required notebook in Jupyter or Google Colab and configure the dataset paths before execution.

## Limitations and Future Work

- SWELL-KW uses a random holdout rather than participant-independent evaluation.
- MuSe emotion labels are derived from input features, limiting independent predictive validity.
- WESAD normalization should be fitted within individual training folds.
- UTD-MHAD requires loader compatibility verification with the original skeleton format.
- Exact dependency versions and reproducible end-to-end execution require further validation.
- Future experiments should focus on leakage-free preprocessing, subject-independent evaluation and real temporal representations.

## Project Status

Research prototype with historical experimental outputs preserved for documentation and further experimentation.

## Author

**Prashant Sharma**

Integrated B.Tech (Information Technology) + MBA  
ABV-IIITM Gwalior
