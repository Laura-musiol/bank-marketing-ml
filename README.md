# Bank Marketing Campaign Classification

## 📌 Project Overview
The data concerns a direct marketing campaign conducted by a Portuguese bank. The goal of the classification task is to predict whether a client will subscribe to a term deposit.In the analysis, particular attention is paid to the number of false negative cases in the confusion matrix, which we aim to minimize. This is due to the fact that the bank wants to avoid situations where it refrains from marketing actions toward clients who would, in reality, be interested in subscribing to a deposit.

## 📊 Dataset
- 41,188 records collected between 2008–2010
- 20 input features (socio-economic attributes, financial data, campaign information, macroeconomic indicators)
- Target variable: `y` (subscription yes/no)

## ⚙️ Methods
- Data preprocessing (cleaning, handling missing values, categorical encoding)
- Correlation analysis
- Model training & evaluation using scikit-learn

## 📈 Results
- Applied stratified train-test split to handle class imbalance
- Evaluated multiple classifiers (KNN,logistic regression, SVM), focusing on reducing false negatives
- Achieved solid predictive performance with business-driven evaluation metrics

## 🛠️ Tech Stack
Python, pandas, scikit-learn, matplotlib, seaborn

## 📂 Repository Structure
- `README.md` – project overview
-  bank_marketing_analysis.ipynb - Jupyter Notebook with analysis
-  bank-additional-full.csv - csv file with data 
  

## ✅ Conclusions
- Business-oriented approach: minimizing false negatives is crucial to avoid losing potential customers
- Demonstrated ability to conduct end-to-end ML workflow
