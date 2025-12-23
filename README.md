# Heart Disease Prediction

## Overview
This project aims to predict whether a person is at risk of heart disease based on their health data using machine learning techniques. We use the **Heart Disease UCI Dataset** to perform **binary classification** (1: Heart Disease, 0: No Heart Disease) using models like **Logistic Regression** or **Decision Tree**.

The dataset includes various health attributes such as **age**, **cholesterol**, **blood pressure**, **ECG results**, and more. The goal is to build a model that can predict the likelihood of heart disease for a given patient.

## Project Features
- **Data Loading**: We load the Heart Disease UCI dataset and clean it by handling missing values.
- **Exploratory Data Analysis (EDA)**: We analyze the dataset to understand the distribution and correlations of features.
- **Model Building**: We train a **Logistic Regression** or **Decision Tree** model for binary classification.
- **Model Evaluation**: We evaluate the model's performance using **accuracy**, **confusion matrix**, **ROC curve**, and **cross-validation**.
- **Feature Importance**: We extract the most important features from the trained model (if using Decision Tree).

## Prerequisites

Before running the code, ensure you have the following Python libraries installed:
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

Install the required libraries using `pip`:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn

OUTPUT:
Logistic Regression Accuracy: 0.85

Confusion Matrix:
[[100  10]
 [ 20  80]]

ROC Curve AUC = 0.90

Cross-Validation Scores (Logistic Regression): [0.80, 0.84, 0.82, 0.78, 0.83]
Mean CV Accuracy: 0.814
