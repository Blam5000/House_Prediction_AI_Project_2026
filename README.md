# House_Prediction_AI_Project_2026
Predicting house prices using Random Forest regression
# 🏠 House Price Prediction Using AI

This project uses a **Random Forest Regressor** to predict house prices based on real-world housing data. The goal is to estimate prices using simple features such as area, bedrooms, and bathrooms.

---

## 📊 Dataset

- The housing data was collected from **Kaggle**.
- Locations included in the datasets:
  - Kansas City, Missouri
  - Los Angeles, California
- Multiple datasets were combined, cleaned, and outliers were removed to create a single dataset suitable for modeling.
- Features used:
  - `area` (square feet)
  - `bedrooms`
  - `bathrooms`
  - `Price` (target variable)

---

## 🧠 Model

- **Model:** Random Forest Regressor  
- **Features:** area, bedrooms, bathrooms  
- **Train/Test Split:** 80/20  
- **Hyperparameters:** 800 trees, min_samples_split=5  

---

## 📈 Results

- **R² Score:** 0.887  
- **RMSE:** ~$160,000  
- **Feature Importance:**  
  - `area` is the most important predictor of house price, followed by `bathrooms` and `bedrooms`.

Graphs showing **predictions vs actual prices** and **feature importance** are included in the `visuals/` folder.

---

## 📁 Project Structure


---

## 🚀 Future Improvements

- Include location-based features (zip code, neighborhood quality)  
- Expand dataset to more cities  
- Deploy as a web application for real-time predictions  

---

## 👤 Author

**Ishaan Thasale**
