# Kaggle Titanic — Survival Prediction

## Problem
Predict which passengers survived the Titanic disaster 
based on features like age, sex, class, and family size.
Classic binary classification competition on Kaggle.

## Data
- Source: [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic)
- 891 training samples, 418 test samples
- Target: Survived (0 = No, 1 = Yes)

## Method
- Feature engineering:
  - Title extracted from passenger names (Mr, Mrs, Miss, Master, Rare)
  - FamilySize = SibSp + Parch + 1
  - IsAlone flag for solo travellers
  - Age filled by median per Title group
  - AgeBand and FareBand bucketing
  - Embarked port encoding
- Models explored: XGBoost, Random Forest, LightGBM, Gradient Boosting
- Final model: XGBoost Classifier
- Overfitting controlled via max_depth, gamma, min_child_weight
- Evaluation: 5-fold Cross Validation

## Results

| Metric | Score |
|---|---|
| CV Mean Accuracy | 84.07% |
| **Kaggle Leaderboard Score** | **0.760** |

## Business Relevance
Demonstrates a complete ML pipeline from raw data to 
leaderboard submission. Shows practical understanding 
of feature engineering, overfitting control, and model 
evaluation — skills directly transferable to fraud detection, 
risk scoring, and customer churn prediction in finance.

## Tools & Skills
Python · Pandas · XGBoost · LightGBM · Scikit-learn · 
Feature Engineering · Cross Validation · Kaggle
