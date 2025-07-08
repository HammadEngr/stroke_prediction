# Stroke Prediction

## Purpose

Machine Learning Approaches for Stroke Prediction

## Problem Statement

Stroke is a leading cause of death and disability worldwide. Modifiable risk factors—such as high
blood pressure, obesity, physical inactivity, poor diet, and smoking—account for 82–90% of all
strokes. Using machine-learning methods to predict stroke risk can enable early intervention and
potentially save lives.

## Exploratory Data Analysis

- Investigation of the distribution of the target variable.
- Generating basic statistics (mean, median, standard deviation) for numerical features.
- Creating initial visualizations (histograms, box plots) to spot outliers or skew.
- Calculating correlation coefficients (e.g., Pearson correlation) between features and the target.
- Identifying any strongly correlated features that might be particularly predictive or potentially
  redundant.

## Data Preparation

- Identifying any missing values.
- Discussing and implementing appropriate imputation strategy (drop, mean, median, etc.).
- Using a scaling approach (StandardScaler, MinMaxScaler, etc.,) to ensure numerical features
  share a similar range.

## Model Training:

- Spliting data into training and testing sets and explain the rationale for the chosen split ratio.
- Choose multiple classification algorithms.
- Training each chosen model on the training set.
- Recording the default hyperparameters used initially.

## Model Evaluation and Visualization:

- Evaluating each model on the test set using accuracy, precision, recall, F1-score, and AUC.
- Presenting results in a clear table or multiple plots (e.g., confusion matrix, ROC curve).
- Discussing which model performed best and why (based on metrics).
- Selecting the top-performing model(s) for further fine-tuning (e.g., using GridSearchCV or
  RandomizedSearchCV).
- Compared pre- vs. post-tuning performance to show improvements.
