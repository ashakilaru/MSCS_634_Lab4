# Lab 4: Regression Analysis with Regularization Techniques

## Purpose
This repository contains a Jupyter notebook that applies several regression techniques to the Diabetes dataset from scikit-learn. The analysis compares simple linear regression, multiple regression, polynomial regression, Ridge regression, and Lasso regression.

## Key Insights
- Multiple regression generally performs better than simple linear regression because it uses more than one predictor.
- Polynomial regression can capture nonlinear patterns, but higher degrees may lead to overfitting.
- Ridge and Lasso regression help reduce model complexity and improve generalization by regularizing the coefficients.
- The Diabetes dataset is a strong example of regression because the target variable is continuous and the predictors are meaningful.

## Challenges and Decisions
- I used the BMI feature for the simple and polynomial regression examples to make the visualizations easier to interpret.
- For Ridge and Lasso, I tested several alpha values and selected the best-performing setting based on the test-set R-squared score.
- The notebook includes evaluation metrics such as MAE, MSE, RMSE, and R-squared to compare the models clearly.
