# Simple Linear Regression — Regression by Hand

## Project Overview

This project implements Simple Linear Regression using a real-world diabetes dataset from Scikit-learn.

The objective is to study the relationship between BMI and diabetes disease progression using one independent variable.

## Dataset

- **Source:** Scikit-learn Diabetes Dataset
- **Input Feature:** BMI
- **Target:** Disease Progression Score
- **Dataset Size:** 442 observations

Note: The dataset features and target are standardised.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Implementation

1. Loaded and explored the dataset.
2. Selected BMI as the independent variable.
3. Split the dataset into training and testing sets.
4. Calculated regression coefficients manually using Ordinary Least Squares.
5. Fitted a Linear Regression model using Scikit-learn.
6. Compared manual and library-generated coefficients.
7. Generated predictions and evaluated model performance.
8. Calculated and visualised residuals.
9. Interpreted regression coefficients and analysed residuals.

## Model Evaluation

The model is evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Key Learning Outcomes

- Understanding Simple Linear Regression.
- Calculating slope and intercept mathematically.
- Interpreting regression coefficients.
- Understanding prediction errors and residual plots.
- Evaluating a regression model.

## How to Run

### Option 1: Google Colab (Recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. Download or clone this repository.
3. Upload `Simple_Linear_Regression.ipynb` to Google Colab.
4. Select **Runtime → Run all**.
5. All required libraries can be imported directly in Google Colab.

### Option 2: Run Locally

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd regression-by-hand
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook using Jupyter:

```bash
jupyter notebook
```

## Conclusion

This project demonstrates how Simple Linear Regression can identify and quantify the relationship between a numerical input feature and a continuous target variable. It also demonstrates the mathematical calculation of regression coefficients and the importance of residual analysis.
