# 💳 Credit Risk Prediction using Machine Learning

This project aims to predict whether a customer poses a **good or bad credit risk** using machine learning techniques. The analysis is performed on the **German Credit Dataset** from the UCI Machine Learning Repository, focusing on customer demographics, financial history, and credit attributes.

---

## 📌 Objectives
- Analyze customer credit data
- Perform data preprocessing and feature engineering
- Build and compare classification models
- Evaluate credit risk prediction performance
- Derive insights relevant to financial decision-making

---

## 🗂️ Dataset Information
- **Source:** UCI Machine Learning Repository (German Credit Dataset)
- **Total Records:** 1,000
- **Target Variable:** Credit Risk  
  - `0` → Good Credit  
  - `1` → Bad Credit  

### Key Feature Categories
- Account status
- Credit amount and duration
- Employment and savings history
- Age, housing, job type
- Installment rate and dependents

---

## ⚙️ Models Implemented
- **Logistic Regression**
- **Decision Tree Classifier**

---

## 🧪 Workflow
1. Dataset loading and inspection
2. Exploratory Data Analysis (EDA)
3. Feature engineering and one-hot encoding
4. Train-test split (80/20)
5. Feature scaling using StandardScaler
6. Model training
7. Performance evaluation using:
   - Accuracy
   - Classification Report
   - Confusion Matrix
   - Model comparison visualizations

---

## 📊 Results & Observations
- **Logistic Regression** achieved approximately **78% accuracy**
- **Decision Tree** achieved approximately **66% accuracy**
- Logistic Regression showed better generalization and stability
- Decision Tree exhibited signs of overfitting
- Age, credit amount, and duration were strong predictors of credit risk

---

## 🛠️ Tech Stack
- **Language:** Python  
- **Libraries:**  
  - NumPy  
  - Pandas  
  - Matplotlib  
  - Seaborn  
  - Scikit-learn  

---

## ⭐ Technical Highlights
- Developed a complete **credit risk prediction pipeline** using the UCI Statlog (German Credit) dataset with structured financial attributes.
- Performed **data preprocessing and feature engineering**, including one-hot encoding of categorical variables and numerical feature scaling.
- Trained and compared **Logistic Regression and Decision Tree** models to evaluate trade-offs between interpretability and model complexity.
- Evaluated models using **accuracy, precision, recall, and confusion matrices**, with Logistic Regression achieving approximately **78% accuracy**.
- Conducted exploratory data analysis (EDA) using **Matplotlib and Seaborn** to uncover relationships between demographic, financial, and risk variables.

---

## 📜 Conclusion
This project demonstrates the practical application of machine learning in financial risk assessment. Logistic Regression proved to be a reliable and interpretable model for predicting creditworthiness, making it suitable for real-world credit evaluation systems.
