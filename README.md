# chennai_house_price_prediction
Predicts Chennai house prices using Linear Regression
# 🏠 Chennai House Price Prediction using Linear Regression

A machine learning project that predicts house sale prices in Chennai from property features such as area, square footage, number of rooms, parking facility, building type and quality scores.

## 📌 Problem Statement
House prices in Chennai vary with location, property size, building type and available facilities. This project builds a Linear Regression model that predicts the sale price from these property features.

## 📊 Dataset
- Dataset: Chennai House Sales Dataset (Kaggle)
- Target: `SALES_PRICE`
- Features: Property size, bedrooms, bathrooms, rooms, parking facility, building type, quality scores and location
- Areas: Anna Nagar, Adyar, Chrompet, KK Nagar, Karapakkam, T Nagar, Velachery

## 🧹 Data Preprocessing
- Explored the dataset with Pandas (shape, column info, statistical summary)
- Identified missing values using `isnull().sum()`
- Handled missing values in `N_BEDROOM`, `N_BATHROOM` and `QS_OVERALL`
- Converted date columns into numerical form for the model
- Encoded categorical features (area, building type)

## 🔧 Feature Selection
Independent variables (X): `INT_SQFT`, `N_BEDROOM`, `N_BATHROOM`, `N_ROOM`, `PARK_FACIL`, `DATE_BUILD` (processed), `QS_ROOMS`, `QS_BATHROOM`, `QS_BEDROOM`, `QS_OVERALL`, area and building-type features

Dependent variable (y): `SALES_PRICE`

## 🤖 Model
- Algorithm: Linear Regression (Scikit-learn)
- Train-test split: 80% training / 20% testing
- Random state: 42

## 📈 Model Performance

| Metric | Result |
|---|---|
| R² Score (Test) | 0.8933 |
| MAE | ₹9.72 lakh |
| RMSE | ₹12.23 lakh |

Interpretation
- The model explains about 89% of the variation in house sale prices.
- On average, predictions differ from the actual price by about ₹9.7 lakh (MAE).
- RMSE is slightly higher than MAE, which means a few predictions have larger errors.
- R² is a regression metric and is not the same as classification accuracy.

![Actual vs Predicted](actual_vs_predicted.png)

## 🛠️ Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Jupyter Notebook

## 📁 Project Structure
```
chennai-house-price-prediction/
├── ml regression.ipynb
├── dataset.csv
├── actual_vs_predicted.png
└── README.md
```

## ▶️ How to Run
1. Clone this repository
2. Install the required libraries:
   ```
   pip install pandas numpy scikit-learn matplotlib jupyter
   ```
3. Start Jupyter Notebook:
   ```
   jupyter notebook
   ```
4. Open the notebook and run all cells

## 🚀 Future Improvements
- Compare with Ridge, Lasso, Random Forest and XGBoost
- Add cross-validation
- Improve feature engineering
- Analyse residuals and outliers
- Build a Streamlit app for live price prediction

## 👨‍💻 Author
Faiyaz

[GitHub](https://github.com/Faiyaz0604/) | [LinkedIn](https://www.linkedin.com/in/faiyazk0604)
