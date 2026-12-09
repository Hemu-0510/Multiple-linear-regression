# Multiple Linear Regression 

## Project Overview
This project implements Multiple Linear Regression using Python and the Sample Superstore dataset. The model predicts product sales based on three independent variables: Quantity, Discount, and Profit.

## Objective
To build a Multiple Linear Regression model and understand how different factors influence sales prediction.

## Dataset
**Dataset Name:** Sample - Superstore.csv

- Total Records: 9,994
- Total Columns: 21
- Dataset contains sales, profit, quantity, discount, customer, product, and order details.
- Missing Values: No missing values found.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Algorithm Used
**Multiple Linear Regression**

Multiple Linear Regression is a supervised machine learning algorithm used to predict a dependent variable using two or more independent variables.

### Variables Used

**Independent Variables (X):**
- Quantity
- Discount
- Profit

**Dependent Variable (Y):**
- Sales

## Project Workflow

1. Import the required libraries.
2. Load the Sample Superstore dataset using Pandas.
3. Explore the dataset using `info()`, `shape`, and `describe()`.
4. Check for missing values.
5. Select independent and dependent variables.
6. Split the dataset into training and testing sets.
7. Train the Multiple Linear Regression model.
8. Predict sales using the trained model.
9. Compare actual sales with predicted sales.
10. Evaluate the model using MAE and R² Score.
11. Visualize the results using Matplotlib.

## Train-Test Split
- Training Data: 70% (6,995 records)
- Testing Data: 30% (2,999 records)
- Random State: 42


### Results

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error | 237.33 |
| R² Score | 0.0968 |

## Conclusion
This project demonstrates how Multiple Linear Regression can be implemented using Python and Scikit-learn. The model predicts sales based on Quantity, Discount, and Profit. The evaluation results show that the model has limited predictive performance, indicating that additional features or a different approach may improve sales prediction.

## Author
Hemalatha M.
