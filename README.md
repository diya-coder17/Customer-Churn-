# 📊 Telecom Churn Prediction  

A machine learning project focused on **predicting customer churn** in the telecom industry.  
This repository demonstrates the complete workflow of **data preprocessing, visualization, feature selection, model building, evaluation, and interpretation** using multiple ML algorithms.  

---

## 🚀 Project Overview  

Customer churn is a critical issue for telecom companies, as acquiring new customers is far more expensive than retaining existing ones.  
In this project, we:  

- Cleaned and preprocessed telecom customer data.  
- Explored patterns with **EDA (Exploratory Data Analysis)** and interactive visualizations.  
- Applied **statistical & machine learning models** (Logistic Regression, Random Forest, SVM, etc.).  
- Compared models using key performance metrics.  
- Identified important factors contributing to churn.  

---

## 🛠️ Tech Stack  

- **Language**: Python 🐍  
- **Libraries**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `plotly`  
- **ML Models**: Logistic Regression, Random Forest, SVM  
- **Visualization**: PCA plots, Radar charts, ROC curves  

---

## 📂 Repository Structure  

```

├── data/                   # Raw & processed datasets
├── notebooks/              # Jupyter notebooks for each task
├── src/                    # Utility functions & churn prediction pipeline
├── README.md               # Project documentation
└── requirements.txt        # Python dependencies

````

---

## 📊 Project Workflow  

### 🔹 Level 1 – Basic Analysis  
- Data cleaning, preprocessing & handling missing values.  
- Descriptive statistics & distribution analysis.  
- Visualizations (histograms, boxplots, correlation heatmaps).  

### 🔹 Level 2 – Intermediate  
- Feature engineering & selection.  
- PCA (Principal Component Analysis) for dimensionality reduction.  
- Radar charts for binary feature distribution.  
- Logistic Regression for baseline churn prediction.  

### 🔹 Level 3 – Advanced  

#### ✅ Task 1: Random Forest Classifier  
- Trained **Random Forest Classifier** with hyperparameter tuning (`n_estimators`, `max_depth`, `criterion`).  
- Evaluated using **precision, recall, F1-score, ROC curves**.  
- Identified most important features using **feature importance analysis**.  
- Visualized model performance with threshold plots.  

#### ✅ Task 2: Support Vector Machine (SVM)  
- Trained **SVM models** with both **Linear** and **RBF kernels**.  
- Compared performance across kernels using accuracy, precision, recall, and AUC.  
- Visualized **decision boundaries** via PCA 2D projection.  
- Integrated with the unified pipeline `telecom_churn_prediction()`.  

---

## 📈 Results  

| Model                     | Accuracy | Precision | Recall | F1-Score | AUC  |
|----------------------------|----------|-----------|--------|----------|------|
| Logistic Regression        | 0.84     | 0.78      | 0.72   | 0.75     | 0.82 |
| Random Forest Classifier   | 0.89     | 0.85      | 0.81   | 0.83     | 0.91 |
| SVM (Linear Kernel)        | 0.87     | 0.83      | 0.78   | 0.80     | 0.88 |
| SVM (RBF Kernel)           | 0.88     | 0.84      | 0.80   | 0.82     | 0.89 |

📌 **Observation**:  
- Random Forest achieved the highest overall performance.  
- SVM performed well, especially with the **RBF kernel**, but was slightly behind Random Forest.  
- Logistic Regression gave a solid baseline model.  

---

## 📊 Key Visualizations  

- **PCA Scatter Plot** – Visualizes data in 2D space.  
- **Radar Chart** – Binary variable distribution for churn vs. non-churn customers.  
- **ROC Curves** – Model performance comparison.  
- **Feature Importance Plot** – Key drivers of churn identified.  

---

## ⚡ How to Run  

1. Clone the repository:  
   ```bash
   git clone https://github.com/diya-coder17/Customer-Churn-.git
   cd Customer-Churn
````

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run Jupyter notebooks or Python scripts:

   ```bash
   jupyter notebook
   ```

---

## 📌 Future Enhancements

* Hyperparameter optimization with **GridSearchCV / RandomizedSearchCV**.
* Try **XGBoost, LightGBM** for improved accuracy.
* Deploy model with **Flask / FastAPI**.
* Build an **interactive dashboard** using Streamlit.

---

## 👨‍💻 Contributors

* **Diya Agarwal** – Data Science & AI Undergraduate, IIT Guwahati
* Open to contributions! 🚀

---

## ⭐ Acknowledgements

This project was built as part of **Machine Learning Internship at Codeveda Technologies** to strengthen ML concepts in real-world datasets.

---

📌 If you find this project helpful, don’t forget to **star ⭐ the repo!**

```
