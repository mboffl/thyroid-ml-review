# Thyroid ML Review — Baseline Experiment

This repository contains the machine-learning experiment used in the review paper 
“Machine Learning for Thyroid Prediction”.

The experiment includes:
- A reproducible Jupyter Notebook
- XGBoost + SMOTE (CPU-only)
- 3-fold stratified cross validation
- Final accuracy results (CSV)

---

## Files in this Repository

### ✔ Mini Experiment.ipynb  
Contains the full end-to-end pipeline:
- Data preprocessing  
- Class merging (<10 samples)  
- SMOTE  
- XGBoost training  
- 3-fold CV  
- Confusion matrix, ROC, feature importance  

### ✔ cpu_experiment_results_v3.csv  
Fold-wise accuracy and mean accuracy from the experiment.

---

## How to Run

Install Python packages:

pip install xgboost imbalanced-learn scikit-learn pandas numpy matplotlib seaborn

arduino
Copy code

Then open the notebook:

Mini Experiment.ipynb

yaml
Copy code

Run all cells to reproduce the results.

---

## Dataset

This uses the public thyroid dataset from UCI/ALLREP.

Dataset URL:
https://archive.ics.uci.edu/ml/datasets/thyroid+disease

---

## License

You may use and reference this experiment for academic purposes.
