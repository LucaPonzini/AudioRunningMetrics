
# AudioRunningMetrics

## Audio-Based Estimation of Running Biomechanics

A Subject-Independent Approach to Cadence and Ground Contact Time Prediction.

Academic research project developed for the Audio Pattern Recognition course of the MSc in Computer Science at Università degli Studi di Milano, academic year 2026/2027.

---

## Scientific Report

The complete scientific report describes the methodology, experimental protocol, predictive performance, explainability analysis, and limitations of the proposed approach.

**[Read the scientific report (PDF)](report/AudioRunningMetrics.pdf)**

---

## Project Overview

This project investigates the feasibility of estimating running biomechanics directly from audio recordings using digital signal processing, handcrafted acoustic features, machine learning, and explainable artificial intelligence.

Two biomechanical parameters are considered:

- **Running cadence (spm):** number of steps performed per minute.
- **Ground contact time (ms):** duration of foot-ground contact during each step.

Cadence is directly associated with the periodic structure of running footsteps, whereas ground contact time must be inferred indirectly from acoustic characteristics associated with foot-ground interactions.

The main research question is whether acoustic descriptors can provide reliable estimates of these parameters for previously unseen runners.

## Objectives

- Investigate the acoustic properties of treadmill running recordings.
- Extract complementary features from multiple signal domains.
- Explore the structure of the acoustic feature space through correlation analysis, PCA, and K-means clustering.
- Compare acoustic baselines and supervised regression models.
- Evaluate predictive performance under a subject-independent protocol.
- Investigate model behavior through global and local explainability techniques.

---

## Dataset

