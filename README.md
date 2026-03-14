# Brugada TreeSHAP XAI

Submission-ready repository package for the manuscript:

**TreeSHAP-Based Explainable Machine Learning for Brugada Syndrome Type 1 ECG Pattern Classification: An XGBoost Analysis with Exploratory Cross-Dataset Assessment on the PTB-XL Dataset**

## What is included in this package

This repository is designed for a one-shot GitHub upload and contains:

- the final submission-ready manuscript package
- the graphical abstract
- submission figures and supplementary figures
- manuscript-derived CSV tables
- dataset and model cards
- a reproducibility scaffold for future public code releases

## Key study results

- **HUCA hold-out AUC:** 0.870  
- **HUCA hold-out PR-AUC:** 0.637  
- **Brier score:** 0.162  
- **Optimal threshold:** 0.40  
- **Sensitivity / Specificity:** 85.7% / 84.5%  
- **NPV:** 96.1%  
- **PTB-XL exploratory composite-surrogate AUC:** 0.707  

## Important interpretation note

The PTB-XL analysis in this project should be described as **exploratory cross-dataset assessment under composite surrogate labeling**, not as definitive external clinical validation.

## Repository structure

```text
brugada-treeshap-xai/
├── manuscript/
├── figures/
├── tables/
├── metadata/
├── data/
├── scripts/
└── docs/
```

## Data access

The ECG datasets analyzed in this project are publicly available through the PhysioNet repository and were used in accordance with repository data-use policies.

- HUCA Brugada Syndrome 12-Lead ECG Dataset  
- PTB-XL ECG Dataset  

See `docs/DATA_ACCESS.md` for a clean manuscript-compatible wording.

## Notes on figures

- **Figure 1** is a ranked summary reconstruction based on reported manuscript outputs.  
- **Figure 2** is a directly reproducible summary bar plot based on manuscript-reported mean |SHAP| values.  
- **Supplementary Figures S1–S3** are reported-contribution summary reconstructions and should not be labeled as raw software-exported SHAP waterfall files.

## Recommended GitHub repository settings

- **Repository name:** `brugada-treeshap-xai`
- **Suggested description:** `Submission-ready manuscript, figures, tables, and reproducibility scaffold for TreeSHAP-based Brugada syndrome ECG classification.`

## Suggested next commit after upload

1. Add the final cleaned analysis scripts and notebooks, if they will be made public.  
2. Harmonize README wording with the submitted manuscript.  
3. Add a Zenodo DOI only after the archive resolves publicly and correctly.

## Citation

Use the manuscript citation after journal assignment. A repository citation template is also included in `CITATION.cff`.
