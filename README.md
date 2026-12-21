# 📦 Smart Supply Chain Analytics & Late Delivery Risk Prediction

**Business Intelligence Practical Project**  
**Business Sector:** Supply Chain, Logistics & E-Commerce Operations  
**Machine Learning Topic:** Supervised Binary Classification (`Late_delivery_risk`)  
**Dataset:** [DataCo Smart Supply Chain for Big Data Analysis (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) *(180,519 transactions × 53 attributes)*

---

## 👥 Project Team Members

| # | Student Name | Student ID |
|---|---|---|
| 1 | **Mohamed Wael Talaat** | `23013011` |
| 2 | **Mina Samy Aboud** | `23018161` |
| 3 | **Ziad Mohamed Abdelwahed** | `23013061` |
| 4 | **Mo'men Mohamed Harb** | `23014563` |
| 5 | **Mohamed Yasser Abdelrhman** | `23016932` |

---

## 🎯 Phase 1: Problem Definition
Global supply chains suffer substantial revenue and customer-retention losses from delayed shipments. Across **180,519 order items ($33.05M Net Sales, $3.97M Net Profit)** recorded by DataCo Global (January 2015 – January 2018), **54.83% (98,977 shipments)** miss their scheduled Service Level Agreement (SLA) delivery window.

This end-to-end Business Intelligence project integrates **Python Exploratory Data Analysis & Data Cleaning (Phase 2)**, an **Interactive Power BI Executive Dashboard (Phase 3)**, and **4 Supervised Machine Learning Classifiers (Phase 4)** to diagnose root operational bottlenecks, audit margin leakage, and predict `Late_delivery_risk` proactively at order checkout without post-shipment data leakage.

---

## 📊 Phase 3: Interactive Power BI Executive Dashboard

### Interactive Filtered Drill-Down Snapshot (Power BI Desktop)
![Power BI Desktop Interactive Dashboard](dashboard/images/Supply_Chain_PowerBI_Dashboard_Snapshot.png)

### Global Unfiltered Executive KPI Summary (2015–2018)
![Executive Supply Chain Overview](dashboard/images/Executive_Dashboard_Overview.png)

### Key Executive Findings
1. **The Expedited SLA Paradox:** Customers selecting premium expedited tiers face extreme SLA breaches — **First Class (95.32% late, 1-day SLA)** and **Second Class (76.63% late, 2-day SLA)** — compared to **Standard Class (38.07% late, 4-day SLA)**.
2. **Global Market Concentration:** **Europe ($9.77M)** and **LATAM ($9.24M)** generate **57.5%** of net sales, while delay rates remain uniformly elevated (~54.4%–55.2%) across all 5 global markets.
3. **Profit Leakage:** Although net profit reaches **$3.97M (12.00% margin)**, **33,784 order lines (18.71%)** generate negative profit margins due to uncalibrated promotional discounting.
4. **Payment & Fraud Concentration:** **100% of `CANCELED` (3,692) and `SUSPECTED_FRAUD` (4,062)** transactions occur exclusively on `TRANSFER` payments.

---

## 🤖 Phase 4: Machine Learning Evaluation Comparison
All post-shipment leakage variables (`Actual_Shipping_Days`, `Delivery_Status`, `Shipping_Date`) were strictly excluded, non-shipped canceled/fraud orders were filtered out, and multi-item baskets were grouped via `GroupShuffleSplit` on `Order_Id` across **172,765 active shipped items**:

| ML Classification Technique | Accuracy | Precision | Recall | F1-Score | ROC-AUC | Train Time |
|---|---:|---:|---:|---:|---:|---:|
| **Random Forest** | 71.11% | 83.75% | 61.79% | 71.11% | **77.22%** | 18.97s |
| **HistGradientBoosting (GBDT)** | 70.46% | 80.51% | 64.20% | 71.44% | **77.10%** | 13.28s |
| **Decision Tree** | 70.07% | 79.60% | 64.53% | 71.28% | **76.49%** | 5.59s |
| **Logistic Regression** | 68.47% | 78.48% | 62.29% | 69.45% | **74.52%** | 1.68s |

---

## 📁 Phase 5: Repository Structure
```text
├── README.md                                              # Project overview, team members & key findings
├── data/
│   └── DescriptionDataCoSupplyChain.csv                   # Official 53-field data dictionary
├── notebooks/
│   ├── Phase2_EDA_Supply_Chain.ipynb                      # Phase 2: EDA, cleaning & visual analysis
│   └── Phase4_ML_Intelligence.ipynb                       # Phase 4: 4-model ML benchmark & answers
├── dashboard/
│   ├── Supply_Chain_Dashboard.pbix                        # Phase 3: Power BI executive dashboard (.pbix)
│   └── images/
│       ├── Supply_Chain_PowerBI_Dashboard_Snapshot.png    # Exported Power BI dashboard snapshot
│       └── Executive_Dashboard_Overview.png               # Global executive KPI overview snapshot
└── documentation/
    └── Smart_Supply_Chain_BI_Documentation.pdf            # Complete Phase 1–5 detailed PDF documentation
```
