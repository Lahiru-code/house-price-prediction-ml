# House Price Prediction using Machine Learning

## Overview
This project predicts California house prices using machine learning techniques.  
It includes data preprocessing, correlation analysis, feature selection, model comparison, and feature importance analysis.

## Dataset
- California Housing Dataset from Scikit-learn

## Objectives
- Explore and understand housing data
- Perform preprocessing and missing value analysis
- Analyze feature correlations
- Build a baseline Linear Regression model
- Improve the model using feature selection
- Use Random Forest to analyze feature importance

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Workflow
1. Load the dataset
2. Check missing values
3. Perform exploratory data analysis
4. Analyze feature correlations
5. Remove redundant features
6. Standardize features
7. Train Linear Regression model
8. Compare baseline and optimized models
9. Train Random Forest model
10. Visualize feature importance

## Results
- Baseline Linear Regression R² Score: **0.575**
- Optimized Linear Regression R² Score: **0.582**
- Optimized model achieved lower MSE than baseline
- `MedInc` was the most important feature
- Random Forest confirmed the importance of income and location-based features

## Key Insights
- Median income strongly affects house prices
- Removing highly correlated features improved model performance
- Income and location were the strongest predictors

## Future Improvements
- Hyperparameter tuning
- Cross-validation
- Deploy as a Streamlit web app

## Author
Lahiru
