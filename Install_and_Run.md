# Install and Run

## Requirements

Python 3.10+

## Installation

1. Clone the repository:

```bash
git clone https://github.com/ricnpereira/Demand-Ramp-Forecasting-Lisbon.git
cd Demand-Ramp-Forecasting-Lisbon
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Data

Most raw data files are already included in the `01_DATA_RAW` folder. The exception is the Lisbon substation file, which exceeds GitHub's 100MB file limit and must be downloaded manually:

| File | Source | Instructions |
|------|--------|--------------|
| `diagrama_carga_subestacao_11_a_12.csv` | [E-Redes Open Data Portal](https://e-redes.opendatasoft.com/explore/?exclude.keyword=internal&sort=modified) | Search for "diagrama de carga subestação", download the file for districts 11 and 12, and place it in `01_DATA_RAW/` |

All other data sources:

- National consumption, production, and injection data: [E-Redes Open Data Portal](https://e-redes.opendatasoft.com/explore/?exclude.keyword=internal&sort=modified)
- Weather variables: [Open-Meteo Historical API](https://open-meteo.com/)

Processed feature files (`02_DATA_PROCESSED`) are also included and can be used directly from notebook `04` onwards, skipping notebooks `01–03` if desired.

## Running the Notebooks

Run notebooks sequentially in the following order:

| Step | Notebook | Description |
|------|----------|-------------|
| 1 | `01_eda_quality_checks.ipynb` | Loads raw national consumption, production, and grid injection data from E-Redes. Exploratory data analysis. |
| 2 | `02_dataset_baseline.ipynb` | Constructs the national baseline dataset. Feature engineering. |
| 3 | `03_dataset_enhanced.ipynb` | Constructs the Lisbon-enhanced dataset by merging the baseline with Lisbon substation load and weather datasets. |
| 4 | `summary_statistics_corr_matrix.ipynb` | Summary statistics and correlation matrices for both datasets. |
| 5 | `04_modelling_baseline.ipynb` | Full modelling pipeline on the national baseline dataset. Covers feature selection, Stage 1 classification and Stage 2 regression with Optuna HPO, evaluation metrics, and SHAP explainability. |
| 6 | `05_modelling_enhanced.ipynb` | Full modelling pipeline on the Lisbon-enhanced dataset. Mirrors notebook `04`. |

> **Note:** Notebook `03` requires `diagrama_carga_subestacao_11_a_12.csv` to be present in `01_DATA_RAW/`. Notebooks `04`–`05` can run independently using the processed files in `02_DATA_PROCESSED/`.

You can launch Jupyter with:

```bash
jupyter notebook
```
