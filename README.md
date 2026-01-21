# Used Car Price Prediction System

## Project Overview
The **Used Car Price Prediction System** is a machine learning–based project developed to estimate the selling price of used cars based on multiple influencing factors such as brand, model, year, fuel type, transmission, kilometers driven, and ownership history.  
The goal of this system is to support buyers and sellers by providing accurate, data-driven price predictions.

---

## Objectives
- Analyze historical used car data
- Build a regression-based prediction model
- Improve model accuracy using hyperparameter tuning
- Evaluate model performance using standard regression metrics

---

## Machine Learning Approach
This project follows a **Supervised Machine Learning** approach using regression techniques.

### Model Used
- Gradient Boosting Regressor

Gradient Boosting Regression was chosen due to its strong performance on structured datasets, ability to model nonlinear relationships, and effectiveness in reducing prediction error through ensemble learning.

---

## Dataset Description
The dataset contains the following important features:
- Brand  
- Model  
- Year  
- Fuel_Type  
- Transmission  
- Owner_Type  
- Kilometers_Driven  
- Mileage  
- Engine  
- Power  
- Seats  
- Selling_Price (Target Variable)

---

## Project Workflow
1. Data Collection  
2. Data Cleaning and Preprocessing  
3. Exploratory Data Analysis (EDA)  
4. Feature Encoding and Scaling  
5. Train-Test Split  
6. Model Training  
7. Hyperparameter Tuning using RandomizedSearchCV  
8. Model Evaluation  
9. Prediction and Visualization  

---

## Evaluation Metrics
The model is evaluated using the following regression metrics:
- R² Score  
- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  
- Root Mean Squared Error (RMSE)  

Hyperparameter tuning improved prediction accuracy and reduced error compared to the baseline model.

---

## Results
- The tuned Gradient Boosting model performed better than the baseline model
- Improved generalization on unseen test data
- Reduced overfitting
- More reliable price predictions

---

## Technologies and Libraries Used
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

