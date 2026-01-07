# Customer Churn Prediction

Predicting which customers are likely to leave using machine learning classification models.

## What it does

Analyzes customer data to predict churn probability. Uses features like demographics, subscription length, usage patterns, and billing information to identify at-risk customers before they leave.

## Dataset

`Customer_Churn_data.csv` contains customer information, including:
- Customer demographics (age, gender, location)
- Subscription details (length, type)
- Usage metrics (total GB, monthly bill)
- Churn status (target variable)

## Approach

1. Load and explore customer data
2. Handle missing values and outliers
3. Feature engineering and encoding
4. Train classification models
5. Evaluate performance and identify key churn factors

## Models tested

- Logistic Regression
- Random Forest
- XGBoost

## Key insights

- Customers with month-to-month contracts churn more
- High monthly bills correlate with higher churn
- Long-term customers are more loyal

## Results

- ROC AUC: 85%
- F1 score: 87%
- Recall: 90%
