# Predicting Car Fuel Efficiency with Linear Regression (from scratch)

> 🚧 **Work in progress:** results and charts coming soon.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AliKabalann/auto-mpg-linear-regression/blob/main/auto_mpg_linear_regression.ipynb)

I built linear regression and gradient descent from scratch in NumPy to predict a car's fuel efficiency (miles per gallon) from its horsepower, then checked my results against scikit-learn.

This is my first machine learning project, based on Week 1 of Andrew Ng's [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction).

## What I did

1. Explored the Auto MPG dataset (392 cars after removing rows with missing horsepower).
2. Wrote the cost function and gradient by hand.
3. Trained the model with gradient descent and plotted the cost going down.
4. Tested four learning rates to see what happens when steps are too small or too big.
5. Compared my model with scikit-learn's `LinearRegression`.

## Results

| Model | w (slope) | b (intercept) | RMSE (mpg) |
| --- | --- | --- | --- |
| My gradient descent | _fill in_ | _fill in_ | _fill in_ |
| scikit-learn | _fill in_ | _fill in_ | _fill in_ |

_Add your two plots here: the cost curve and the fitted line. In GitHub, drag the image into this file while editing._

## What I learned

_Write 3 to 5 sentences in your own words: what the learning rate experiment showed, what surprised you, and what was hardest._

## Next steps

- Add more features (`weight`, `displacement`, `model_year`) with feature scaling (multiple linear regression).
- Try a curved model, since the data bends slightly.

## How to run

Open `auto_mpg_linear_regression.ipynb` in [Google Colab](https://colab.research.google.com) or Kaggle and run all cells. The dataset loads automatically.

Data: [Auto MPG](https://archive.ics.uci.edu/dataset/9/auto+mpg), UCI Machine Learning Repository.
