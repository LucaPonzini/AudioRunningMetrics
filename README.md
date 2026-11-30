# Audio-Based Estimation of Running Biomechanics

### A Subject-Independent Approach to Cadence and Ground Contact Time Prediction

**Author:** Luca Ponzini  
**University:** Università degli Studi di Milano  
**Degree:** MSc in Computer Science  
**Course:** Audio Pattern Recognition  
**Academic Year:** 2026/2027

## Overview

This project investigates the feasibility of estimating running biomechanics exclusively from acoustic recordings, without requiring wearable sensors as model inputs.

Using the SoundTrackDB dataset, the proposed methodology combines digital signal processing, acoustic feature extraction, exploratory data analysis, unsupervised learning, supervised regression, and explainable artificial intelligence.

Two biomechanical parameters are investigated:

- **Cadence:** number of steps per minute (spm).
- **Ground Contact Time (GCT):** duration of foot-ground contact, expressed in milliseconds (ms).

The experimental protocol is designed to evaluate generalization to previously unseen runners through a subject-independent development and held-out evaluation strategy.

## Research Objectives

- Investigate the relationship between running sounds and biomechanical parameters.
- Extract informative acoustic descriptors from multiple signal domains.
- Explore the structure of the acoustic feature space through PCA and K-means clustering.
- Compare signal-processing baselines and machine learning regression models.
- Evaluate predictive performance on previously unseen subjects.
- Interpret model predictions through global and local explainability methods.
- Investigate prediction errors, uncertainty, and methodological limitations.

## Dataset

