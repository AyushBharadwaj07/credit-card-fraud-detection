# Credit Card Fraud Detection using Machine Learning

## Project Overview

This project builds a machine learning model to detect fraudulent credit card transactions.  
The dataset is highly imbalanced (0.17% fraud cases), making it a real-world classification challenge.  

The objective is to accurately detect fraudulent transactions while minimizing false positives.

---

## Dataset

- **Total Transactions:** 284,807  
- **Fraud Cases:** 492 (0.17%)  
- **Features:** PCA-transformed features (V1–V28), Amount, Time  
- **Target Variable:** `Class`  
  - 0 → Normal  
  - 1 → Fraud  

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib / Seaborn  
- Scikit-learn  
- Imbalanced-learn (SMOTE)  

---

## Project Workflow

1. Data Loading & Exploration  
2. Handling Imbalanced Dataset using **SMOTE**  
3. Train-Test Split (Stratified Sampling)  
4. Feature Scaling using **StandardScaler**  
5. Model Training  
   - Logistic Regression  
   - Random Forest  
6. Model Evaluation  
   - Confusion Matrix  
   - Precision, Recall, F1-score  
   - ROC-AUC Score  
7. Feature Importance Analysis  

---

## Model Performance

### 🔹Random Forest (Best Model)

- **Recall (Fraud):** 0.89  
- **Precision (Fraud):** 0.52  
- **ROC-AUC Score:** 0.986  

The model successfully detects 89% of fraudulent transactions.

### 🔹Logistic Regression

- **Recall (Fraud):** 0.90  
- **ROC-AUC Score:** 0.977  

Random Forest performed better overall.

---

## Key Learnings

- Handling highly imbalanced datasets  
- Importance of Recall in fraud detection  
- Model comparison and evaluation  
- Feature importance analysis  

---

## Conclusion

The Random Forest model demonstrated strong performance in detecting fraudulent transactions with high recall and ROC-AUC score.  
This project highlights the importance of proper imbalance handling and appropriate evaluation metrics in real-world machine learning problems.