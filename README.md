🚗 Car Price Prediction using Machine Learning
📌 Project Overview

This project predicts the price of a used car based on key features such as brand, engine size, fuel type, mileage, transmission, condition, and age of the car.

It demonstrates a complete machine learning workflow — from data preprocessing and feature engineering to model training and evaluation.

Such systems are widely used in real-world platforms like OLX, Cars24, Spinny, and other used-car marketplaces.

🎯 Problem Statement

Given historical data of used cars, build a regression model that can accurately predict the selling price of a car based on its features.

📂 Dataset

Source: Custom / Kaggle-style car dataset

Format: CSV

Target Variable: Price

🔢 Features Used
Feature	Description
Brand	Car manufacturer
Engine Size	Engine capacity (in liters)
Fuel Type	Petrol / Diesel / Electric / Hybrid
Transmission	Manual / Automatic
Mileage	Distance driven (in km)
Condition	New / Used / Like New
Model	Car model name
Car_Age	Derived from manufacturing year
🧹 Data Preprocessing & Feature Engineering

The following steps were performed:

Removed non-informative ID column

Converted Year → Car_Age

Handled missing values using:

Median for numerical features

Mode for categorical features

Applied One-Hot Encoding to categorical variables

Scaled numerical features using StandardScaler

Split data into training and testing sets (80/20)

🧠 Machine Learning Models Used

Linear Regression

Random Forest Regressor

📊 Model Evaluation Metrics

Mean Absolute Error (MAE)

R² Score

These metrics help evaluate how well the model predicts car prices on unseen data.

🏗️ Project Structure
car-price-prediction/
│
├── data/
│   └── car_data.csv
│
├── notebook/
│   └── car_price_prediction.ipynb
│
├── src/
│   └── model.py
│
├── README.md
├── requirements.txt
└── .gitignore

▶️ How to Run the Project
1️⃣ Clone the repository
git clone https://github.com/HemanthMadduri/car-price-prediction.git
cd car-price-prediction

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Run the notebook

Open Jupyter Notebook and run:

notebook/car_price_prediction.ipynb

✅ Results

Random Forest performed better than Linear Regression

The model achieved a good R² score, indicating strong predictive capability

Feature engineering (Car_Age, encoding, scaling) significantly improved performance

🚀 Future Improvements

Hyperparameter tuning

Add more real-world data

Deploy as a Streamlit web app

Add feature importance visualization

🧑‍💻 Author

Hemanth Madduri
B.Tech CSE | AIML & Machine Learning Enthusiast
