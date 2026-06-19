# House Price Prediction — Week 1 Internship Project

**Program:** Xylofy AI Internship
**Project Title:** House Price Prediction
**Week:** 1

## Problem Statement

Real estate buyers and sellers often rely on guesswork or outdated comparisons to estimate a property's fair value. This project builds a regression model that predicts house prices based on property features — size, number of rooms, location-related amenities, and other characteristics — and identifies which features most strongly influence price.

## Dataset

[Housing Prices Dataset (Kaggle)](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)

- 545 records, 13 columns
- Target variable: `price`
- Features: `area`, `bedrooms`, `bathrooms`, `stories`, `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `parking`, `prefarea`, `furnishingstatus`

## Tasks Completed

### Task 1 — Data Loading & Exploration
- Loaded the dataset with Pandas
- Displayed first 10 rows, dataset shape
- Identified target vs. feature columns
- Checked for missing values

### Task 2 — Data Cleaning
- Handled missing values (median for numeric, mode for categorical)
- Removed duplicate rows
- Converted yes/no categorical columns to binary (0/1)
- One-hot encoded `furnishingstatus`
- Reviewed correlation between features and price

### Task 3 — Model Building
- Split data into 80% training / 20% test sets
- Trained a Linear Regression model
- Evaluated using MAE, RMSE, and R² Score
- Identified top features influencing price via model coefficients

## Results

| Metric | Value |
|---|---|
| MAE  | ~970,043 |
| RMSE | ~1,324,507 |
| R²   | ~0.65 |

Top price drivers (by coefficient magnitude): `area`, `bathrooms`, `airconditioning`, `prefarea`.

## How to Run

1. Open `House_Price_Prediction.ipynb` in Google Colab or Jupyter
2. Run all cells top to bottom
3. Dataset is loaded directly from a public URL — no manual download needed

## Files

- `House_Price_Prediction.ipynb` — full notebook (EDA, cleaning, modeling, evaluation)
- `Housing.csv` — dataset used

## Author

[Your Name]
