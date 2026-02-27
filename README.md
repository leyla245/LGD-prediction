Project Overview
This project focuses on predicting Loss Given Default (LGD) within a credit risk modeling framework.
The objective is to estimate the expected loss percentage when a borrower defaults. The model was developed using a structured regression approach, including data preprocessing, feature selection, and statistical validation.

Dataset
File: lgd.data
Target Variable: LGD
Features: Selected numeric and categorical variables

Project Workflow
Data Cleaning and preprocessing
Removal of irrelevant columns
Exploratory Data Analysis (EDA)
Spearman Correlation Analysis
Multicollinearity check using Variance Inflation Factor (VIF)
Train/Test split
Linear Regression model implementation
Model evaluation

Model
Algorithm: Linear Regression
Library: Scikit-learn

Model Evaluation Metrics
The model performance was evaluated using:
R² Score
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)

Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

How to Run
pip install -r requirements.txt
jupyter notebook LGD_prediction.ipynb

Skills Demonstrated
Credit Risk Analytics
Regression Modeling
Feature Selection
Multicollinearity Handling
Model Evaluation
Data Visualization
