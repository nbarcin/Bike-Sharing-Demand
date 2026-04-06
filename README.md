# 🚲 Bike Sharing Demand Prediction

A machine learning project that predicts hourly bike rental demand using historical usage data, weather conditions, and time-based features.

---

## 📌 Project Overview

Accurate demand forecasting is critical for optimizing urban transportation systems. In this project, we predict bike rental demand by leveraging environmental and temporal data.

Using the Bike Sharing Demand dataset from Kaggle, we build a regression model capable of capturing patterns in user behavior across different times of the day, seasons, and weather conditions.

This project demonstrates how strong feature engineering combined with classical machine learning models can achieve highly accurate results.

---

## 📊 Dataset

The dataset contains hourly bike rental data with the following key features:

- `datetime` → timestamp of the rental  
- `season` → season of the year  
- `holiday` → whether the day is a holiday  
- `workingday` → working day indicator  
- `weather` → weather condition  
- `temp` → actual temperature  
- `atemp` → feels-like temperature  
- `humidity` → humidity level  
- `windspeed` → wind speed  
- `count` → total number of bike rentals (target)

---

## 🧠 Feature Engineering

Feature engineering played a major role in improving model performance.

### 🔹 Time-Based Features
- Hour, day, month, year
- Day of week
- Weekend indicator
- Rush hour detection

### 🔹 Cyclical Encoding
- Hour → sin/cos transformation  
- Month → sin/cos transformation  

### 🔹 Interaction Features
- Temperature difference (`temp - atemp`)  
- Temperature × humidity  

### 🔹 Categorical Encoding
- One-hot encoding for `season` and `weather`

---

## 🤖 Model

A **Random Forest Regressor** was used to model bike demand.

### Model Parameters
- `n_estimators = 500`
- `max_depth = 15`
- `n_jobs = -1`

---

## 📈 Performance

The model achieved strong results on validation data:

- **R² Score:** 0.987  
- **RMSE:** 15.41  
- **MAE:** 9.45  

These results highlight the importance of feature engineering in time-series prediction tasks.

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/bike-sharing-demand.git
cd bike-sharing-demand
