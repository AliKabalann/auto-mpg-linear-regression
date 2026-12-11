# Predicting Car Fuel Efficiency with Linear Regression (from scratch)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AliKabalann/auto-mpg-linear-regression/blob/main/auto_mpg_linear_regression.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-22c55e?style=flat-square)

I implemented linear regression and gradient descent **from scratch in NumPy** to predict a car's fuel efficiency (miles per gallon) from its horsepower, then verified the result against scikit-learn. My implementation found exactly the same model.

This project is based on Week 1 of Andrew Ng's [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction).

## Results

| Model | w (slope) | b (intercept) | RMSE |
| --- | --- | --- | --- |
| My gradient descent (from scratch) | −15.7845 | 39.9359 | 4.89 mpg |
| scikit-learn `LinearRegression` | −15.7845 | 39.9359 | 4.89 mpg |

**Learned model:** `mpg = −15.78 × (horsepower / 100) + 39.94`

- Every extra 100 horsepower lowers fuel efficiency by about **15.8 mpg**.
- Predictions are off by about **4.9 mpg** on average.
- Example: a 150 hp car is predicted to get **16.3 mpg**.

The cost curve, the fitted line and the learning-rate comparison are plotted in the [notebook](auto_mpg_linear_regression.ipynb).

## Learning-rate experiment

I ran gradient descent for 100 steps with four learning rates:

| Learning rate (α) | Cost after 100 steps | What happened |
| --- | --- | --- |
| 0.01 | 63.2 | Too small: learned very slowly |
| 0.1 | 26.1 | Steady progress |
| 0.5 | 12.0 | Fastest, close to the minimum |
| 1.0 | ~10¹⁶ | Too big: overshot every step and diverged |

The learning rate has to be big enough to make progress, but small enough not to overshoot the minimum.

## What I did

1. Explored the Auto MPG dataset (392 cars after removing 6 rows with missing horsepower).
2. Implemented the squared-error cost function and its gradient by hand.
3. Trained the model with gradient descent and plotted the cost going down.
4. Compared four learning rates.
5. Verified my parameters and error against scikit-learn.

## Next steps

- Add more features (`weight`, `displacement`, `model_year`) with feature scaling (multiple linear regression).
- Try a curved (polynomial) model, since the data bends slightly.

## How to run

Click **Open in Colab** above and choose **Runtime > Run all**. The dataset loads automatically. To run locally: `pip install -r requirements.txt`, then open the notebook in Jupyter.

Data: [Auto MPG](https://archive.ics.uci.edu/dataset/9/auto+mpg), UCI Machine Learning Repository.
