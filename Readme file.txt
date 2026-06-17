# 🔥 Calories Burned Prediction

---

## 📌 What it Does
Predicts how many calories a person burns during a workout using physiological data. Compares 7 ML models and picks the best one automatically.


---

## 📊 Dataset
- `exercise.csv` → Age, Gender, Height, Weight, Duration, Heart Rate, Body Temp
- `calories.csv` → Calories burned (target)
- Both merged on `User_ID` — **15,000 rows total**

---

## 🤖 Models Used
Linear Regression, Ridge, Lasso, Random Forest, Gradient Boosting, XGBoost, LightGBM

---

## 🏆 Best Model
Auto-selected by highest **R² score** — expected winner: **LightGBM**
```
MAE  ≈ 1.5 calories
R²   ≈ 0.9995
```

---

## 🔑 Key Concepts
Feature Engineering · EDA · Regularization · Ensemble Learning · Cross-Validation · SHAP

---

