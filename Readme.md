# 🏦 Tata iQ – Credit Risk Modeling

## 📚 Table of Contents
- [Brief Summary](#brief-summary)
- [Project Overview](#project-overview)
- [Business Problem Statement](#business-problem-statement)
- [Dataset Description](#dataset-description)
- [Tools and Technologies Used](#tools-and-technologies-used)
- [Methodology](#methodology)
- [Key Insights](#key-insights)
- [Model Output](#model-output)
- [Instructions to Run the Project](#instructions-to-run-the-project)
- [Results and Conclusion](#results-and-conclusion)
- [Author Contact Details](#author-contact-details)

---

## 📌 Brief Summary
This project aims to predict customer delinquency risk using financial and behavioral data. The solution supports Geldium’s collections team in identifying high-risk customers and designing targeted interventions. The project includes EDA, predictive modeling, SHAP-based interpretation, and business storytelling.

---

## 🧾 Project Overview
As part of my internship at Tata iQ, I developed a credit risk prediction pipeline for Geldium, a Tata Capital partner. The project involved:
- Auditing customer-level data
- Identifying key risk indicators
- Building classification models
- Interpreting predictions using SHAP
- Delivering business recommendations and a stakeholder-ready report

---

## ❓ Business Problem Statement
Geldium needed a data-driven way to identify customers at risk of becoming delinquent. The goal was to:
- Predict delinquency using historical data
- Understand key risk drivers
- Segment customers by risk level
- Support the collections team with actionable insights

---

## 📁 Dataset Description
- **File**: `Delinquency_prediction_dataset.csv`
- **Rows**: 500 customers
- **Columns**: 19 features including:
  - Demographics: `Age`, `Employment_Status`, `Location`
  - Financials: `Income`, `Credit_Score`, `Loan_Balance`, `Debt_to_Income_Ratio`, `Credit_Utilization`
  - Behavior: `Missed_Payments`, `Account_Tenure`, `Month_1` to `Month_6`
  - Target: `Delinquent_Account` (0 = No, 1 = Yes)

---

## 🛠️ Tools and Technologies Used
- **Languages**: Python
- **Libraries**: pandas, numpy, scikit-learn, XGBoost, imbalanced-learn, SHAP, matplotlib, seaborn
- **Tools**: Jupyter Notebook, GitHub

---

## 🔍 Methodology
### Task 1: EDA & Risk Profiling
- Audited 30+ variables for missingness, outliers, and inconsistencies
- Identified key risk indicators: low income, low credit score, short tenure, high loan-to-income ratio
- Flagged high-risk segments: self-employed, under 25, single-product holders
- Created shortlist of predictive variables for modeling

### Task 2: Predictive Modeling
- Imputed missing values using median strategy
- Applied SMOTE to balance class distribution
- Trained Logistic Regression, Random Forest, and XGBoost
- Evaluated using precision, recall, F1-score, and ROC-AUC
- Logistic Regression showed modest recall (38%) for minority class

### Task 3: Interpretation & Segmentation
- Used SHAP to explain XGBoost predictions
- Identified top drivers: high utilization, low credit score, short tenure
- Segmented customers into Low, Medium, High risk tiers
- Delivered SMART recommendation for early intervention

### Task 4: Final Report
- Summarized findings in a business report
- Addressed fairness, explainability, and responsible AI practices

### Task 5: Executive Presentation
- Created 8-slide deck for Geldium’s Head of Collections
- Visualized insights, model logic, and strategic next steps

---

## 📌 Key Insights
- **Top predictors**: Credit utilization, credit score, debt-to-income ratio, tenure, missed payments  
- **High-risk segments**: Self-employed, under 25, single-product holders  

---

## 📈 Model Output
| Model               | Accuracy | Recall (Class 1) | ROC-AUC |
|---------------------|----------|------------------|---------|
| Logistic Regression | 47%      | 38%              | 0.4263  |
| Random Forest       | 74%      | 0%               | 0.2842  |
| XGBoost             | 71%      | 0%               | 0.3170  |

---

## ▶️ Instructions to Run the Project
1. Clone the repository  
2. Place the dataset in the `/Dataset/` folder  
3. Open and run notebooks in `/task1/`, `/task2/`, etc.  
4. Ensure required libraries are installed:
   ```bash
   pip install -r requirements.txt

## ✅ Results and Conclusion
- Logistic Regression showed the best recall for delinquent customers  
- SHAP enabled transparent interpretation of predictions  
- Risk segmentation supported targeted collections strategy  
- Final report and deck delivered to Geldium’s collections team  
- Project aligned with responsible AI and business impact goals  

---

## 👤 Author Contact Details
**Name**: Ritesh Gupta  
📧 **Email**: riteshshahofficial1@gmail.com  
📞 **Phone**: 8010211665  