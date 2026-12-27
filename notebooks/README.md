# Experimental Notebooks

This directory contains the reverified implementation and evaluation of the Hybrid Attention-Based CNN-BiLSTM Classifier (HABC) on WESAD and SWELL-KW.

The experiments were completed in December 2026 using Google Colab.

## Available Notebooks

| Notebook | Dataset | Participants | Status |
|---|---|---:|---|
| [WESAD_Reverified_GitHub.ipynb](WESAD_Reverified_GitHub.ipynb) | WESAD | 15 | Completed |
| [SWELL_KW_Reverified.ipynb](SWELL_KW_Reverified.ipynb) | SWELL-KW | 25 | Completed |

## Common Model Architecture

Both notebooks implement the same five model variants:

1. HABC – Full CNN + BiLSTM + Attention model
2. CNN Only
3. BiLSTM Only
4. CNN + BiLSTM without Attention
5. BiLSTM + Attention without CNN

The model architecture remains consistent across both datasets, while input dimensions depend on the dataset.

[View HABC Architecture](../HABC_Architecture.png)

## Implemented Experiments

| Experiment | WESAD | SWELL-KW |
|---|---|---|
| Leave-One-Subject-Out evaluation | 15 folds | 25 folds |
| Repeated cross-subject evaluation | 5 splits | 5 splits |
| Architecture ablation | 5 variants | 5 variants |
| Gaussian noise robustness | Completed | Completed |
| Missing-data robustness | Completed | Completed |
| Paired statistical testing | Completed | Completed |
| Confusion matrices | Completed | Completed |
| Class-wise metrics | Completed | Completed |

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
| Loss function | Categorical cross-entropy |

### Recorded Training Statistics

| Parameter | WESAD | SWELL-KW |
|---|---:|---:|
| Unique training runs | 54 | 84 |
| Actual training epochs | 1,701 | 2,831 |
| Recorded training duration | 87.39 min | 70.29 min |

## Execution Instructions

### Step 1: Configure the Environment

Open the required notebook in Google Colab and enable a GPU runtime if available.

Install any required dependencies using the repository's requirements file.

### Step 2: Configure Dataset and Results Paths

Mount Google Drive and update the notebook's dataset and results directory variables according to your local directory structure.

Refer to the [Dataset Documentation](../datasets/README.md).

### Step 3: Initialize the Notebook

Execute the initial cells in sequence:

1. Library imports and training configuration.
2. Google Drive mounting and storage configuration.
3. Common HABC model builders.
4. Dataset loading and preprocessing.
5. Resumable training infrastructure.

### Step 4: Run the Experiments

Execute the experimental cells in their existing notebook order.

The notebooks save completed fold results and predictions to persistent storage.

### Step 5: Resume Interrupted Training

If the Colab runtime disconnects:

1. Reconnect to a runtime.
2. Execute the required setup and preprocessing cells again.
3. Use the same persistent results directory.
4. Keep the dataset, architecture and training configuration unchanged.
5. Execute the interrupted experimental cell again.

Previously completed folds are detected and skipped.

The SWELL-KW notebook additionally supports epoch-wise full-model checkpoint restoration, including saved optimizer and early stopping state.

WESAD supports completed-fold resumption; interrupted and unfinished folds may require retraining.

### Step 6: Generate Final Results

Execute the remaining evaluation and summary cells.

Robustness analysis reuses existing trained HABC checkpoints.

Statistical testing, confusion matrices and class-wise evaluation reuse saved predictions and do not require additional model training when the required artifacts already exist.

## Evaluation Safeguards

- Participant-independent data splitting.
- Training-only feature normalization.
- Training-only median imputation for SWELL-KW.
- Genuine participant identifiers.
- Corresponding LOSO folds for paired statistical tests.
- Aligned test indices and prediction labels.
- Consistent clean and perturbed robustness test samples.
- Persistent experimental result storage.

## Experimental Results

| Evaluation Protocol | WESAD | SWELL-KW |
|---|---:|---:|
| Mean LOSO Accuracy | 57.90% | 39.93% |
| Mean LOSO Macro-F1 | 41.34% | 36.23% |
| Pooled LOSO Accuracy | 57.95% | 39.92% |
| Pooled LOSO Macro-F1 | 46.41% | 39.50% |
| Fixed Cross-Subject Accuracy | 58.05% | 45.53% |
| Fixed Cross-Subject Macro-F1 | 50.95% | 43.38% |

Detailed experimental results:

- [WESAD Results](../WESAD_Reverified_Results.md)
- [SWELL-KW Results](../SWELL_KW_Reverified_Results.md)

## Reproducibility Notes

The notebooks document completed Colab experiments.

The saved experimental predictions, evaluation summaries and preprocessing statistics were audited for numerical consistency.

The published WESAD notebook was syntax-checked after repository preparation but was not independently retrained or executed end-to-end following those edits.

Exact reproduction may depend on hardware, software versions, random number generation and dataset availability.

Raw datasets, model checkpoints, individual prediction files and private verification archives are not included in this repository.

## Known Limitations

- BiLSTM-only outperforms the full HABC model in fixed cross-subject ablation on both datasets.
- SWELL-KW uses static feature-vector tiling rather than genuine temporal sequences.
- Robustness experiments use a single fixed perturbation seed.
- LOSO statistical comparisons require cautious interpretation due to overlapping training sets.
- Results do not establish consistent superiority of HABC over simpler architectures.
