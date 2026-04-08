# Credit Wise Loan System

A machine learning project focused on predicting loan approval using applicant financial and profile data.

## What This Project Demonstrates

This project showcases practical skills in:

- Data loading and dataset inspection with pandas
- Missing value handling with `SimpleImputer`
- Categorical feature encoding using:
  - `LabelEncoder` for ordered/target-like fields
  - `OneHotEncoder` for nominal categories
- Exploratory Data Analysis (EDA) with seaborn/matplotlib:
  - Class balance visualization
  - Histograms for income/credit features
  - Boxplots for outlier and class-wise analysis
  - Correlation heatmap and feature relationship analysis
- Feature scaling using `StandardScaler`
- Train/test splitting using `train_test_split`
- Training and comparing multiple ML models:
  - Logistic Regression
  - K-Nearest Neighbors (KNN)
  - Gaussian Naive Bayes
- Model evaluation with:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Confusion Matrix
- feature engineering by creating polynomial-style features:
  - `DTI_Ratio_sq`
  - `Credit_Score_sq`

## ML Concepts Implemented

- Supervised learning for binary classification
- End-to-end ML workflow (data prep -> modeling -> evaluation)
- Comparing model performance based on business-relevant metrics (precision-focused interpretation)
- Iterative improvement by engineering new features and re-evaluating models

## Tools and Libraries

- Python
- pandas, numpy
- seaborn, matplotlib
- scikit-learn

