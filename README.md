# DoorDash Delivery Time Prediction

## 📌 Project Overview
This project uses historical order data from DoorDash to predict the total delivery time of a food order. By accurately predicting delivery times, food delivery platforms can improve customer satisfaction, optimize driver dispatch, and manage customer expectations.

## 📊 The Data
- Dataset: ~197,000 historical orders.
- Features: Order details (items, subtotal, store category), driver availability (onshift, busy), and GPS estimated driving duration.
- Target Variable: total_delivery_duration
-  (calculated from order creation to delivery time in seconds).

## 🛠️ Methodology
1. Data Cleaning:Converted text timestamps to datetime objects. Removed extreme outliers (kept only deliveries between 10 minutes and 2 hours).
2. Feature Engineering: Imputed missing values (driver counts) using the median. One-Hot Encoded the store_primary_category  to make it machine-readable.
3. Modeling: Trained a baseline DummyRegressor (predicting the mean) and compared it to a RandomForestRegressor
## 📈 Results
- Baseline RMSE: 1012.52 seconds (16.8 minutes)
- Random Forest RMSE: 881.95 seconds (14.7 minutes)
- Impact:The Random Forest model reduced the prediction error by over 2 minutes per delivery compared to the baseline.

## 💡 Key Business Insights (Feature Importance)
Based on the Random Forest model, the top 3 factors driving delivery time are:
1. Estimated Driving Duration:(Physical distance is the biggest factor).
2. Subtotal: (Larger, more expensive orders usually mean more food to cook).
3. Total Outstanding Orders: (System backlog heavily delays deliveries).

###Raw data can  be found here https://www.kaggle.com/datasets/dharun4772/doordash-eta-prediction

