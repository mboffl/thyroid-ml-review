Thyroid ML Review — Baseline Experiment

This repository contains the reproducible baseline experiment presented in the conference paper:

“Machine Learning Techniques for Thyroid Disorder Classification: A Detailed Experimental Review of Algorithms, Datasets, and Performance Metrics”

The experiment implements a standardized preprocessing pipeline and evaluates an XGBoost classifier under controlled cross-validation for thyroid disorder classification.

Experimental Setup

Model: XGBoost (CPU-only)

Oversampling: SMOTE (applied within training folds)

Validation: 3-fold Stratified Cross-Validation

Random Seed: 42

Framework: scikit-learn + imbalanced-learn

Hardware: CPU-only implementation (no GPU acceleration)

Final Performance Metrics

Mean Accuracy: 98.61%

Std Deviation (Accuracy): 0.00166

Mean Macro-F1: 0.690

Std Deviation (Macro-F1): 0.010

Macro-Average AUC: 0.99

These results demonstrate strong overall predictive capability while highlighting minority-class sensitivity limitations due to severe dataset imbalance.

Repository Contents
Mini Experiment.ipynb

Complete end-to-end pipeline:

Data cleaning and preprocessing

Rare-class merging (<10 samples)

Label encoding

SMOTE balancing

XGBoost training

3-fold stratified CV

Confusion matrix

Macro-average ROC curve

Feature importance visualization

cpu_experiment_results_v3.csv

Fold-wise accuracy results and summary statistics.

How to Reproduce
1. Install dependencies

pip install xgboost imbalanced-learn scikit-learn pandas numpy matplotlib seaborn

2. Download Dataset

Public thyroid dataset (UCI ALLREP):

https://archive.ics.uci.edu/ml/datasets/thyroid+disease

Place the cleaned dataset file:

thyroid_cleaned.csv

in the project directory.

3. Run Notebook

Open:

Mini Experiment.ipynb

Run all cells to reproduce results.

Reproducibility Notes

All experiments use random_state = 42

SMOTE is applied only to training folds

Evaluation metrics are computed on untouched validation folds

Macro-F1 is reported to account for class imbalance

Citation

If you use this repository for academic purposes, please cite the associated conference publication.

License

This repository is provided for academic and research use.
