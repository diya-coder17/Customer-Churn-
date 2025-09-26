# Telecom Churn Prediction

## 📌 Project Overview
This project analyzes a telecom dataset to predict customer churn using machine learning models.  
The workflow includes **data preprocessing, feature engineering, visualization, and advanced classification models**.  

---

## ✅ Completed Tasks

- **Task 1:** Logistic Regression
  - Preprocessing: Label Encoding, One-Hot Encoding, Standard Scaling
  - Evaluation: Accuracy, Precision, Recall, F1-score, ROC-AUC
  - Visualizations: Confusion Matrix, ROC Curve, Feature Importance (coefficients)

- **Task 2:** Random Forest Classifier (Advanced)
  - Implemented Random Forest model with 100 trees and tuned hyperparameters
  - **Cross-validation (5-fold)** for stable F1 score evaluation
  - **GridSearchCV** for optimal hyperparameter selection
  - **Feature Importance Analysis** using tree-based feature importances
  - Visualizations: Confusion Matrix, ROC Curve, Feature Importance Bar Plot
  - Achieved improved recall on churners compared to Logistic Regression

---

## 📊 Tools & Libraries
- **Python**
- pandas, numpy, matplotlib, seaborn, plotly
- scikit-learn
- yellowbrick (for discrimination threshold visualization)

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/diya-coder17/Customer-Churn-.git
````

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Open Jupyter Notebook and run step by step:

   ```bash
   jupyter notebook
   ```

---

## 📌 Results & Insights

* Logistic Regression provided baseline performance.
* Random Forest (with hyperparameter tuning) improved classification, especially recall for churn customers.
* Feature importance revealed top churn drivers (e.g., customer service calls, international plan, day/eve minutes).

---

## 👩‍💻 Author

**Diya Agarwal**
Data Science & AI Undergraduate | IIT Guwahati
