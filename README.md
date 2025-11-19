# Bank CD Subscription Predictor (XGBoost)

**Author**: prakhar

## Overview
This project predicts whether bank clients will subscribe to a Certificate of Deposit (CD) using an XGBoost classifier. The work focuses on handling class imbalance and producing reliable, explainable results for business stakeholders.

## Dataset
- **Source**: [UCI Machine Learning Repository - Bank Marketing Data Set](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing)
- **Local file**: `data/bank.csv`

## Key Steps
1. Data exploration and cleaning to understand distributions and missing values.
2. Feature engineering and encoding categorical variables.
3. Model training using XGBoost with cross-validation.
4. Handling imbalance via class weighting and resampling (e.g., SMOTE).
5. Model evaluation with metrics suited for imbalanced data.

## Technologies
- Python
- XGBoost
- scikit-learn
- pandas, numpy
- matplotlib, seaborn

## How to run
1. Place `data/bank.csv` in the `data/` folder.
2. Open the notebook: `predict_bank_cd_subs_by_xgboost_clf_for_imbalance_dataset.ipynb` and run the cells.

## Evaluation
Evaluate models using:
- Precision-Recall curves
- ROC AUC
- Confusion matrices and class-wise recall/precision

## Notes
- Focus on maximizing recall for the positive (subscriber) class when business sensitivity requires capturing most potential subscribers.
- Use SHAP or feature importance plots from XGBoost for model explainability.

## Links
- [Original Dataset](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing)



