# Simple Linear Regression: BMI and Diabetes Progression

## What I did

I used the diabetes dataset included with scikit-learn to fit a simple linear regression. The model uses the dataset's scaled BMI feature to predict its disease progression target.

I split the data into training and test sets, fitted the model on the training data, and checked predictions on the held-out test data. I plotted the test-set residuals and discussed what their pattern says about the model. I also explained the intercept and BMI coefficient in the notebook.

## Decisions

I used one input feature, BMI, to keep the model and coefficient interpretation simple. The dataset scales its feature values, so the BMI coefficient is interpreted per one-unit increase in **scaled BMI**, not per ordinary BMI point.

This is an educational example. It describes an association in this dataset and does not show that BMI causes changes in the target.

## How to run

Open `simple-regression-diabetes-bmi.ipynb` in Google Colab and choose **Runtime → Run all**. The dataset is provided by scikit-learn, so no separate data download is needed. Colab provides the required Python packages.
