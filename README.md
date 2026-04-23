🏦 Credit Risk Analysis
Understanding What Makes Approved Loans Succeed or Fail

Florida International University · CAP 5610 · Dr. Adigun
Author: Marco Di Matteo


📌 Project Overview
19% of approved loans still default. This project asks: why?
Using 2.26 million real Lending Club loans (2007–2018), this study builds a machine learning model to identify high-risk borrowers before default occurs — and uncovers the financial factors that drive failure.

🎯 Key Results
MetricValueOverall Accuracy64%Weighted F1-Score0.67High Risk Recall55%Low Risk Precision86%Defaulters Identified147,657 vs 51,008 baseline

The model identifies 3x more defaulters than random screening (+96,649 additional catches)


🗂️ Repository Structure
credit-risk-analysis/
│
├── eda.ipynb                  # Exploratory Data Analysis & Feature Engineering
├── modeling.ipynb             # Random Forest Classifier + Feature Importance
├── logistic_regression.ipynb  # Binary Logistic Regression + Statistical Inference
└── README.md

📊 Risk Tier Definition
Tier% of DataLoan Status🟢 Low Risk78% (1.07M)Fully Paid🟡 Medium Risk2.5% (34K)Late 16–120 days, Grace Period🔴 High Risk19% (268K)Charged Off, Default

🔧 Methodology

Algorithm: Random Forest Classifier (100 trees, balanced class weights)
Train/Test Split: 80/20 stratified
Missing Values: Median imputation
Class Imbalance: Addressed via balanced class weights
Feature Engineering: 2 custom ratios created:

income_to_loan = annual income ÷ loan amount
payment_to_income = monthly installment ÷ (income/12)




🔑 Top Predictors of Default
RankFeatureImportance1term_60months0.05152income_to_loan0.04923initial_list_status_w0.04704dti_x_loan0.04475payment_to_income0.0441

💡 Key Findings

Loan term is the strongest single predictor — 60-month loans carry ~2x the default rate of 36-month loans
High income doesn't guarantee repayment — defaulters and non-defaulters have heavily overlapping income distributions
Risk lives in variable relationships — engineered ratios outperform raw features
Default has no single profile — risk is distributed across all income levels and demographics


📦 Dataset

Source: Lending Club Loan Dataset — Kaggle
Period: 2007–2018
Raw Size: 2.26M records, 151 features
After Cleaning: 1.38M records, 40 features
Excluded: Lending Club internal risk scores (grade, sub_grade, int_rate) to prevent data leakage


🛠️ Libraries Used
pythonpandas · numpy · scikit-learn · matplotlib · seaborn · shap · statsmodels

