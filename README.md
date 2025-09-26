# 📞 Telecom Customer Churn Prediction

This repository contains an end-to-end implementation of a **Customer Churn Prediction Model** using **Logistic Regression** on a telecom dataset.  

The goal is to classify whether a customer is likely to churn (`1`) or stay (`0`).

---

## 🔑 Key Features
- Data preprocessing: handling categorical/numerical features, scaling, and encoding
- Feature selection and removal of correlated variables
- Logistic Regression baseline model
- Model evaluation using:
  - Classification report
  - Confusion matrix
  - ROC Curve & AUC Score
- Visualization of model performance

---

## 📊 Model Performance

**Algorithm:** Logistic Regression  

| Metric        | Value  |
|---------------|--------|
| Accuracy      | 82.16% |
| ROC AUC Score | 0.5530 |

**Classification Report:**

| Class | Precision | Recall | F1-score | Support |
|-------|-----------|--------|----------|---------|
| 0 (Not Churn) | 0.84 | 0.97 | 0.90 | 547 |
| 1 (Churn)     | 0.52 | 0.13 | 0.21 | 120 |

⚡ **Insight:**  
The model performs well on predicting **non-churn customers** but struggles with **churn prediction**, mainly due to class imbalance. Future work will focus on **balancing techniques** and **advanced models** (Random Forest, XGBoost, Neural Networks).

---

## 🛠️ Tech Stack
- Python 3.x
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn, Plotly

---

✨ Author

👩‍💻 Diya Agarwal

