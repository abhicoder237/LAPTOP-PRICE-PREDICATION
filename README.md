 # 💻 Laptop Price Prediction using Machine Learning

This project builds and evaluates multiple regression models to **predict laptop prices** based on their features (RAM, storage, processor, GPU, etc.).  
The goal is to find the most accurate model that balances performance and interpretability.  

---

## 📊 Model Performance

| Model                  | Metric | Score   | Notes / Observations |
|-------------------------|--------|---------|----------------------|
| **Linear Regression (LR)** | R²     | 0.7925 | Explains ~79% of variance. Simple and interpretable. |
|                         | MAE    | 0.2097 | Predictions are close to actual values. |
| **Ridge Regression**    | R²     | 0.7679 | Slightly worse than LR; regularization prevents overfitting. |
|                         | MAE    | 0.2326 | Slightly higher prediction error. |
| **Support Vector Regression (SVR)** | R²     | 0.7989 | Robust to outliers, handles non-linear relationships. |
|                         | MAE    | 0.2158 | Slightly higher error than LR. |
| **Decision Tree Regressor (DTR)** | R²     | 0.7955 | Captures non-linear patterns, interpretable. |
|                         | MAE    | 0.2068 | Better than SVR & Ridge, slightly worse than LR. |
| **Random Forest (RF)**  | R²     | **0.8455** | Best performance; handles non-linearity & reduces overfitting. |
|                         | MAE    | **0.1859** | Lowest prediction error, most accurate model. |

---

## ✅ Pros & Cons Summary

- **Linear Regression (LR)**  
  ✔ Simple, interpretable, low MAE  
  ✘ Assumes linearity, sensitive to outliers  

- **Ridge Regression**  
  ✔ Regularization prevents overfitting  
  ✘ Worse R² and MAE than LR  

- **Support Vector Regression (SVR)**  
  ✔ Handles non-linear relationships, robust to outliers  
  ✘ Higher MAE, slower on large datasets  

- **Decision Tree Regressor (DTR)**  
  ✔ Captures non-linear patterns, interpretable  
  ✘ Can overfit on small datasets  

- **Random Forest (RF)**  
  ✔ Best accuracy, reduces overfitting, robust to non-linearity  
  ✘ Less interpretable, computationally heavier  

---

## 🎯 Conclusion
For **Laptop Price Prediction**:  
- **Best Model → Random Forest (RF)** with **R² = 0.8455** and **MAE = 0.1859**  
- **Alternative → Linear Regression (LR)** if simplicity and interpretability are preferred.  

---

## ⚙️ Tech Stack
- Python (NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn)  
- Jupyter Notebooks for data analysis and model training  

---

