# Customer-Churn-Prediction-Analysis

**Project Overview**

--Customer churn is a critical business problem where customers stop using a company’s service.

--This project focuses on predicting customer churn and identifying key drivers behind customer attrition using machine learning techniques.

--The goal is not only to build predictive models but also to extract actionable business insights that help reduce churn.

# Dataset

**Type:** Telecom Customer Churn Dataset

**Target Variable:** Churn (Yes / No)

**Features:**
--Demographics (gender, dependents, partner)

--Services (internet, phone, tech support, security)

--Contract & billing details

--Payment methods

--Tech Stack & Tools

**Language:** Python

**Libraries:** Pandas, NumPyMatplotlib, SeabornScikit-learn

**Imbalanced-learn:** SMOTE

**Hyperparameter Tuning(Gird SearchCV)**

**Project Workflow**
**1️ .Data Understanding & Cleaning**
Checked missing values and data types
Converted categorical variables
Binary encoding for Yes/No columns
One-Hot Encoding for multi-category features

**2️ .Exploratory Data Analysis (EDA)**
Churn distribution analysis
Feature-wise churn rate analysis
Visualization of churn trends across:
Contract types
Support services
Payment methods

**3 .Feature Engineering**
Encoding categorical variables(One -Hot Encoder)
Dropping irrelevant or redundant columns
Feature scaling (Standard Scaler)

**4 .Handling Imbalanced Data**
Churn data was imbalanced
Applied SMOTE to balance classes
Evaluated models before and after balancing

**5️ .Model Building**
Models trained and compared:
Logistic Regression
Random Forest Classification
XGBoost Classification

**6 .Model Evaluation Metrics**
Used business-relevant metrics:
Recall
Precision
F1-Score
ROC-AUC Score
 -Accuracy was not relied upon due to class imbalance.

**7 . Model Comparison**
Compared multiple models using:
ROC-AUC curves
Metric comparison tables
Selected best model based on Recall & ROC-AUC

**8 .Key Insights (Top Churn Drivers)**
Based on EDA and model interpretation, the top churn-prone factors are:
**1--Contract Type**
Month-to-month customers have the highest churn rate
Long-term contracts significantly reduce churn
**2️-- Tech Support / Online Security**
Customers without support services churn more frequently
**3️-- Payment Method**
Electronic check users show higher churn compared to auto-payment users

**9 .Business Recommendations**
**1-- Contract Optimization**
Encourage customers to move from month-to-month to long-term contracts
Provide discounts or loyalty benefits
**2-- Improve Support Services**
Bundle tech support and security services
Offer free trials or discounted add-ons

**10 .Results Summary**
Best Model: XGBoost Classification
Improved Recall after SMOTE
ROC-AUC score showed strong churn prediction capability

 **Conclusion**

Customer churn is driven more by service experience and customer commitment than demographics.
By targeting high-risk customers with strategic offers and better support, businesses can significantly reduce churn.




## Author
**Barkam Umesh**
**Aspiring Data Scientist ** 
- LinkedIn: https://www.linkedin.com/in/umesh-barkam-500377374
 
