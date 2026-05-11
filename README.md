# ❤️ Heart Attack Risk Prediction: A Machine Learning Approach

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-Classification-F7931E.svg?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458.svg?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

## 📌 Project Overview
Cardiovascular health is a critical area where predictive analytics can save lives. This project analyzes a comprehensive medical dataset containing patient demographics, lifestyle habits, and clinical metrics to predict the likelihood of heart attack risk. 

The primary objective was to build a robust **Binary Classification** model capable of identifying high-risk individuals based on complex, multi-dimensional health data.

## 🎯 Key Objectives
* **Advanced EDA:** Uncover hidden correlations between clinical features like Cholesterol and Triglycerides and their impact on cardiovascular risk.
* **Feature Engineering:** Implement preprocessing pipelines, including standard scaling and categorical encoding, to prepare data for algorithmic processing.
* **Predictive Modeling:** Deploy a Logistic Regression classifier optimized for binary outcomes.
* **Model Evaluation:** Go beyond baseline accuracy by analyzing Precision, Recall, F1-Score, and the Area Under the ROC Curve (AUC).

## 🛠️ Methodology & Technical Execution

### 1. Exploratory Data Analysis (EDA)
The analysis began with a deep dive into the dataset's structure, utilizing `Seaborn` and `Matplotlib` for high-impact visualizations:
* **Correlation Mapping:** Identified the independence of various risk factors to understand the multi-faceted nature of heart disease.
* **Demographic Segmentation:** Analyzed the distribution of risk across age groups and genders.

### 2. Preprocessing & Data Integrity
To ensure model stability, the following steps were taken:
* **Handling Categoricals:** Dynamically isolated and encoded categorical strings to satisfy the requirements of numerical algorithms.
* **Feature Scaling:** Utilized `StandardScaler` to normalize continuous variables, preventing features with larger scales (like Income) from biasing the model.

### 3. Machine Learning Pipeline
* **Algorithm:** Logistic Regression was selected as the foundational classifier due to its interpretability in medical contexts.
* **Optimization:** Addressed convergence and class imbalance through strategic hyperparameter selection and solver optimization.
* **Metrics:** Evaluated the trade-off between sensitivity and specificity using the ROC Curve and AUC score.

## 📊 Results & Performance
The model provides a quantified risk assessment based on the provided clinical features:
* **Accuracy:** Reached a baseline of ~64%, providing a starting point for further ensemble-based optimizations.
* **ROC Curve:** Demonstrated the model's ability to distinguish between high-risk and low-risk patients effectively.

## 💻 Tech Stack
* **Language:** Python 3.x
* **Core Libraries:** Pandas, NumPy, Scikit-Learn
* **Visualization:** Seaborn, Matplotlib
* **Environment:** Jupyter Notebook

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone [https://github.com/yourusername/heart-risk-prediction.git](https://github.com/yourusername/heart-risk-prediction.git)
cd heart-risk-prediction
