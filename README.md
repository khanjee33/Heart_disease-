# ❤️ Heart Disease Prediction using Random Forest

## 📌 Project Overview
This project aims to predict whether a person is at risk of heart disease using machine learning techniques. A Random Forest classifier is used to identify key health indicators contributing to heart disease.

---

## 📊 Dataset
- Source: UCI Heart Disease Dataset (via Kaggle)
- Total Records: 920
- Features include:
  - Age, Sex
  - Chest Pain Type (cp)
  - Cholesterol (chol)
  - Max Heart Rate (thalch)
  - Exercise-induced angina (exang)
  - ST depression (oldpeak)
  - Number of vessels (ca)
  - Thalassemia (thal)

---

## ⚙️ Steps Performed

### 1. Data Cleaning
- Removed unnecessary columns (`id`, `dataset`)
- Converted target variable to binary classification
- Handled missing values:
  - Numerical → median
  - Categorical → mode

### 2. Feature Engineering
- Converted categorical variables using one-hot encoding
- Converted binary features to numeric format

### 3. Exploratory Data Analysis (EDA)
- Analyzed feature distributions
- Studied relationships with target variable
- Generated correlation heatmap

### 4. Model Training
- Model used: **Random Forest Classifier**
- Train-test split: 80% training, 20% testing

### 5. Model Evaluation
- Accuracy score
- Confusion Matrix
- ROC Curve and AUC score

---

## 📈 Results

- **Accuracy:** ~82–85%
- **Top Important Features:**
  1. Cholesterol (`chol`)
  2. Max Heart Rate (`thalch`)
  3. ST Depression (`oldpeak`)
  4. Age (`age`)
  5. Exercise-induced angina (`exang`)

---

## 🔍 Key Insights
- Physiological measurements are the strongest indicators of heart disease
- Higher cholesterol and ST depression significantly increase risk
- Lower max heart rate is associated with higher risk
- Exercise-induced angina is a strong predictor

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📁 Project Structure
