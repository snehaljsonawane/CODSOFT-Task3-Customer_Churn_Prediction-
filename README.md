# CODSOFT-Task3-Customer_Churn_Prediction-
CodSoft Machine Learning Internship — Task 3: Customer Churn Prediction using Logistic Regression and Random Forest. Predicts whether a customer will leave a service based on demographic and usage data.
# Task 3 - Customer Churn Prediction 📉

This repository contains **Task 3** of my Machine Learning Internship at CodSoft.  
The project builds a model to predict **customer churn** (whether a customer will leave a service).

---

## 📌 Problem Statement
Create a machine learning model that predicts customer churn using demographic and usage data.

---

## 🛠 Approach
- Load dataset (`churn.csv`) containing customer details and churn labels.
- Preprocess categorical features (e.g., gender, contract type).
- Train models (**Logistic Regression** and **Random Forest**) to compare performance.
- Evaluate the models using precision, recall, F1-score, and confusion matrix.

---

## 📂 Files
- `churn_prediction.py` → Python script with the ML pipeline.
- `churn.csv` → Dataset containing customer details and churn labels.

---

## 🚀 How to Run
Navigate to the folder and run:
```bash
python churn_prediction.py

---
##sample output

Classification Report:
              precision    recall  f1-score   support

           0       0.85      0.90      0.87      1000
           1       0.78      0.70      0.74       400

    accuracy                           0.83      1400
   macro avg       0.81      0.80      0.81      1400
weighted avg       0.83      0.83      0.83      1400

Confusion Matrix:
[[900 100]
 [120 280]]
