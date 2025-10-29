
# 📘 Polynomial vs Linear Regression – Position Salaries

This project trains and compares **Linear Regression** and **Polynomial Regression** models to predict employee salaries based on position level using the `Position_Salaries.csv` dataset.

The project was created **for learning purposes** as part of my Machine Learning practice.


## 🔄 Workflow
1. Load the dataset (`Position_Salaries.csv`)  
2. Split features (`X`) and target (`y`)  
3. Train a **Linear Regression** model on the full dataset  
4. Create polynomial features (`degree=3`) using `PolynomialFeatures`  
5. Train a **Polynomial Regression** model using those features  
6. Evaluate both models using:  
   - **R² score** – goodness of fit (closer to 1 = better)  
   - **MSE** – mean squared error (lower = better)  
7. Visualize model predictions vs. real data (scatter and smooth curve)  
8. Predict salary for a given position level (e.g., `6.5`)  
9. Save models with `joblib` to `.pkl` files:  
   - `linear_regression_model.pkl`  
   - `polynomial_features.pkl`  
   - `polynomial_regression_model.pkl`


## 🧠 Tech Stack
- Python  
- pandas, numpy, matplotlib  
- scikit-learn (LinearRegression, PolynomialFeatures, metrics)  
- joblib  


## 📦 Output
- R² and MSE scores for both models  
- Predicted salary for a given position level  
- Saved model files (`.pkl`)  
- Scatter and smooth curve plots comparing Linear vs Polynomial Regression  
