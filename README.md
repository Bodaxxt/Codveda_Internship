# 🔬 Codveda Data Science Internship Projects

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-green?logo=scikit-learn)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-red?logo=tensorflow)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> Internship projects completed as part of the **Codveda Technology Data Science Internship Program**.  
> Covers 3 progressive levels — from data cleaning all the way to deep learning.

---

## 📁 Project Structure

```
Codveda-DataScience-Internship/
│
├── 📁 Level_1/          # Basic — Data Cleaning & EDA
├── 📁 Level_2/          # Intermediate — ML Modeling
└── 📁 level_3/          # Advanced — Time Series & Neural Networks
```

---

## 📊 Level 1 — Basic (Data Cleaning & EDA)

**Notebook:** `Level_1/Level_1_EDA_Cleaning.ipynb`  
**Dataset:** House Prices (Kaggle)

### ✅ Task 2: Data Cleaning & Preprocessing
- Handled **19 columns** with missing values using domain-aware strategies (None / 0 / mean / mode)
- Detected and removed outliers in `GrLivArea` (> 4000 sqft)
- Applied **One-Hot Encoding** — expanded features from 81 → 220+ columns
- Ensured zero remaining null values after cleaning

### ✅ Task 3: Exploratory Data Analysis (EDA)
- Computed full descriptive statistics (mean, std, skewness, CV)
- Visualized `SalePrice` distribution — identified right-skew, applied log transformation
- Built a **correlation heatmap** revealing top 12 features affecting price
- Box plots & violin plots for `Neighborhood`, `HouseStyle`, `CentralAir` impact analysis

**Key Finding:** `OverallQual` has the highest correlation with SalePrice (r ≈ 0.79)

---

## 🤖 Level 2 — Intermediate (Machine Learning)

### ✅ Task 1: Predictive Modeling — Regression
**Notebook:** `Level_2/Level_2_Modeling_v3.ipynb`  
**Dataset:** House Prices (Kaggle)

- Trained **Linear Regression**, **Lasso (CV)**, and **Random Forest Regressor**
- Evaluated using MSE, MAE, and R² metrics
- Applied `GridSearchCV` for hyperparameter tuning
- Saved production-ready models with `joblib`

### ✅ Task 2: Classification — Logistic Regression & Beyond
**Notebook:** `Level_2/titanic_production_pipeline.ipynb`  
**Dataset:** Titanic (Kaggle)

- Built a **production-grade sklearn Pipeline** with custom `FeatureEngineer` transformer
- Trained **XGBoost** and **Random Forest** classifiers with `RandomizedSearchCV`
- Evaluated using Accuracy, Precision, Recall, F1-score, ROC-AUC
- Used `StratifiedKFold` + `cross_val_predict` for robust evaluation

---

## 🧠 Level 3 — Advanced (Time Series & Deep Learning)

### ✅ Task 1: Time Series Analysis & Forecasting
**Notebook:** `level_3/time_series_analysis.ipynb`  
**Dataset:** AirPassengers (Monthly airline passengers 1949–1960)

- Decomposed series into **Trend + Seasonality + Residual**
- Performed **ADF stationarity test** → applied log + differencing
- Analyzed **ACF/PACF** plots to determine SARIMA parameters
- Built and evaluated **SARIMA(1,1,1)(1,1,1)[12]** model
- Visualized forecast vs actual with RMSE evaluation

### ✅ Task 3: Neural Networks with TensorFlow/Keras
**Notebook:** `level_3/mnist_classification.ipynb`  
**Dataset:** MNIST Handwritten Digits (70,000 images)

- Preprocessed data: normalization + One-Hot Encoding
- Designed and trained **2 neural network architectures** for comparison
- Used `EarlyStopping` callback to prevent overfitting
- Visualized accuracy/loss curves and **confusion matrix**
- Hyperparameter tuning: learning rate, dropout rate, layer depth

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3.10 |
| Data Manipulation | pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | scikit-learn, XGBoost |
| Deep Learning | TensorFlow, Keras |
| Time Series | statsmodels (SARIMA) |
| Environment | Jupyter Notebook |

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Codveda-DataScience-Internship.git
cd Codveda-DataScience-Internship

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn xgboost tensorflow statsmodels jupyter

# Launch Jupyter
jupyter notebook
```

---

## 📜 Certificate & Internship

This repository is part of the official **Codveda Technology** Data Science Internship.  
All tasks were completed within the allocated 1-month internship period.

🌐 [www.codveda.com](https://www.codveda.com) | 📧 support@codveda.com

---

<p align="center">Made with ❤️ during the Codveda Data Science Internship</p>
