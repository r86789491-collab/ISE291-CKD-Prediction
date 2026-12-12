# Chronic Kidney Disease Prediction Using Machine Learning

ISE 291 — Introduction to Data Science | Term 261 (Fall 2026)

## Project Overview
This team project explores clinical indicators associated with chronic kidney disease (CKD) and compares supervised binary classification models for predicting CKD status.

## Dataset
400 patient records, 24 clinical predictors, one identifier and one target variable. Source: [UCI Chronic Kidney Disease dataset](https://doi.org/10.24432/C5G020); [Kaggle CSV distribution](https://www.kaggle.com/datasets/mansoordaku/ckdisease).

## Methodology
- Data quality assessment and inconsistency correction
- Selective treatment of suspicious measurements
- 80/20 train-test split
- Training-based median/mode imputation and binary encoding
- Exploratory data analysis (EDA)
- Decision Tree and Random Forest training, validation and evaluation

## Results
| Model | Validation accuracy | Test accuracy |
|---|---:|---:|
| Decision Tree | 98.44% | 98.75% |
| Random Forest | 100% | 100% |

Random Forest correctly classified all 80 test records. Decision Tree correctly classified 79 of 80. These results are limited to this dataset and split; independent validation is needed. This educational project is not a clinical diagnostic tool.

## Tools
Python, Jupyter Notebook, pandas, NumPy, Matplotlib, seaborn and scikit-learn.

## How to Run
1. Place `kidney_disease.csv` in the same directory as `CKD_Prediction.ipynb`.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`.
3. Open the notebook in Jupyter and run the cells in order.

## Team Contributions
- Rahaf: problem statement, missing-value analysis and imputation, train/test split, Decision Tree, and project summary.
- Retal: objectives, inconsistency detection and correction, Random Forest, and conclusion.
- Ayah: dataset description, outlier analysis and treatment, model comparison, and future recommendations.

See the notebook for the complete contribution table and references.
