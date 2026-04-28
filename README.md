# 🧠 Customer Credit Risk Analysis & Preprocessing Pipeline

## 📌 Project Overview
This project focuses on building a complete data preprocessing pipeline for a Customer Credit Risk dataset. The goal is to clean, transform, and prepare data for machine learning models to predict loan default risk.

---

## 🎯 Objectives
- Handle missing values using multiple techniques  
- Detect and treat outliers  
- Encode categorical variables  
- Scale numerical features  
- Perform feature engineering  
- Prepare a final ML-ready dataset  

---

## 📂 Dataset Description

| Feature | Description |
|--------|------------|
| customer_id | Unique customer ID |
| age | Age of customer |
| gender | Male / Female / Other |
| region | Customer region |
| education_level | Education qualification |
| employment_type | Job type |
| annual_income | Yearly income |
| loan_amount | Loan taken |
| loan_purpose | Purpose of loan |
| credit_score | Creditworthiness score |
| repayment_history | Past repayment behavior |
| transaction_count | Number of transactions |
| spending_ratio | Spending vs income ratio |
| join_date | Account creation date |
| default_flag | Target (0 = No Default, 1 = Default) |

---

## ⚙️ Project Pipeline

### 🔹 Part A & B: Problem Framing & Data Collection
- Defined problem as classification task  
- Generated synthetic dataset with realistic characteristics  

---

### 🔹 Part C: Data Understanding & Cleaning
- Used `info()` and `describe()` for exploration  
- Identified missing values  
- Applied:
  - Median imputation (numerical features)  
  - Mode imputation (categorical features)  
- Generated data profiling report  

---

### 🔹 Part D: Outlier Handling
Methods used:
- Z-score  
- IQR  
- Percentile filtering  
- Winsorization (final choice)  

Winsorization was selected to preserve data while reducing the impact of extreme values.

---

### 🔹 Part E: Feature Engineering

#### Date Features
- Extracted year, month, day, weekday from join_date  

#### Encoding
- Ordinal Encoding → education_level  
- Label Encoding → gender  
- One-Hot Encoding → region, loan_purpose  

#### Numerical Transformations
- Binning (income categories)  
- Quantile binning  
- K-Means clustering (transaction behavior)  
- Binarization (credit score threshold)  

---

### 🔹 Part F: Feature Scaling
Applied:
- StandardScaler  
- MinMaxScaler  
- MaxAbsScaler  
- RobustScaler (final choice)  

RobustScaler was chosen due to the presence of outliers.

---

### 🔹 Part G: Feature Construction & Transformation

#### New Features Created
- Debt-to-Income Ratio  
- Income per Transaction  
- Risk Score  

#### Transformations
- Log transformation  
- Square root transformation  
- Reciprocal transformation  
- Yeo-Johnson Power Transformation  

---

### 🔹 Part H: Final Dataset
The final dataset includes:
- Cleaned data  
- Imputed missing values  
- Treated outliers  
- Encoded categorical variables  
- Scaled numerical features  
- Engineered features  

---

## 🛠️ Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Seaborn  
- Matplotlib  

---

## 📊 Key Learnings
- Importance of handling missing data properly  
- Impact of outliers on model performance  
- Feature engineering improves predictive power  
- Scaling is essential for machine learning algorithms  

---

## 🚀 Future Work
- Apply Machine Learning models:
  - Logistic Regression  
  - Random Forest  
  - XGBoost  

- Model evaluation using:
  - Accuracy  
  - Precision / Recall  
  - ROC-AUC  

---

## 📌 Conclusion
This project demonstrates a complete end-to-end data preprocessing workflow. Advanced techniques such as KNN/MICE imputation, Winsorization, and Power Transformations were applied to prepare a robust dataset suitable for machine learning models.

---

## 👨‍💻 Author
Meet Golakiya

---

## ⭐ If you like this project
Give it a star on GitHub ⭐
