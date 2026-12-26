# Task 7 - ZephyrLink Churn Prediction

## Goal
Predict which customers will churn using Logistic Regression.

## Model
- Algorithm: Logistic Regression (with scaling + one-hot encoding)
- Train/Test split: 80/20 stratified
- ChurnReason and CustomerID were NOT used

## Results
- ROC-AUC: 0.76
- Chosen threshold: 0.30
- Precision: 0.51, Recall: 0.54, F1: 0.52

## Files
- 2-model-report-template.docx - Full report
- Untitled1.ipynb - Notebook
- predictions.csv - Risk scores for 1000 test customers
    - High (>=0.50): 57, Medium (0.30-0.50): 216, Low (<0.30): 727 
