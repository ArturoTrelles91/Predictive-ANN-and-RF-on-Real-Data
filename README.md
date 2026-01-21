# Machine Learning Regression on Galaxy Data

This repository presents a **machine learning regression project** focused on predicting a continuous target variable (`Vmax`) from structured numerical data.

Although the dataset originates from galaxy simulations, the project is intentionally framed **from a data science and machine learning perspective**, making the workflow and techniques fully transferable to business, finance, or product analytics problems.

---

## 🎯 Problem Definition

**Objective:**  
Predict the maximum circular velocity (`Vmax`) using numerical input features such as stellar mass and related properties.

**Problem type:**  
- Supervised learning  
- Regression  

**Key challenges:**
- Nonlinear feature relationships  
- Dispersion and noise in the data  
- Trade-off between accuracy and interpretability  

---

## 📊 Dataset Overview

- **Input:** numerical, tabular features  
- **Target:** continuous (`Vmax`)  
- No time dependence in the ML task  
- Suitable for classical and nonlinear models  

The dataset exhibits a strong correlation between stellar mass and `Vmax`, with increasing variance at higher values, motivating the use of nonlinear regression models.

---

## 🔎 Exploratory Data Analysis (EDA)

Initial analysis focused on:
- Understanding correlations between features and `Vmax`
- Identifying dispersion and heteroscedasticity
- Evaluating whether linear models are sufficient

Scatter plots reveal:
- A clear monotonic trend
- Increasing scatter for large values
- Potential bias in purely linear approaches

---

## 🤖 Machine Learning Models

### 1️⃣ Artificial Neural Network (ANN)

**Notebook:** `ANNCVtryingevaluate.ipynb`

#### Training & Validation
<img src="ANNisolr.png" width="650">

- Metric: **Mean Absolute Error (MAE)**
- Smooth convergence for both training and validation
- No significant overfitting observed

#### Cross-Validation
<img src="Archivolkfold.png" width="650">

- K-fold cross-validation applied
- Stable performance across folds
- Confirms model robustness

#### Predictions
<img src="ANNtotpred.png" width="650">

- Predictions closely follow ground truth
- Slight underestimation at the high end
- Typical behavior in regression with sparse extremes

---

### 2️⃣ Random Forest Regressor

**Notebook:** `Random Forest.ipynb`

#### Feature Importance
<img src="RFns.png" width="650">

- One dominant feature explains most of the variance
- Secondary features provide incremental improvements
- Useful for model interpretability and feature selection

#### Predictions vs Ground Truth
<img src="RFns1.png" width="650">

- More robust to outliers than ANN
- Slightly noisier predictions
- Strong interpretability advantage

---

## 📈 Model Comparison

| Aspect | Neural Network | Random Forest |
|------|---------------|---------------|
| Nonlinear modeling | ✅ Excellent | ✅ Good |
| Interpretability | ❌ Low | ✅ High |
| Robustness to outliers | ⚠️ Medium | ✅ High |
| Feature importance | ❌ No | ✅ Yes |

---

## 📊 Key Results

- Both models capture the nonlinear relationship between features and `Vmax`
- ANN provides smoother predictions
- Random Forest offers better interpretability
- Feature importance analysis highlights dominant predictors

---

## 🧰 Tools & Libraries

- Python  
- NumPy, Pandas  
- Matplotlib  
- Scikit-learn  
- TensorFlow / Keras  
- Jupyter Notebook  

---

## 🎯 Why This Project Matters for Data Analyst Roles

This project demonstrates:

- End-to-end regression workflow  
- Exploratory Data Analysis (EDA)  
- Model training and validation  
- Cross-validation strategies  
- Model comparison and interpretation  
- Clear, reproducible visualizations  

All methods are **directly applicable to real-world data analytics problems** beyond the original scientific context.

---

## 📌 Notes

- The dataset is derived from numerical simulations and is not publicly distributed.
- The emphasis of this repository is on **methodology and analytical reasoning**, not domain-specific theory.
