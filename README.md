# House price prediction (Kaggle)

A regression model for Kaggle's [House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) competition, which asks for the sale price of homes in Ames, Iowa from 79 property features.

## Approach

[`kaggle_problem_try`](kaggle_problem_try) is a Python script that:

1. **Explores missing data** with a seaborn heatmap of null values.
2. **Cleans** the data: drops mostly empty columns (`Alley`, `PoolQC`, `Fence`, `MiscFeature`), fills numeric gaps with the mean and categorical gaps with the mode.
3. **Encodes** categorical features as dummy variables, applied consistently to the train and test sets.
4. **Trains** an `XGBRegressor` and predicts sale prices for the test set.
5. **Writes** a Kaggle submission file.

## Run it

1. Download `train.csv` and `test.csv` from the competition page.
2. Update the file paths at the top of the script to point to them.
3. Run:

```sh
pip install numpy pandas matplotlib seaborn xgboost
python kaggle_problem_try
```

**Tech:** Python, pandas, seaborn, XGBoost
