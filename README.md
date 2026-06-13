# 📉 Telco Customer Churn Prediction
### End-to-End ML + Power BI Analytics Project

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Project Summary

This project predicts customer churn for a telecom company using **Logistic Regression**, then surfaces the insights through a **Power BI executive dashboard**. It demonstrates an end-to-end analytics workflow — from raw data to a business-ready report.

| Metric | Value |
|---|---|
| Total Customers | 7,043 |
| Overall Churn Rate | 26.54% |
| High Risk Customers | 994 |
| Model ROC-AUC Score | **0.861** |
| Model Accuracy | 82% |

---

## 🗂️ Repository Structure

```
churn-prediction/
├── data/                        ← Download dataset from Kaggle (link below)
├── notebook/
│   └── churn_analysis.ipynb    ← EDA + preprocessing + model training
├── output/
│   ├── churn_predictions.csv   ← Model output with Risk_Tier labels
│   └── eda_churn_overview.png  ← EDA visualisation
├── powerbi/
│   └── churn_predictions.pbix  ← Power BI dashboard file
└── PDFs/
    └── Project_Documentation.pdf ← Full project documentation
```

---

## 🔧 Tech Stack

| Layer | Tool |
|---|---|
| Data Processing | Python · pandas · numpy |
| EDA & Visualisation | matplotlib · seaborn |
| Machine Learning | scikit-learn (Logistic Regression) |
| BI Dashboard | Microsoft Power BI · DAX |
| Version Control | Git · GitHub |

---

## 📊 Power BI Dashboard

The dashboard imports `churn_predictions.csv` and includes:

- **4 KPI Cards** — Total Customers · Churn Rate % · High Risk Customers · Avg Churn Probability
- **Bar Chart** — Churn Rate by Contract Type
- **Line Chart** — Churn Probability by Tenure (months)
- **Donut Chart** — Customer Risk Tier Distribution (Low / Medium / High)
- **Table** — High Risk customers filtered with Churn Probability scores

**DAX Measures used:**
```dax
Total Customers = COUNTROWS('churn_predictions')

Churn Rate % = 
DIVIDE(
    COUNTROWS(FILTER('churn_predictions', 'churn_predictions'[Churn_Actual] = "Yes")),
    [Total Customers]
) * 100

High Risk Customers = 
COUNTROWS(FILTER('churn_predictions', 'churn_predictions'[Risk_Tier] = "High"))

Avg Churn Probability = 
AVERAGE('churn_predictions'[Churn_Probability]) * 100
```

---

## 🤖 ML Model

**Algorithm:** Logistic Regression (`scikit-learn`, max_iter=1000)

**Preprocessing steps:**
- Converted `TotalCharges` from object → numeric
- Dropped `customerID` (non-feature)
- Label-encoded all categorical columns
- Applied `StandardScaler` on train/test split (80/20)

**Model output columns added:**
| Column | Description |
|---|---|
| `Churn_Predicted` | Binary prediction (0/1) |
| `Churn_Probability` | Probability score (0.0–1.0) |
| `Risk_Tier` | Low (<0.3) · Medium (0.3–0.6) · High (>0.6) |

**Classification Report:**
```
              precision    recall  f1-score   support
           0       0.86      0.90      0.88      1036
           1       0.68      0.58      0.62       373
    accuracy                           0.82      1409
   macro avg       0.77      0.74      0.75      1409
weighted avg       0.81      0.82      0.81      1409

ROC-AUC Score: 0.861
```

---

## 💡 Key Business Insights

- **Month-to-month contracts** churn at **43%** — 14x higher than two-year contracts (3%)
- **Churn peaks in the first 5 months** of tenure, then steadily declines — early customer engagement is critical
- **994 high-risk customers** with avg monthly charges of ~$90–$100 represent significant revenue at risk
- **61.6% of customers are Low risk** — retention budget should focus on the 14.1% High risk segment

---

## 🚀 How to Run

1. **Clone the repo**
```bash
git clone https://github.com/sudiksha14/churn-prediction.git
cd churn-prediction
```

2. **Download the dataset** from Kaggle:
[IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
→ Place `WA_Fn-UseC_-Telco-Customer-Churn.csv` inside the `data/` folder

3. **Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

4. **Run the notebook**
```bash
jupyter notebook notebook/churn_analysis.ipynb
```

5. **Open the dashboard**
Open `powerbi/churn_predictions.pbix` in Power BI Desktop

---

## 👩‍💻 About

**Sudiksha Gunjkar** · Data Analyst / Power Bi Developer · TCS, Pune  
Certifications: Microsoft PL-300 · AZ-900 · AI-102
🔗 [Portfolio Project 1 — E-Commerce Sales Dashboard](https://github.com/sudiksha14/ecommerce-sales-dashboard)

---
