# 🏡 Maestro Project – House Price Prediction (Regression)

This project predicts the **SalePrice** of houses in Ames, Iowa using machine learning regression models. It follows a complete ML pipeline including EDA, preprocessing, model training, evaluation, and prediction on new data.

https://colab.research.google.com/drive/1v0P1NMCVvtcvq9ZuKUL0ATFL6Ub9nM6c?usp=sharing
---

## 🎯 Objective
- Build a regression model to predict house SalePrice.
- Compare Linear Regression and Lasso Regression.
- Prepare a deployable prediction pipeline for new unseen data.

---

## 📂 Dataset Description
Housing dataset from Ames, Iowa containing:
- **Target:** `SalePrice`
- **Features:** LotArea, YearBuilt, OverallQual, OverallCond, GrLivArea, GarageArea, KitchenQual, MiscFeature

---

## 🛠 Actions Performed
### 1. Data Understanding & EDA
- Analyzed SalePrice distribution → found right-skew
- Checked correlations with numerical features
- Identified strongest predictors (OverallQual, GrLivArea)

### 2. Preprocessing
- Filled missing values (MiscFeature → "NA")
- Label Encoding for ordinal features (KitchenQual)
- One-Hot Encoding for categorical features
- StandardScaler applied to numerical variables

### 3. Model Training
- Train-test split (80/20)
- Built:
  - Linear Regression (baseline)
  - Lasso Regression (regularization)
- Selected **Lasso** as final model

### 4. Prediction
- Applied preprocessing pipeline to new sample input
- Generated SalePrice prediction using the Lasso model

---

## ⭐ Model Insights
- **OverallQual** & **GrLivArea** have the highest correlation with SalePrice.
- Lasso reduces feature weight noise → better generalization.
- Final model predicts price reliably when preprocessing is applied consistently.

---

## 📦 Tech Stack
Python • Pandas • NumPy • Scikit-Learn • Matplotlib

---

## 🚀 Output
A ready-to-use regression model capable of predicting new house prices.
