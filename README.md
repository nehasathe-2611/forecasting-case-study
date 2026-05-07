# End-to-End Time Series Forecasting System

## Objective
Build a production-ready forecasting system to predict next 8 weeks of sales using multiple forecasting algorithms and expose predictions via API.

---

## Models Implemented

1. ARIMA
2. Facebook Prophet
3. XGBoost
4. LSTM

---

## Features Implemented

- Missing value handling
- Weekly sales aggregation
- Lag features
- Rolling mean and rolling standard deviation
- Date-based features
- Train-test split using time series logic
- Model comparison using RMSE and MAE
- Automatic best model selection
- Future forecasting for next 8 weeks
- Flask REST API implementation

---

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Statsmodels
- Prophet
- XGBoost
- TensorFlow/Keras
- Flask

---

## Files

- forecasting_case_study.ipynb
- model_comparison.csv
- future_forecasts.csv

---

## Output

The system compares multiple forecasting models and automatically selects the best-performing model based on RMSE.
