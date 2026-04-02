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
- Extensive feature engineering:
  - Title extracted from passenger names (Mr, Mrs, Miss, Master)
  - FamilySize, IsAlone, FamilyGroup
  - Deck extracted from Cabin number
  - WomenChild flag (women and children first policy)
  - Age × Pclass interaction
  - AgeBand, FareBand, Embarked
- Model: XGBoost Classifier
- Evaluation: 5-fold Cross Validation
- Overfitting controlled via max_depth, gamma, min_child_weight

## Results

| Metric | Score |
|---|---|
| Training Accuracy | 87.78% |
| CV Mean Accuracy | 83.84% |
| **Kaggle Score** | **0.760** |

## Business Relevance
Demonstrates end-to-end ML pipeline — from raw data 
to feature engineering to model tuning to submission. 
Shows understanding of when to stop optimising and 
ship a result, a critical skill in real data roles.

## Tools & Skills
Python · Pandas · XGBoost · Scikit-learn · 
Feature Engineering · Cross Validation · Kaggle
