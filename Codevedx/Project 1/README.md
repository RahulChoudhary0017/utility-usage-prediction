Utility Usage Prediction

Project Overview
----------------
This project builds simple predictive models to estimate household utility usage from
two features: `Temperature` and `Residents`. It includes a notebook for exploration and a
script for training and exporting models.

Features
--------
- Quick exploratory data analysis (head, summary, correlations, simple plots)
- Baseline Linear Regression and Random Forest models
- Model evaluation and comparison (MAE, MSE, RMSE, R2)
- Save best-performing model as a `.joblib` file

Technologies Used
-----------------
- Python 3.8+
- pandas, numpy
- scikit-learn
- matplotlib
- joblib

Dataset
-------
The dataset file `utility_usage_prediction_dataset.csv` contains columns:
- `Month` (dropped for modeling)
- `Temperature` (numeric)
- `Residents` (numeric)
- `Usage` (target variable)

Installation
------------
Create and activate a virtual environment (recommended), then install dependencies:

```bash
python -m venv .venv
# Activate (PowerShell)
.\.venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
```

Usage
-----
Run the analysis script which performs EDA, trains models, compares metrics, and
saves the best model.

```bash
python utility_usage_analysis.py
```

Sample Output
-------------
The script prints EDA output and evaluation metrics, and writes these files:

- `metrics_comparison.csv` — CSV containing MAE, MSE, RMSE, and R2 for each model.
- `model_random_forest.joblib` or `model_linear_regression.joblib` — saved best model.

Example console snippet (sample):

```
Raw data shape: (100, 4)
Head:
	Temperature  Residents  Usage
0           38         3    271
1           41         5    326
... 
Linear Regression metrics:
{'MAE': 18.3, 'MSE': 450.2, 'RMSE': 21.22, 'R2': 0.64}
Random Forest metrics:
{'MAE': 14.8, 'MSE': 320.5, 'RMSE': 17.90, 'R2': 0.78}
Saved best model to: model_random_forest.joblib
```

Notes
-----
- The notebook `utility usage.ipynb` already contains initial data loading and `df.drop(['Month'], axis=1, inplace=True)`.
- All functions in the `utility_usage_analysis.py` workflow are working; run the script to produce model and metrics.

Want me to also add evaluation cells and plots back into the notebook? Reply `yes` to proceed.
