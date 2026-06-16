# Telco Customer Churn Prediction

## Project Overview
This project predicts telecom customer churn using supervised machine learning and provides business recommendations for customer retention.

## Business Problem
Customer churn reduces recurring revenue and increases acquisition costs. The goal is to identify high-risk customers early and support targeted retention strategies.

## Dataset
Telco customer churn dataset containing customer demographics, services, billing information, satisfaction scores, and churn labels.

## Methods
- Data cleaning and leakage removal
- Train/test split with stratification
- Preprocessing using Scikit-learn Pipeline and ColumnTransformer
- Models: Logistic Regression, Random Forest, XGBoost
- Hyperparameter tuning using RandomizedSearchCV
- Model explainability using SHAP and permutation importance

## Results
Best model: Tuned XGBoost  
F1-score: 0.928  
ROC-AUC: 0.993  
Accuracy: 96.3%  
Precision: 96.3%  
Recall: 89.6%

## Key Insights
- Month-to-month contracts increase churn risk
- Short-tenure customers are more likely to churn
- High monthly charges are linked with churn risk
- Low satisfaction score is a major churn indicator

## Business Recommendations
- Target month-to-month customers with contract conversion offers
- Improve onboarding for customers in the first 90 days
- Offer price-value bundles to high monthly charge customers
- Prioritise service recovery for low satisfaction customers
