# 🚗 Car Price Prediction using Machine Learning

## 📌 Project Overview
This project predicts the **price of a used car** based on various features such as brand, engine size, fuel type, mileage, transmission, condition, and age of the car.  
It demonstrates a **complete machine learning workflow** from data preprocessing to model training and evaluation.

This type of system is widely used in real-world platforms like **OLX, Cars24, Spinny, and used-car dealerships**.

---

## 🎯 Problem Statement
Given historical data of used cars, build a regression model that can accurately predict the **selling price** of a car based on its features.

---

## 📂 Dataset
- **Source:** Custom / Kaggle-style car dataset  
- **Format:** CSV  
- **Target Variable:** `Price`

### Features Used
| Feature | Description |
|------|-------------|
| Brand | Car manufacturer |
| Engine Size | Engine capacity |
| Fuel Type | Petrol / Diesel / Electric / Hybrid |
| Transmission | Manual / Automatic |
| Mileage | Distance driven (in km) |
| Condition | New / Used / Like New |
| Model | Car model name |
| Car_Age | Derived from manufacturing year |

---

## 🧹 Data Preprocessing & Feature Engineering
The following steps were performed:

- Removed non-informative `ID` column
- Converted `Year` → `Car_Age`
- Handled missing values using:
  - Median (numerical features)
  - Mode (categorical features)
- One-Hot Encoded categorical variables
- Scaled numerical features using **StandardScaler**
- Split data into training and testing sets (80/20)

---

## 🧠 Machine Learning Models
- **Linear Regression**
- **Random Forest Regressor**

### Evaluation Metrics
- Mean Absolute Error (MAE)
- R² Score

---

## 🏗️ Project Structure
