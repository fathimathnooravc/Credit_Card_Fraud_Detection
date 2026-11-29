# 💳 Credit Card Fraud Detection Using Machine Learning

A Machine Learning Classification Project


## 📌 Project Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning classification algorithms. The main objective is to distinguish fraudulent transactions from normal transactions through data analysis and model evaluation.

## 📊 Dataset Information

- Original Records: 284,807
- Total Columns: 31
- Normal Transactions (Before Cleaning): 284,315
- Fraudulent Transactions (Before Cleaning): 492
- Duplicate Records Removed: 1,081
- Final Records: 283,726

Target Column: "Class"

- 0 – Normal Transaction
- 1 – Fraudulent Transaction


## 📂 Dataset Source

The dataset was obtained from Kaggle.

[Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

File used: `creditcard.csv`

## 🛠️ Technologies and Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 🔄 Project Workflow

1. Dataset Loading
2. Data Exploration
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Duplicate Removal
6. Feature Selection
7. Train-Test Split
8. Feature Scaling
9. Model Training
10. Model Evaluation
11. Algorithm Comparison
12. Feature Importance Analysis

## 🤖 Machine Learning Algorithms

1. Logistic Regression
2. Random Forest Classifier

## 📈 Model Performance Comparison

| Evaluation Metric | Logistic Regression | Random Forest |
| --- | --- | --- |
| Precision | 6% | 97% |
| Recall | 87% | 71% |
| F1-Score | 11% | 82% |
| Accuracy | 98% | 99.95% |

## 🔍 Key Findings

- Logistic Regression achieved higher recall for fraudulent transactions.
- Random Forest achieved higher precision and F1-score.
- Random Forest performed better overall in this project.
- Feature importance analysis was used to identify important features.

## 🎯 Conclusion

This project demonstrates the application of Machine Learning classification techniques for credit card fraud detection.

Two algorithms were implemented and evaluated. Random Forest achieved better overall performance, with 97% precision, 71% recall, and an 82% F1-score for fraudulent transactions.

## Author

Fathimath Noora VC

Data Analyst | Machine Learning Enthusiast
