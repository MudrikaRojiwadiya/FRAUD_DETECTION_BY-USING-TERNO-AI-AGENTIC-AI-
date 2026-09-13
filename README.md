# Credit Card Fraud Detection Using TERNO AI

## Project Overview

This project focuses on **Credit Card Fraud Detection and Risk Classification using TERNO AI** and machine learning.

The project uses the **Kaggle Credit Card Fraud Detection Dataset** and applies data preprocessing, Exploratory Data Analysis (EDA), class imbalance handling, machine learning model training, Stratified K-Fold Cross Validation, ROC-AUC analysis, threshold optimization, and model evaluation.

The primary objective is to identify fraudulent credit card transactions while maintaining a balance between fraud detection and false positive predictions.

---

## Objectives

- Detect fraudulent credit card transactions
- Analyze highly imbalanced transaction data
- Perform data preprocessing and exploratory data analysis
- Compare multiple machine learning classification models
- Apply class balancing techniques
- Use Stratified 3-Fold Cross Validation
- Evaluate models using Precision, Recall, F1-Score, and ROC-AUC
- Optimize the classification threshold
- Analyze feature importance using XGBoost

---

## Tools & Technologies

- **TERNO AI**
- **Python**
- **Machine Learning**
- **XGBoost**
- **Random Forest**
- **Decision Tree**
- **Logistic Regression**
- **K-Fold Cross Validation**
- **ROC-AUC Analysis**
- **Exploratory Data Analysis (EDA)**

---

## Dataset

The project uses the **Credit Card Fraud Detection Dataset** from Kaggle.

### Dataset Statistics

- **Total Transactions:** 284,807
- **Fraudulent Transactions:** 492
- **Legitimate Transactions:** 284,315
- **Fraud Percentage:** 0.172%
- **Number of Features:** 30

The dataset contains anonymized PCA-transformed features **V1–V28**, along with:

- `Time` – Time elapsed between transactions
- `Amount` – Transaction amount
- `Class` – Target variable

### Target Variable

```text
Class = 0 → Legitimate Transaction
Class = 1 → Fraudulent Transaction
