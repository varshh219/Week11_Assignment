# 🚀 Customer Segmentation & Churn Prediction

## 📌 Overview

This project focuses on segmenting customers based on their behavior and building segment-specific churn prediction models. By combining clustering techniques with classification models, it provides actionable insights to improve customer retention and business decision-making.

---

## 🎯 Objectives

* Segment customers using clustering algorithms
* Analyze behavioral patterns within each segment
* Build separate churn prediction models for each segment
* Evaluate models using multiple performance metrics
* Provide business recommendations

---

## 📊 Dataset

The dataset includes:

* Tenure
* Monthly Charges
* Total Charges
* Contract Type
* Payment Method
* Paperless Billing
* Senior Citizen
* Churn (target variable)

---

## ⚙️ Methodology

### 🔹 Data Preprocessing

* Removed irrelevant columns (CustomerID)
* Handled missing values
* Encoded categorical variables
* Applied feature scaling

---

### 🔹 Clustering Techniques

* K-Means (primary)
* Hierarchical Clustering
* DBSCAN

Optimal clusters were determined using the Elbow Method.

---

### 🔹 Customer Segments

* 🟢 Segment 0: Loyal Premium Customers
* 🔴 Segment 1: High Churn Risk Customers
* 🔵 Segment 2: Stable Customers

---

### 🔹 Prediction Models

Segment-wise models were built using
→ Random Forest

---

### 🔹 Model Evaluation

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC

---

### 🔹 Hyperparameter Tuning

Grid Search was applied to optimize model performance.

---

## 📈 Results

* Achieved high accuracy (up to ~98%) in most segments
* Identified class imbalance in stable segments
* Segment-wise modeling improved interpretability

---

## 💼 Business Insights

### 🟢 Loyal Customers

* Loyalty programs
* Premium engagement

### 🔴 High Churn Risk

* Discounts and retention strategies
* Better customer support

### 🔵 Stable Customers

* Upselling opportunities
* Referral programs

---

## 📂 Project Structure

Customer-Segmentation/
│
├── customer_segmentation.ipynb
├── segmentation_data.csv
├── model_evaluation_results.csv
├── segment_profiles.md
├── business_recommendations.pdf
└── README.md
```

---

## 🧠 Key Learnings

* Importance of customer segmentation
* Handling imbalanced datasets
* Benefits of segment-specific modeling
* Translating ML outputs into business insights

---

## 📌 Quick Summary 

* Built customer segments using K-Means
* Developed segment-wise churn models
* Achieved high accuracy (~98%)
* Generated business-driven insights

---

## 🏁 Conclusion

This project demonstrates how combining clustering and predictive modeling enables businesses to understand customer behavior, reduce churn, and make data-driven decisions.
