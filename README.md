# Urban Sentinel Signals for Extreme Electricity Demand Forecasting: Evidence from Portugal's Power System

**Author:** Ricardo Pereira  
**Degree:** MSc Data Science and Advanced Analytics  
**Institution:** NOVA Information Management School, Universidade Nova de Lisboa  
**Supervisor:** Prof. Fátima Trindade Neves  
**Year:** 2026

---

## Research Question

1. To what extent can machine learning models predict extreme electricity demand ramp events and their magnitude in Portugal?
2. Can Lisbon's substation-level load and meteorological signals act as a sentinel, improving predictive performance relative to a national baseline?

## Objectives

1. Develop and evaluate a two-stage machine learning pipeline for ramp event classification and signed ramp magnitude regression applied to the Portuguese national grid
2. Assess whether augmenting the national feature space with Lisbon substation load statistics and local weather variables yields measurable improvements in predictive performance
3. Apply explainability methods (SHAP) to identify the most influential features driving model predictions at both spatial scales

---

## Data

Most raw data files are included in `01_DATA_RAW/`. The exception is the Lisbon substation file, which exceeds GitHub's 100MB limit and must be downloaded manually:

| File | Source | Instructions |
|------|--------|--------------|
| `diagrama_carga_subestacao_11_a_12.csv` | [E-Redes Open Data Portal](https://e-redes.opendatasoft.com/explore/?exclude.keyword=internal&sort=modified) | Search for "diagrama de carga subestação", download the file for districts 11 and 12, and place it in `01_DATA_RAW/` |

All other sources:

| Dataset | Source |
|---------|--------|
| National consumption, production, and injection | [E-Redes Open Data Portal](https://e-redes.opendatasoft.com/explore/?exclude.keyword=internal&sort=modified) |
| Weather variables | [Open-Meteo Historical API](https://open-meteo.com/) |

All sources are publicly available and require no authentication.

---

## Notebooks

| Notebook | Description |
|----------|-------------|
| `01_eda_quality_checks.ipynb` | Loads raw national consumption, production, and grid injection data from E-Redes. Exploratory data analysis. |
| `02_dataset_baseline.ipynb` | Constructs the national baseline dataset. Feature engineering. |
| `03_dataset_enhanced.ipynb` | Constructs the Lisbon-enhanced dataset by merging the baseline with Lisbon substation load and weather datasets. Requires `diagrama_carga_subestacao_11_a_12.csv`. |
| `04_modelling_baseline.ipynb` | Full modelling pipeline on the national baseline dataset. Covers feature selection, Stage 1 classification and Stage 2 regression with Optuna HPO, evaluation metrics, and SHAP explainability. |
| `05_modelling_enhanced.ipynb` | Full modelling pipeline on the Lisbon-enhanced dataset. Mirrors notebook `04`. |
| `summary_statistics_corr_matrix.ipynb` | Summary statistics and correlation matrices for both datasets. |

Run notebooks sequentially: `01 → 02 → 03 → 04 → 05`

> Notebooks `04` and `05` can be run directly using the processed files in `02_DATA_PROCESSED/`, without needing to run `01–03` first.

---

## How to Install and Run

See [Install_and_Run.md](Install_and_Run.md)

---

## Repository Structure

```
Demand-Ramp-Forecasting-Lisbon/
├── README.md
├── Install_and_Run.md
├── requirements.txt
├── .gitignore
├── 01_DATA_RAW/                          ← diagrama_carga_subestacao_11_a_12.csv not included (see Data section)
├── 02_DATA_PROCESSED/
├── 03_NOTEBOOKS/
│   ├── 01_eda_quality_checks.ipynb
│   ├── 02_dataset_baseline.ipynb
│   ├── 03_dataset_enhanced.ipynb
│   ├── 04_modelling_baseline.ipynb
│   ├── 05_modelling_enhanced.ipynb
│   └── summary_statistics_corr_matrix.ipynb
├── 04_OUTPUTS/
└── 05_MODELS/                            ← serialised .joblib files (not tracked by git)
    ├── Baseline/
    └── Enhanced/
```
