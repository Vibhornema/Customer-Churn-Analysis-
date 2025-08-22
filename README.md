# 📊 Customer Churn Analysis - Telecom Domain

## 🔍 Project Overview
This project focuses on analyzing customer churn in the telecom industry.  
The goal was to identify the key factors that influence customer churn and recommend strategies to improve customer retention.

---

## 📂 Dataset
- **Total Records:** ~7,043 customers  
- **Target Variable:** `Churn` (Yes/No)  
- **Features:**  
  - Demographics: Gender, Senior Citizen, Partner, Dependents  
  - Account Info: Tenure, Contract, Payment Method, Charges  
  - Services: Phone, Internet, Online Security, Tech Support, Streaming  

---

## ⚙️ Data Preprocessing
- Cleaned `TotalCharges` (handled blanks → converted to float).  
- Encoded categorical variables.  
- Created grouped summaries (Churn vs Non-Churn).  

---

## 📈 Key Insights
- Senior Citizens churn more: **42%** vs **24%** for Non-Seniors.  
- Customers with tenure < 2 months → **55% churn**; tenure > 2 years → < 15% churn.  
- Month-to-Month contracts → **43% churn**; 2-Year contracts → only **3% churn**.  
- Electronic Check payments → highest churn at **46%**.  
- Customers without Online Security/Tech Support are more likely to churn.  

---

## 💡 Recommendations
- Target senior citizens with personalized offers.  
- Improve onboarding for customers in the first 2 months.  
- Promote long-term contracts with discounts.  
- Reduce reliance on electronic checks, encourage auto-pay options.  
- Bundle Online Security and Tech Support with internet plans.  

---

## ✅ Project Outcome
- Identified top churn drivers: **tenure, contract type, payment method, senior citizen status**.  
- Suggested strategies with potential to reduce churn by **15–20%**.  
- Developed a well-documented Jupyter Notebook with visual insights.  

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  

---
