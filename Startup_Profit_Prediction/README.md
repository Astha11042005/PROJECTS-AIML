# Startup Profit Prediction

## Overview
This project uses Multiple Linear Regression to predict startup profits based on research and development, administration, and marketing expenditures, along with the startup's state.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset
The dataset contains 50 startup records with the following features:
- R&D Spend
- Administration
- Marketing Spend
- State
- Profit (Target Variable)

## Project Workflow

### 1. Data Exploration and Preprocessing
- Inspected dataset structure, data types, and missing values.
- Performed Exploratory Data Analysis (EDA).
- Encoded categorical features using One-Hot Encoding.
- Applied feature scaling using StandardScaler.

### 2. Exploratory Data Analysis
- Histograms to understand feature distributions.
- Correlation heatmap to examine relationships among numerical variables.
- Scatter plots to explore relationships between expenditures and profit.
- Box plots to inspect data spread and potential outliers.

### 3. Model Development
- Split the dataset into training and testing sets (80:20).
- Trained a Multiple Linear Regression model using Scikit-learn.
- Generated profit predictions on the test dataset.

### 4. Model Evaluation

| Metric | Result |
|---|---:|
| R² Score | 0.8987 |
| MAE | 6,961.48 |
| MSE | 82,010,363.05 |

The model achieved an R² score of approximately 0.8987 on the test split, indicating that it explained about 89.87% of the variation in startup profits in that test set.

## Project Structure
```text
Startup_Profit_Prediction/
├── README.md
└── Startup_Profit_Prediction.ipynb
```

## Conclusion
This project demonstrates the application of exploratory data analysis, data preprocessing, and Multiple Linear Regression for predicting startup profitability.
