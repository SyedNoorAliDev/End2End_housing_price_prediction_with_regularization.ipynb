🏠 End-to-End Housing Price Prediction with Regularization

This project implements a complete machine learning workflow for predicting housing prices using the California Housing dataset. It focuses on building, evaluating, and improving regression models through regularization, feature engineering, and diagnostic analysis.

---

## 📌 Overview

The notebook walks through an end-to-end regression pipeline, covering:

* Data preprocessing and feature selection
* Baseline Linear Regression modeling
* Polynomial feature expansion
* Regularization using Ridge and Lasso
* Model evaluation using MAE, RMSE, and R²
* Residual diagnostics and assumption checking
* Feature engineering and iterative model improvement

The goal is to understand how different modeling choices impact generalization performance.

---

## ⚙️ Techniques & Concepts Used

* **Linear Regression**
* **Polynomial Regression**
* **Regularization**

  * Ridge (L2)
  * Lasso (L1)
* **Feature Engineering**

  * Custom feature: `rooms_per_person`
* **Model Evaluation**

  * MAE, RMSE, R²
* **Model Diagnostics**

  * Residual plots
  * Q-Q plot
  * Scale-location plot
  * Shapiro-Wilk normality test
* **Learning Curves**
* **Train/Test Splitting Strategies**

---

## 📊 Key Findings

* **Regularization effects differ significantly**:

  * Ridge stabilizes coefficients but offers marginal performance gains
  * Lasso performs implicit feature selection by zeroing weak features

* **Feature engineering had the largest impact**:

  * Introducing `rooms_per_person` significantly improved R² and reduced error

* **Polynomial models overfit quickly**:

  * Higher-degree models showed large train-test gaps and instability

* **Data split influences evaluation**:

  * Changing test size affected performance metrics due to distribution shifts

* **Scaling is critical for regularized models**, but not for plain linear regression

---

## 📁 Project Structure

* `end_to_end_housing_price_prediction_with_regularization.ipynb`

  * All code, experiments, and analysis are contained in this notebook

---

## 🚀 What This Demonstrates

* Understanding of **bias-variance tradeoff**
* Practical use of **Ridge and Lasso regularization**
* Ability to **analyze model assumptions** using diagnostics
* Experience with **feature engineering and iterative improvement**
* Awareness of **data leakage, scaling, and evaluation practices**

---

## 📦 Dataset

* California Housing Dataset (from `sklearn.datasets`)
* Contains socio-economic and housing-related features

---

## 🧠 Next Steps (Potential Improvements)

* Cross-validation with GridSearch for hyperparameter tuning
* ElasticNet (combining L1 + L2 regularization)
* Non-linear models (e.g., Random Forest, Gradient Boosting)
* More advanced feature engineering

---

## 📬 Notes

This project focuses on clarity and correctness of the machine learning workflow rather than building a production-ready system. All experiments are reproducible within the notebook.

---
