# 🌱 Smart Agriculture Yield Prediction

## 📌 Overview

This project builds an end-to-end machine learning pipeline to predict **crop yield (kg/hectare)** using structured agricultural data. It focuses on data preprocessing, feature selection, model optimization, and performance evaluation to achieve accurate and generalizable predictions.

---

## 🚀 Objectives

* Predict crop yield using environmental and agricultural features
* Identify key factors influencing yield
* Compare multiple ML models and optimize performance

---

## 🧠 Methodology

### 1. Data Preprocessing

* Cleaned and structured dataset with **numerical and categorical features**
* Applied:

  * Label encoding (categorical variables)
  * Standardization (numerical features)

### 2. Exploratory Data Analysis (EDA)

* Statistical summaries and feature distributions
* Visualization of feature–target relationships
* Identified trends and outliers

### 3. Feature Selection

* Used **Spearman correlation** to select high-impact features
* Reduced dimensionality and improved model efficiency

### 4. Model Development

Implemented and compared:

* **K-Nearest Neighbors (KNN)**

  * Tuned k from **1–20**
* **Random Forest Regressor**

  * Optimized using **GridSearchCV**

---

## 📊 Evaluation Metrics

* **R² Score**
* **RMSE (Root Mean Squared Error)**
* **MAE (Mean Absolute Error)**

### 📈 Results

* Best model: **Random Forest Regressor**
* Achieved:

  * **R² ≈ 0.85**
  * Lower RMSE and MAE compared to KNN
* Demonstrated strong generalization on test data

---

## 📉 Visualizations

* Actual vs Predicted Yield plots
* Residual error analysis
* Error distribution plots

---

## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:**

  * scikit-learn
  * Pandas
  * NumPy
  * Matplotlib


---

## ⚡ Key Highlights

* Built a complete ML pipeline from **EDA → preprocessing → modeling → evaluation**
* Applied **feature selection + hyperparameter tuning**
* Achieved **high predictive performance (R² ~0.85)**
* Focused on **model interpretability and generalization**

---

## 🔮 Future Improvements

* Incorporate **weather time-series data**
* Apply **deep learning models (e.g., LSTM)**
* Expand dataset for better generalization across regions
