
# 🏠 House Price Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-FF6F00?style=for-the-badge)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview

This project focuses on predicting residential house prices using Machine Learning and statistical regression techniques.

The model analyzes numerical property and neighborhood attributes, including house area, number of bedrooms and bathrooms, property age, distance from the city center, nearby schools, and crime rate.

Multiple regression models are developed and evaluated to identify the best-performing model for property price prediction.

## 🎯 Problem Statement

The objective is to develop a Linear Regression model that accurately predicts house prices based on numerical property and neighborhood attributes.

The project aims to:

- Accurately predict residential house prices.
- Identify the most influential numerical factors associated with property valuation.
- Minimize prediction errors using R², MAE, and RMSE.
- Compare the performance of different regression models.

## 📊 Dataset Description

| Attribute | Details |
|---|---|
| Total Records | 200 |
| Total Columns | 8 |
| Independent Features | 7 |
| Target Variable | House Price |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Training Records | 160 |
| Testing Records | 40 |

### Dataset Features

| Feature | Description |
|---|---|
| area_sqft | Total built-up area in square feet |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| age_years | Age of the property in years |
| distance_city_center_km | Distance from the nearest city center |
| num_schools_nearby | Number of schools within a 3 km radius |
| crime_rate_index | Local crime index |
| price | House price in thousands of USD |

## 🛠️ Tools and Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook
- GitHub

## 🔄 Project Workflow

1. Data Loading
2. Data Cleaning and Validation
3. Descriptive Statistical Analysis
4. Exploratory Data Analysis (EDA)
5. Correlation Analysis
6. Multicollinearity Analysis using VIF
7. Feature and Target Selection
8. Train-Test Split
9. Regression Model Development
10. Model Performance Evaluation
11. Residual Analysis
12. Model Comparison
13. New House Price Prediction
14. Business Insights and Conclusion

## 🤖 Machine Learning Models

The following regression models were implemented:

- Multiple Linear Regression
- Ridge Regression (L2 Regularization)
- Lasso Regression (L1 Regularization)
- Ordinary Least Squares (OLS) Regression

## 📈 Exploratory Data Analysis

The following techniques were used to understand the dataset:

- Descriptive Statistics
- Missing Value Analysis
- Duplicate Value Analysis
- Boxplots
- Pairplots
- House Price Distribution
- Correlation Heatmap
- Actual vs Predicted Price Visualization

## 🔍 Multicollinearity Analysis

Variance Inflation Factor (VIF) was calculated to identify multicollinearity among independent variables.

| Feature | VIF |
|---|---:|
| area_sqft | 1.021 |
| bedrooms | 1.018 |
| bathrooms | 1.022 |
| age_years | 1.003 |
| distance_city_center_km | 1.023 |
| num_schools_nearby | 1.034 |
| crime_rate_index | 1.021 |

All independent variables have VIF values significantly below 5, indicating no substantial multicollinearity.

Therefore, all seven features were retained for model development.

## 🏆 Model Performance Comparison

| Model | Testing R² | RMSE (USD) |
|---|---:|---:|
| Linear Regression | 96.407% | 22,743 |
| Ridge Regression | 96.415% | 22,718 |
| **Lasso Regression** | **96.440%** | **22,639** |
| OLS Regression | 96.407% | 22,743 |

### Best-Performing Model: Lasso Regression

| Evaluation Metric | Result |
|---|---:|
| Testing R² | 96.44% |
| Mean Absolute Error (MAE) | 18,341 USD |
| Root Mean Squared Error (RMSE) | 22,639 USD |

Lasso Regression achieved the highest testing R² and the lowest RMSE among the evaluated models on the current test dataset.

## 💡 Key Findings

- House area has the strongest positive correlation with house price (0.911).
- Larger properties tend to have higher estimated prices.
- Bedrooms and bathrooms are positively associated with property valuation.
- Older properties tend to have lower estimated prices.
- Greater distance from the city center is negatively associated with house prices.
- Nearby schools contribute positively to estimated property value.
- Higher crime rates are associated with lower estimated property prices.
- Ridge and Lasso Regression provided marginal improvements over standard Linear Regression.
- No substantial multicollinearity was detected among independent variables.

## 📉 Feature Impact Analysis

Based on the fitted Linear Regression coefficients, the estimated price changes are:

| Feature Change | Estimated Price Impact (USD) |
|---|---:|
| Additional 100 square feet | +11,963 |
| Additional bedroom | +15,343 |
| Additional bathroom | +12,939 |
| Additional year of property age | -1,519 |
| Additional kilometer from city center | -8,165 |
| Additional nearby school | +4,109 |
| One-unit increase in crime index | -10,842 |

These estimates represent associations while holding all other features constant and do not establish causation.

## 🏡 New House Price Prediction

The trained Linear Regression model was used to predict the price of a new residential property.

| Property Attribute | Value |
|---|---:|
| Area | 2,500 sq. ft. |
| Bedrooms | 2 |
| Bathrooms | 2 |
| Property Age | 10 years |
| Distance from City Center | 3 km |
| Nearby Schools | 2 |
| Crime Rate Index | 2 |

### Predicted House Price: $357,598.96

## 💼 Business Applications

- Data-driven residential property valuation.
- Supporting real estate pricing decisions.
- Identifying important factors associated with property value.
- Helping buyers compare estimated property prices.
- Supporting real estate agents in price negotiations.
- Assisting property developers in understanding valuation factors.

## 📂 Repository Structure

```
House-Price-Prediction-ML/
│
├── House_Price_Prediction.ipynb
├── Houses.csv
├── House_Price_Predictions.csv
├── README.md
├── requirements.txt
└── .gitignore
```

### Project Files

- **House_Price_Prediction.ipynb:** Complete Machine Learning implementation and analysis.
- **Houses.csv:** Original input dataset.
- **House_Price_Predictions.csv:** Actual prices, predicted prices, and residual values.
- **README.md:** Project documentation.
- **requirements.txt:** Required Python libraries.

## 🚀 How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/Kshitij1231/House-Price-Prediction-ML.git
```

### Step 2: Navigate to the project folder

```bash
cd House-Price-Prediction-ML
```

### Step 3: Install required libraries

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the notebook

Open `House_Price_Prediction.ipynb` and execute all cells sequentially.

## 🔮 Future Improvements

- K-Fold Cross-Validation
- Hyperparameter Tuning using GridSearchCV
- Advanced Feature Engineering
- Evaluation using additional regression algorithms
- Validation on larger and more diverse datasets
- Deployment using Streamlit or Flask
- Interactive House Price Prediction Application

## 📝 Conclusion

This project demonstrates the application of Machine Learning and statistical analysis to residential property price prediction.

House area emerged as the strongest individual predictor, while property age, location, neighborhood facilities, and crime rate also contributed to estimated property valuation.

Lasso Regression achieved the best observed testing performance with an R² score of 96.44%, an MAE of 18,341 USD, and an RMSE of 22,639 USD.

The results demonstrate the potential of regression-based models to support data-driven real estate decisions. However, further validation is required before real-world deployment.

## 👨‍💻 Author

**Kshitij Pandey**

Aspiring Data Analyst | Data Science & Machine Learning Enthusiast

[GitHub Profile](https://github.com/Kshitij1231)

---

⭐ If you find this project useful, feel free to star the repository.
