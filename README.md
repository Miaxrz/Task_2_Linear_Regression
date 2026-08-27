# Housing Price Prediction with Linear Regression

This project uses the California housing dataset to predict `median_house_value` with a scikit-learn Linear Regression model.

## Project Structure

- `data/housing.csv` - Housing dataset.
- `notebooks/linear_regression.ipynb` - Data exploration, preprocessing, feature selection, model training, and evaluation.
- `models/` - Directory for saved models.
- `report/` - Project report materials.
- `screenshots/` - Notebook or results screenshots.
- `src/` - Source code directory.

## Workflow

1. Load the housing data with pandas.
2. Inspect the shape, columns, descriptive statistics, duplicate rows, and missing values.
3. Remove rows containing missing values.
4. Create engineered features:
	- `rooms_per_household`
	- `bedrooms_per_room`
	- `population_per_household`
5. Convert `ocean_proximity` into one-hot encoded numeric columns.
6. Select the predictors and separate them from the target.
7. Split the data into training and test sets using an 80/20 split with `random_state=42`.
8. Train and evaluate a Linear Regression model.

## Selected Features

The model uses the following 15 features:

- `longitude`
- `latitude`
- `housing_median_age`
- `total_rooms`
- `total_bedrooms`
- `population`
- `households`
- `median_income`
- `rooms_per_household`
- `bedrooms_per_room`
- `population_per_household`
- One-hot encoded `ocean_proximity` columns

The target variable is `median_house_value`.

## Model Performance

Using the current selected features and test split:

| Metric | Result |
| --- | ---: |
| RMSE | 69,043 |
| R2 score | 0.6514 |

The R2 score indicates that the model explains approximately 65.1% of the variation in test-set house values.

## How to Run

Open `notebooks/linear_regression.ipynb` in VS Code or Jupyter and run the cells from top to bottom. The CSV path is relative to the notebook location:

```python
df = pd.read_csv('../data/housing.csv')
```

Required Python packages include pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.