The experiments are conducted using [SoundTrackDB](https://github.com/Columbia-ICSL/SoundTrackDB), a dataset of treadmill running recordings introduced by Nie et al. (2025).

### Dataset Summary

| Property | Value |
|---|---:|
| Participants | 61 |
| Recording sessions | 363 |
| Extracted audio windows | 27,463 |
| Accepted audio windows | 27,373 |
| Rejected audio windows | 90 |
| Acceptance rate | 99.67% |
| Accepted audio duration | Approximately 38 hours |
| Sampling rate | 16,000 Hz |
| Window duration | 5 seconds |
| Original acoustic descriptors | 775 |
| Extended feature representation | 786 |

YOLO-based biomechanical annotations are used as the primary reference for cadence and ground contact time.

Window-level regression targets are obtained by aggregating valid reference annotations using the median.

Reference annotations are treated as measurement estimates rather than error-free biomechanical ground truth.

Raw recordings and the complete extracted feature matrix are not distributed with this repository.

---

## Experimental Pipeline

```text
SoundTrackDB
     |
     v
Dataset Exploration
     |
     v
Audio Preprocessing
     |
     v
Acoustic Feature Extraction
     |
     v
Subject-Independent Partition
     |
     +-------------------------+
     |                         |
     v                         v
Development Set           Held-Out Set
     |
     v
Feature Analysis
PCA and K-means
     |
     v
Grouped Cross-Validation
Model Selection
     |
     v
Final Model Fitting
     |                         |
     +-------------------------+
                  |
                  v
         Held-Out Evaluation
                  |
                  v
         Model Explainability
```

## Audio Preprocessing

Audio recordings are decoded and converted into a consistent representation before feature extraction.

| Parameter | Configuration |
|---|---|
| Audio channels | Mono |
| Sampling rate | 16 kHz |
| Window duration | 5 seconds |
| Window overlap | None |
| FFT size | 512 samples |
| STFT frame duration | 32 ms |
| STFT hop duration | 10 ms |
| Mel filters | 64 |
| MFCC coefficients | 20 |
| Delta width | 9 frames |

Annotation quality requirements include:

- Cadence between 100 and 250 spm.
- Ground contact time between 100 and 500 ms.
- At least six valid measurements per target.
- Minimum valid annotation ratio of 80%.
- Minimum temporal coverage of 70%.

Subject identifiers, session identifiers, reference targets, and annotation quality indicators are excluded from the predictive feature vectors.

## Acoustic Feature Extraction

The original representation contains 775 handcrafted acoustic descriptors.

| Feature family | Features |
|---|---:|
| Temporal and statistical | 26 |
| Spectral | 152 |
| Log-Mel | 256 |
| MFCC | 80 |
| Delta MFCC | 80 |
| Delta-delta MFCC | 80 |
| Rhythmic and periodicity | 50 |
| Impact-related | 51 |
| **Total** | **775** |

An additional set of 11 acoustic estimator agreement descriptors is introduced during supervised regression, resulting in an extended representation of 786 features.

Rhythmic descriptors are derived from RMS energy and onset-strength envelopes using:

- Autocorrelation.
- Inter-onset intervals.
- Peak statistics.
- Modulation spectrum analysis.

Impact-related descriptors characterize the temporal shape, prominence, energy distribution, and duration of acoustic impact candidates.

Acoustic impact duration is not assumed to be equivalent to physical ground contact time.

---

## Subject-Independent Evaluation

Participants are assigned to mutually exclusive development and held-out sets.

| Partition | Subjects | Sessions | Windows |
|---|---:|---:|---:|
| Development | 49 | 324 | 25,023 |
| Held-out | 12 | 39 | 2,350 |
| **Total** | **61** | **363** | **27,373** |

Model selection is conducted using five-fold grouped cross-validation on the development set.

Subject identifiers define the cross-validation groups, preventing windows from the same participant from appearing in both training and validation folds.

Data-dependent preprocessing operations are fitted within the training portion of each fold.

The held-out participants are excluded from model fitting and hyperparameter selection.

The primary evaluation metric is subject-balanced mean absolute error (Macro-MAE), which assigns equal importance to each participant regardless of the number of available audio windows.

---

## Exploratory Feature Analysis

The acoustic feature representation is investigated through:

- Feature variability analysis.
- Pearson and Spearman correlations.
- Within-subject and between-subject relationships.
- Feature redundancy analysis.
- Principal component analysis.
- K-means clustering.
- Cluster stability and composition analysis.

The selected K-means configuration contains two clusters and achieves a silhouette score of approximately 0.308.

The resulting clusters are interpreted as patterns of acoustic variability rather than confirmed biomechanical running styles.

![K-means clustering](results/feature_analysis/figures/kmeans_pca_clusters.png)

---

## Supervised Regression

The supervised experiments compare conventional linear and nonlinear regression approaches:

- Ridge Regression.
- Random Forest Regression.
- Support Vector Regression (SVR).
- Weighted regression ensembles.

The experimental analysis also includes:

- Acoustic and non-acoustic baselines.
- Feature-family ablation experiments.
- Alternative feature representations.
- Dimensionality reduction experiments.
- Hyperparameter selection.
- Out-of-fold prediction analysis.
- Ensemble weight selection.

A total of 166 supervised configurations and 830 cross-validation fits are evaluated during model development.

### Final Cadence Model

Random Forest Regression using the rhythmic feature representation.

| Parameter | Value |
|---|---|
| Input features | 50 |
| Number of trees | 300 |
| Maximum depth | 10 |
| Minimum samples per leaf | 2 |
| Maximum features | 0.3 |

### Final Ground Contact Time Model

A weighted ensemble using the extended acoustic feature representation.

| Component | Weight |
|---|---:|
| Ridge Regression | 0.30 |
| Random Forest Regression | 0.50 |
| Support Vector Regression | 0.20 |

The ensemble receives 786 input descriptors before removal of constant features.

The final component configurations are:

- Ridge: alpha = 10.
- Random Forest: 300 trees, maximum depth = 10, minimum samples per leaf = 5, max_features = sqrt.
- SVR: RBF kernel, C = 50, epsilon = 10, gamma = scale.

Final models are fitted using development subjects only.

---

## Experimental Results

### Held-Out Performance

Final predictive performance is evaluated on 12 previously unseen participants.

| Target | Model | MAE | Macro-MAE | RMSE | R² |
|---|---|---:|---:|---:|---:|
| Cadence | Random Forest | 1.73 | 1.69 | 2.73 | 0.948 |
| GCT | Weighted Ensemble | 25.73 | 27.12 | 32.09 | 0.402 |

Cadence errors are expressed in steps per minute, while ground contact time errors are expressed in milliseconds.

### Comparison with Baselines

| Target | Approach | Macro-MAE |
|---|---|---:|
| Cadence | Dummy baseline | 9.84 spm |
| Cadence | Acoustic median baseline | 2.50 spm |
| Cadence | Random Forest | **1.69 spm** |
| GCT | Dummy baseline | 30.28 ms |
| GCT | Cadence-only linear baseline | 30.05 ms |
| GCT | Ridge Regression | 32.78 ms |
| GCT | Random Forest | 27.34 ms |
| GCT | Support Vector Regression | 27.15 ms |
| GCT | Weighted Ensemble | **27.12 ms** |

### Statistical Uncertainty

Subject-level bootstrap resampling is used to estimate uncertainty in predictive performance.

| Target | Macro-MAE | 95% Confidence Interval |
|---|---:|---:|
| Cadence | 1.69 spm | [1.38, 2.03] |
| GCT | 27.12 ms | [20.94, 34.17] |

The cadence model improves upon the acoustic median baseline by approximately 32.57% in subject-balanced MAE.

The GCT ensemble improves upon the cadence-only baseline by approximately 9.75%, although the corresponding paired bootstrap confidence interval includes zero.

Therefore, the GCT improvement over this baseline is not statistically conclusive.

### Predicted vs. Reference Values

![Held-out predictions](results/held_out_evaluation/figures/01_predicted_vs_reference.png)

---

## Model Explainability

The explainability analysis investigates the acoustic information used by the selected regression models.

The following methods are employed:

- Random Forest impurity-based feature importance.
- Standardized Ridge regression coefficients.
- Grouped permutation importance.
- TreeSHAP.
- Analytical interventional Linear SHAP.
- Exact grouped interventional Shapley values for the GCT ensemble.
- Local prediction and failure analysis.

### Cadence

Rhythmic modulation descriptors represent the dominant source of predictive information.

Grouped permutation importance and SHAP analysis identify modulation spectrum and autocorrelation descriptors as the most influential rhythmic feature groups.

### Ground Contact Time

GCT prediction depends on multiple complementary acoustic feature families.

Grouped Shapley analysis of the complete ensemble identifies spectral, cepstral, temporal, and Log-Mel descriptors as the principal contributors.

Unlike cadence, GCT cannot be reliably characterized through acoustic periodicity alone.

### Grouped Permutation Importance

![Grouped permutation importance](results/explainability/figures/04_grouped_permutation_importance.png)

Explainability results describe predictive associations and model dependencies rather than causal biomechanical mechanisms.

---

## Repository Structure

```text
AudioRunningMetrics/
|
|-- data/
|   `-- processed/
|       |-- features/
|       `-- splits/
|
|-- licenses/
|   `-- SoundTrackDB-LICENSE.txt
|
|-- notebooks/
|   |-- 01_dataset_exploration.ipynb
|   |-- 02_feature_extraction.ipynb
|   |-- 03_feature_analysis.ipynb
|   |-- 04_supervised_regression.ipynb
|   |-- 05_held_out_evaluation.ipynb
|   `-- 06_explainability.ipynb
|
|-- results/
|   |-- eda/
|   |-- features/
|   |-- feature_analysis/
|   |-- supervised_regression/
|   |-- held_out_evaluation/
|   `-- explainability/
|
|-- report/
|   `-- AudioRunningMetrics.pdf
|
|-- .gitignore
|-- .python-version
|-- requirements.txt
`-- README.md
```

The results directory contains exported experimental tables, figures, predictions, model artifacts, and reproducibility information.

Large raw data files and the complete extracted feature matrix are excluded from version control.

## Notebook Overview

| Notebook | Description |
|---|---|
| 01 - Dataset Exploration | Dataset structure, annotation quality, audio analysis, and synchronization investigation |
| 02 - Feature Extraction | Audio preprocessing, window segmentation, acoustic descriptors, and target construction |
| 03 - Feature Analysis | Subject partitioning, correlation analysis, PCA, and K-means clustering |
| 04 - Supervised Regression | Baselines, model comparison, ablation studies, hyperparameter selection, and ensemble development |
| 05 - Held-Out Evaluation | Final model fitting, independent evaluation, bootstrap uncertainty, and error analysis |
| 06 - Explainability | Global and local model interpretation, grouped importance, SHAP, and failure analysis |

The original notebook outputs are preserved to document the experimental results.

---

## Installation

### Requirements

- Python 3.12.
- FFmpeg.
- Git.
- Jupyter Notebook or Visual Studio Code with Jupyter support.

The original experiments were conducted on macOS using Apple Silicon.

### Clone the Repository

```bash
git clone https://github.com/LucaPonzini/AudioRunningMetrics.git
cd AudioRunningMetrics
```

### Create a Virtual Environment

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### Install Python Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The requirements file records the original experimental environment.

Compatibility with other operating systems and Python versions has not been independently validated.

### Install FFmpeg

On macOS, using Homebrew:

```bash
brew install ffmpeg
```

Verify the installation:

```bash
ffmpeg -version
```

### Download the Dataset

The original dataset must be obtained separately from its official repository, subject to the applicable access and usage conditions.

```bash
mkdir -p data/raw

git clone https://github.com/Columbia-ICSL/SoundTrackDB.git \
    data/raw/SoundTrackDB

git -C data/raw/SoundTrackDB checkout \
    aac7a16f7122f5d9ca66a9eba276b7b8efd13856
```

Follow the official SoundTrackDB instructions to obtain any additional required recordings and annotations.

### Launch Jupyter

```bash
jupyter notebook
```

Alternatively, open the repository in Visual Studio Code and select the Python interpreter associated with the virtual environment.

---

## Reproducing the Experiments

The notebooks are intended to be executed in numerical order:

1. Dataset Exploration.
2. Feature Extraction.
3. Feature Analysis.
4. Supervised Regression.
5. Held-Out Evaluation.
6. Explainability.

Before execution, verify that:

- The original dataset is available in the expected directory.
- Notebook project paths correspond to the local installation.
- The required Python dependencies are installed.
- FFmpeg is available.
- Sufficient disk space and computational resources are available.

The complete acoustic feature matrix must be regenerated through Notebook 02 or restored from an authorized local copy.

The subject assignments and experimental configuration are preserved to maintain consistency with the reported evaluation protocol.

Random seeds, configuration files, artifact inventories, and integrity checks are used to support reproducibility.

The archived experimental artifacts may contain fingerprints associated with the original execution environment. Regenerating upstream artifacts may require rebuilding dependent results and manifests consistently.

Integrity checks should not be bypassed to force compatibility between different experimental runs.

A complete end-to-end reproduction from a clean clone has not been independently validated.

---

## Main Findings

- Cadence can be estimated accurately from periodic acoustic patterns.
- Rhythmic modulation and autocorrelation provide highly informative cadence descriptors.
- Ground contact time estimation is substantially more challenging.
- GCT prediction benefits from complementary spectral, cepstral, temporal, and Log-Mel information.
- The GCT ensemble provides a modest improvement over the cadence-only baseline, with considerable statistical uncertainty.
- Subject-independent evaluation reveals variability in predictive performance across runners.
- Explainability analysis helps characterize model dependencies and identify shared prediction failures.

## Limitations

- Ground contact time is inferred indirectly from acoustic observations.
- Acoustic impact duration is not equivalent to physical foot-ground contact duration.
- Recording conditions, treadmill characteristics, footwear, and background noise may influence acoustic descriptors.
- Reference annotations may contain measurement and synchronization errors.
- The independent evaluation includes only 12 held-out participants.
- Bootstrap confidence intervals are conditional on the fitted models and do not capture training-set variability.
- Correlated acoustic descriptors complicate individual feature attribution.
- The grouped Shapley analysis depends on a limited empirical background sample.
- Generalization to outdoor running and other recording environments has not been established.

## Future Work

Potential extensions include:

- Improved audio-reference synchronization.
- Alternative acoustic and time-frequency representations.
- Learned audio embeddings.
- Improved estimation of impact-related characteristics.
- Evaluation across additional participants and recording environments.
- Investigation of outdoor running applications.
- Real-time audio-based running metric estimation.

---

## Dataset Attribution

This project uses SoundTrackDB, introduced in:

J. Nie, Y. Fan, Z. Xuan, M. Zhao, R. Wan, M. Preindl, and X. Jiang.

"SoundTrack: A Contactless Mobile Solution for Real-time Running Metric Estimation for Treadmill Running in the Wild."

Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies, vol. 9, no. 2, Article 42, 2025.

- DOI: https://doi.org/10.1145/3729486
- Official repository: https://github.com/Columbia-ICSL/SoundTrackDB

The original SoundTrackDB software license is retained in the `licenses/` directory.

Dataset access, use, and redistribution remain subject to the conditions established by the original authors.

The complete scientific bibliography is available in the accompanying report.

---

## Author

**Luca Ponzini**

MSc Computer Science

Università degli Studi di Milano

Academic research project developed for the Audio Pattern Recognition course, academic year 2026/2027.
