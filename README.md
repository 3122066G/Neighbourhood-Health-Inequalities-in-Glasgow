# Neighbourhood Health Inequalities in Glasgow

**An Explainable Machine Learning Analysis of Age-Standardised Poor Self-Rated Health**

MSc Urban Analytics Dissertation  
University of Glasgow, 2026

## Abstract

Glasgow has long experienced pronounced health inequalities, making neighbourhood-level evidence important for local health monitoring and place-based assessment. This study examined neighbourhood-level health inequalities across Glasgow, using age-standardised poor self-rated health as the outcome measure. It aimed to identify the socioeconomic, demographic, environmental and accessibility factors that provided the most stable predictive information and to assess the extent of nonlinearity and interaction in these relationships.

This study used a staged framework combining linear and spatial benchmarks with explainable machine learning under nested spatial cross-validation. The results showed that predictive information was concentrated in the socioeconomic domain. Social renting, income deprivation, no qualifications and no car availability were the most stable predictors. Several core relationships showed reproducible nonlinearities, and interactions were concentrated mainly among socioeconomic factors, although main effects accounted for most of the predictive structure.

Overall, neighbourhood socioeconomic conditions were the dominant predictors of poor self-rated health across Glasgow.

## Repository Contents

The repository contains the notebooks used for data preparation, exploratory analysis, benchmark modelling, explainable machine learning, robustness analysis and figure production:

- `01_data_preparation_and_variable_construction.ipynb`
- `02_exploratory_data_analysis.ipynb`
- `03_linear_benchmark.ipynb`
- `04_spatial_benchmark.ipynb`
- `05_machine_learning_RQ1.ipynb`
- `06_machine_learning_RQ2.ipynb`
- `07_robustness_and_sensitivity.ipynb`
- `08_figures.ipynb`
- `09_supplement.ipynb`

## Keywords

Neighbourhood health inequalities · Self-rated health · Explainable machine learning · Spatial cross-validation · Socioeconomic determinants