The project uses [SoundTrackDB](https://github.com/Columbia-ICSL/SoundTrackDB), developed by the Columbia Intelligent and Connected Systems Lab.

The original dataset contains approximately 40 hours of treadmill running audio, collected from 61 participants across 363 running sessions in 13 public gyms.

| Dataset characteristic | Value |
|---|---:|
| Participants | 61 |
| Recording sessions | 363 |
| Valid audio windows | 27,373 |
| Window duration | 5 seconds |
| Audio sampling rate | 16,000 Hz |
| Extracted acoustic features | 775 |
| Development subjects | 49 |
| Held-out test subjects | 12 |
| Development windows | 25,023 |
| Held-out test windows | 2,350 |

Cadence and ground contact time reference values are derived from the YOLO-based annotations provided by SoundTrackDB.

The original recordings and the complete generated feature matrix are not distributed through this repository.

## Methodology

The experimental pipeline consists of six sequential stages:

1. Dataset exploration and annotation quality assessment.
2. Audio preprocessing, segmentation, and acoustic feature extraction.
3. Exploratory feature analysis, dimensionality reduction, and clustering.
4. Supervised regression, model selection, and ablation studies.
5. Subject-independent held-out evaluation and uncertainty estimation.
6. Global and local model explainability.

### Acoustic Feature Extraction

The original feature representation contains 775 acoustic descriptors.

| Feature domain | Number of features |
|---|---:|
| Temporal | 26 |
| Spectral | 152 |
| Log-Mel | 256 |
| MFCC | 80 |
| Delta MFCC | 80 |
| Delta-Delta MFCC | 80 |
| Rhythmic | 50 |
| Impact-related | 51 |
| **Total** | **775** |

Additional agreement features derived from acoustic cadence estimators extend the feature representation to 786 dimensions.

Impact-related descriptors characterize acoustic transients and should not be interpreted as direct physical measurements of ground contact time.

### Exploratory Analysis

Principal Component Analysis and K-means clustering are applied to investigate the structure of the development feature space.

The selected clustering configuration identifies two acoustic clusters, which are interpreted as patterns of acoustic variability rather than validated biomechanical running styles.

### Supervised Regression

The investigated approaches include:

- Signal-processing cadence estimators.
- Dummy regression baselines.
- Ridge Regression.
- Random Forest Regression.
- Support Vector Regression.
- Feature ablation experiments.
- Residual learning.
- Selective prediction.
- Weighted regression ensembles.

Model selection is performed using subject-grouped cross-validation on the development set.

The primary evaluation metric is subject-balanced Mean Absolute Error, which assigns equal importance to each participant.

### Final Models

| Target | Final model | Input features |
|---|---|---:|
| Cadence | Random Forest | 50 |
| Ground Contact Time | Weighted ensemble | 786 |

The GCT ensemble combines Ridge Regression, Random Forest, and Support Vector Regression with weights of 0.30, 0.50, and 0.20, respectively.

All final model configurations are frozen before held-out evaluation.

## Experimental Results

The following results are obtained on the independent held-out test set containing 12 previously unseen subjects.

| Metric | Cadence | Ground Contact Time |
|---|---:|---:|
| MAE | 1.7288 spm | 25.7287 ms |
| Subject-balanced MAE | 1.6870 spm | 27.1216 ms |
| RMSE | 2.7325 spm | 32.0882 ms |
| R² | 0.9479 | 0.4022 |
| Relative macro MAE reduction against baseline | 32.57% | 9.75% |

The 95% subject-bootstrap confidence intervals for subject-balanced MAE are:

- Cadence: [1.3777, 2.0309] spm.
- Ground Contact Time: [20.9381, 34.1720] ms.

The results demonstrate substantially stronger predictive performance for cadence than for ground contact time.

Although the final GCT ensemble improves the point estimate of subject-balanced MAE relative to the selected baseline, the paired bootstrap confidence interval includes zero. This improvement should therefore be interpreted cautiously.

### Predicted vs. Reference Values

![Held-out predictive performance](results/held_out_evaluation/figures/01_predicted_vs_reference.png)

### Acoustic Feature Space

![PCA and K-means clustering](results/feature_analysis/figures/kmeans_pca_clusters.png)

## Model Explainability

The project investigates model behavior using complementary explainability methods:

- Random Forest impurity-based feature importance.
- Standardized Ridge regression coefficients.
- Grouped permutation importance.
- TreeSHAP.
- Linear SHAP.
- Exact grouped interventional Shapley values.

Local prediction explanations and failure-case analyses complement the global importance estimates.

For cadence, rhythmic modulation features represent the dominant source of predictive information.

For ground contact time, predictive information is distributed across several acoustic domains, with spectral descriptors receiving the highest grouped Shapley importance in the final ensemble.

![Grouped permutation importance](results/explainability/figures/04_grouped_permutation_importance.png)

Explainability results describe predictive associations and model behavior, not causal biomechanical relationships.

## Repository Structure

```text
AudioPatternRecognition/
├── data/
│   └── processed/
│       ├── features/
│       └── splits/
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_feature_extraction.ipynb
│   ├── 03_feature_analysis.ipynb
│   ├── 04_supervised_regression.ipynb
│   ├── 05_held_out_evaluation.ipynb
│   └── 06_explainability.ipynb
├── results/
│   ├── eda/
│   ├── features/
│   ├── feature_analysis/
│   ├── supervised_regression/
│   ├── held_out_evaluation/
│   └── explainability/
├── licenses/
├── report/
├── requirements.txt
├── .python-version
├── .gitignore
└── README.md
```

## Installation

The original experiments were conducted on macOS using Python 3.12.0 and FFmpeg 9.1.

The exact Python environment is recorded in `requirements.txt`.

Create and activate a virtual environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

Install the Python dependencies:

```bash
python -m pip install -r requirements.txt
```

Install FFmpeg separately. On macOS, Homebrew can be used:

```bash
brew install ffmpeg
```

Verify the environment:

```bash
python --version
ffmpeg -version
```

The dependency snapshot reflects the original macOS environment. Installation on other operating systems may require platform-specific adjustments.

## Dataset Preparation

From the repository root, download the original SoundTrackDB dataset:

```bash
mkdir -p data/raw

git clone https://github.com/Columbia-ICSL/SoundTrackDB.git \
    data/raw/SoundTrackDB
```

Check out the exact dataset revision used in the experiments:

```bash
git -C data/raw/SoundTrackDB checkout \
    aac7a16f7122f5d9ca66a9eba276b7b8efd13856
```

The expected dataset location is:

```text
data/raw/SoundTrackDB/
```

Refer to the original SoundTrackDB documentation for dataset organization and usage conditions.

## Reproducing the Experiments

Open the notebooks using VS Code or Jupyter with the configured Python environment.

Execute the notebooks sequentially:

| Notebook | Purpose |
|---|---|
| 01 | Dataset exploration and annotation analysis |
| 02 | Audio segmentation and acoustic feature extraction |
| 03 | Feature analysis, PCA, and K-means clustering |
| 04 | Supervised regression and model selection |
| 05 | Held-out evaluation and bootstrap analysis |
| 06 | Model explainability and failure analysis |

The original notebook outputs are preserved to document the completed experiments.

The repository retains feature configurations, subject assignments, experimental results, fitted models, and integrity manifests.

The complete feature matrix must be regenerated or restored before executing downstream notebooks.

Exact recovery of archived artifacts may depend on the original software environment, numerical implementation, and serialization behavior. Integrity checks should not be bypassed when regenerated artifacts differ from archived versions.

## Reproducibility and Experimental Integrity

The experimental workflow incorporates:

- Fixed random seeds.
- Subject-independent data partitioning.
- Grouped cross-validation.
- Development-only model selection.
- Frozen final model configurations.
- Subject-level bootstrap confidence intervals.
- Artifact inventories and SHA-256 integrity verification.
- Prediction reconstruction and SHAP additivity checks.

The held-out evaluation and explainability stages do not introduce additional model tuning.

## Limitations

- Audio recordings are collected under treadmill running conditions.
- Generalization to outdoor running has not been established.
- Ground contact time is estimated indirectly from acoustic characteristics.
- Reference annotations may contain measurement and synchronization uncertainty.
- The number of independent participants remains limited.
- The GCT model exhibits systematic underestimation on the held-out set.
- Feature importance and Shapley values do not establish causal relationships.
- Cross-platform reproducibility has not been independently verified.

## Scientific Report

The accompanying scientific report is being prepared using the IEEE conference paper format.

## Dataset Attribution

This project builds upon SoundTrackDB and the following publication:

J. Nie, Y. Fan, Z. Xuan, M. Zhao, R. Wan, M. Preindl, and X. Jiang, “SoundTrack: A Contactless Mobile Solution for Real-time Running Metric Estimation for Treadmill Running in the Wild,” Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies, vol. 9, no. 2, Article 42, June 2025.

DOI: https://doi.org/10.1145/3729486

Original repository: https://github.com/Columbia-ICSL/SoundTrackDB

The original SoundTrackDB repository includes an MIT license, preserved in `licenses/SoundTrackDB-LICENSE.txt`.

## Author

Luca Ponzini

MSc Computer Science — Università degli Studi di Milano

Academic research project developed for the Audio Pattern Recognition course.