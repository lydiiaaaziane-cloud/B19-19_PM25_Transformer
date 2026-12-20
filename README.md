# PM2.5 Forecasting – Mediterranean Basin

## Project Overview

This project investigates deep learning approaches for daily PM2.5 concentration forecasting in the Mediterranean Basin.

The objective is to use historical air-quality, meteorological, atmospheric, and geographical information to predict next-day PM2.5 concentrations.

The implemented experiments focus on three approaches:

- **Temporal Transformer:** learns temporal patterns from historical environmental sequences.
- **Spatial Transformer:** investigates generalization across monitoring stations.
- **Random K-Fold MLP:** provides a diagnostic neural-network reference.

The project also includes exploratory data analysis, preprocessing, cross-validation, feature importance analysis, model comparison, and a geographical coordinate ablation study.

## Dataset

The final cleaned modelling dataset contains:

| Property | Value |
|---|---:|
| Observations | 40,393 |
| Monitoring stations | 80 |
| Variables | 17 |
| Start date | 2016-11-25 |
| End date | 2026-04-06 |
| Target | PM2.5 |
| Target unit | µg/m³ |

The target variable was filtered to retain values strictly greater than 0 and strictly lower than 500 µg/m³.

### Main Features

- Meteorological: temperature, pressure, wind components.
- Atmospheric: NO2, CO, O3, and AOD.
- Geographical: latitude and longitude.
- Target: PM2.5 concentration.

The dataset file is expected in the `data/` directory.

## Repository Structure

```text
B19-19_PM25_Transformer/
│
├── data/
│   └── shared_cleaned_dataset.csv
│
├── folds/
│   └── Cross-validation fold definitions
│
├── notebooks/
│   ├── 01_dataset_audit.ipynb
│   ├── 02_transformer_pipeline.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_evaluation.ipynb
│
├── src/
│   └── Source code modules
│
├── models/
│   └── Saved model checkpoints (.pth)
│
├── results/
│   └── Experimental results and evaluation CSV files
│
├── figures/
│   └── Generated plots and visualizations
│
├── reports/
│   └── Project report
│
├── requirements.txt
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone <REPOSITORY_URL>
cd B19-19_PM25_Transformer
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The project uses Python and the following main libraries:

- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter

If the requirements file is not yet populated, install the dependencies manually:

```bash
pip install torch numpy pandas scikit-learn matplotlib seaborn jupyter ipykernel
```

## Experimental Workflow

The notebooks are organized in the following order.

### Notebook 01 – Dataset Audit

`notebooks/01_dataset_audit.ipynb`

This notebook performs initial data inspection and quality analysis, including:

- Dataset structure and descriptive statistics.
- Missing-value analysis.
- Target distribution.
- Duplicate detection.
- Initial exploratory analysis.

### Notebook 02 – Transformer Pipeline

`notebooks/02_transformer_pipeline.ipynb`

This notebook contains the main preprocessing and sequence-construction pipeline.

It covers:

- Feature and target preparation.
- Missing-value imputation.
- Feature scaling.
- Historical sequence construction.
- Temporal and spatial data preparation.
- Cross-validation preparation.

### Notebook 03 – Model Training

`notebooks/03_model_training.ipynb`

This notebook organizes model training experiments and saved checkpoints.

It includes:

- Temporal Transformer training.
- Spatial Transformer training.
- Random K-Fold MLP experiments.
- Coordinate ablation experiments.
- Training summaries and model complexity analysis.

### Notebook 04 – Evaluation

`notebooks/04_evaluation.ipynb`

This notebook analyzes experimental results through:

- RMSE, MAE, R², and MAPE.
- Cross-validation comparisons.
- Confidence intervals.
- Feature importance.
- Coordinate ablation analysis.
- Error analysis and visualizations.

## Preprocessing Strategy

The preprocessing pipeline follows these principles:

1. Invalid PM2.5 target values are removed.
2. Missing atmospheric measurements are handled using training-fold median imputation.
3. Missingness indicators are included for NO2, CO, and O3.
4. Standardization is fitted using training data only.
5. Temporal sequences are constructed from seven consecutive daily observations belonging to the same station.
6. The prediction target corresponds to the following day.
7. Target-derived lag features are excluded.

These steps aim to reduce information leakage during model evaluation.

## Validation Protocols

Three validation approaches are investigated.

| Protocol | Model | Purpose |
|---|---|---|
| Temporal Cross-Validation | Temporal Transformer | Evaluate temporal forecasting performance |
| Spatial Cross-Validation | Spatial Transformer | Investigate generalization across stations |
| Random K-Fold | MLP | Provide a diagnostic reference |

Each protocol uses five folds.

The random K-Fold experiment does not preserve chronological or station-based separation and should therefore not be interpreted as a realistic future forecasting evaluation.

## Evaluation Metrics

The following metrics are reported:

- **RMSE:** Primary evaluation metric, penalizing large prediction errors.
- **MAE:** Average absolute prediction error.
- **R²:** Coefficient of determination.
- **MAPE:** Percentage-based error metric, interpreted cautiously because target values can be close to zero.

## Main Experimental Results

Mean validation performance across five folds:

| Model / Protocol | RMSE | MAE | R² |
|---|---:|---:|---:|
| Temporal Transformer | 9.0206 | 4.4069 | 0.0182 |
| Spatial Transformer | **8.5442** | **4.2326** | 0.1090 |
| Random K-Fold MLP | 9.8077 | 4.5500 | 0.0797 |

The Spatial Transformer achieved the lowest mean RMSE and MAE among the implemented experiments.

However, the validation protocols differ, so the results should be interpreted as protocol-specific estimates rather than a fully controlled comparison of model architectures.

## Saved Outputs

The repository contains:

- Trained model checkpoints in `models/`.
- Cross-validation and evaluation results in `results/`.
- Generated figures in `figures/`.
- Experimental notebooks in `notebooks/`.

The model checkpoints use the `.pth` format.

## Current Limitations

The current implementation represents an experimental subset of the broader project objectives.

The following extensions remain relevant:

- Evaluation of additional traditional machine learning and deep learning models.
- Systematic hyperparameter optimization.
- Learning-curve analysis.
- Additional feature-group ablation experiments.
- More extensive feature-ranking stability analysis.
- Independent evaluation on the 2025–2026 test partition.
- Inference-time benchmarking.

The independent test partition has not been included in the validation results reported here.

## Reproducibility

For reproducibility:

- Use the provided cleaned dataset and fold definitions.
- Follow the notebook execution order.
- Preserve the training-only preprocessing strategy.
- Keep the independent test partition separate from model development.
- Use the saved hyperparameter configurations and model checkpoints when reproducing the reported experiments.

## Technologies

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Authors

**Group 19 – Master 1 Data Science**

Academic Year: 2026–2027

**Project:** PM2.5 Forecasting – Mediterranean Basin
