# Credit Card Fraud Detection Using Machine Learning

## Project Overview

This project applies Python and machine learning techniques to identify potentially fraudulent credit card transactions. It explores transaction patterns, develops predictive models, compares their performance, and uses explainable AI to understand the factors influencing fraud predictions.

The project addresses a practical challenge in financial services: detecting a very small number of fraudulent transactions among a much larger volume of legitimate transactions.

## Business Problem

Financial institutions process thousands of transactions, making manual fraud identification difficult and inefficient.

The objective is to develop a machine learning approach that can distinguish suspicious transactions from legitimate ones while minimizing missed fraud cases and unnecessary fraud alerts.

## Dataset

**Source:** European Credit Card Fraud Detection Dataset

- Total transactions: 284,807
- Legitimate transactions: 284,315
- Fraudulent transactions: 492
- Features: 30
- Target variable: `Class`

The dataset contains transaction time, amount, 28 anonymized PCA-transformed variables (V1–V28), and a target variable indicating fraudulent or legitimate transactions.

Dataset download: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

The raw dataset is not included in this repository because of its size. Download it from the source and place `creditcard.csv` inside the `Data` folder.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- Scikit-learn
- XGBoost
- SHAP

## Machine Learning Models

Four algorithms were developed and evaluated:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. XGBoost

Model evaluation considered:

- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision
- Confusion Matrix

Special attention was given to class imbalance because fraudulent transactions represent only approximately 0.17% of the dataset.

## Model Performance

XGBoost emerged as the strongest model based on the validation comparison.

### Final Test Results

| Metric | Result |
|---|---:|
| Precision | 72% |
| Recall | 83% |
| F1-score | 77% |
| ROC-AUC | 97.20% |
| Average Precision | 84.11% |

### Confusion Matrix

| | Predicted Legitimate | Predicted Fraud |
|---|---:|---:|
| Actual Legitimate | 56,833 | 31 |
| Actual Fraud | 17 | 81 |

The model successfully identified 81 out of 98 fraudulent transactions in the final test dataset.

## Explainable AI with SHAP

SHAP (SHapley Additive exPlanations) was used to interpret the XGBoost model.

A SHAP summary plot was generated using a sample of 1,000 test transactions to examine how different features influenced model predictions.

This adds interpretability to the project beyond simply reporting predictive performance.

## Key Findings

- Fraud detection requires special attention to class imbalance.
- XGBoost achieved the highest Average Precision score among the evaluated models.
- The final model detected approximately 83% of fraudulent transactions in the test dataset.
- SHAP provided insight into the contribution of individual features to model predictions.

## Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── Data/
│   └── creditcard.csv
│
├── Notebooks/
│   └── Credit_Card_Fraud_Detection.ipynb
│
├── Visualizations/
│
├── Models/
│
├── Documentation/
│   └── Project_Overview.docx
│
└── README.md
```

The raw dataset is excluded from GitHub due to its size.

## Project Visualizations

The project includes visual outputs to support model evaluation and interpretation:

### Model Performance Comparison
![Model Comparison](Visualizations/model_comparison.png)

### XGBoost Confusion Matrix
![Confusion Matrix](Visualizations/confusion_matrix.png)

### SHAP Feature Importance
![SHAP Summary Plot](Visualizations/shap_summary_plot.png)

## Project Limitations

- Most transaction variables are anonymized.
- The dataset represents a limited historical period from 2013.
- Results on historical data do not guarantee performance on current banking transactions.
- This project is an analytical prototype and not a production-ready fraud detection system.

## Conclusion

This project demonstrates the application of Python, machine learning, and explainable AI to a real-world financial services problem.

It highlights how predictive analytics can support fraud monitoring, transaction risk assessment, and financial crime prevention.

**Author:** Micheal Oyafunsho

**Project Focus:** Finance & Banking Analytics | Machine Learning | Fraud Detection