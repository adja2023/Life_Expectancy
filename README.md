# Life_Expectancy# Life Expectancy Prediction

## Project Overview

This project uses **Linear Regression** to predict life expectancy based on health, economic, demographic, and social indicators across different countries.

The goal is to understand how these factors relate to life expectancy and build a machine learning model capable of predicting life expectancy for unseen countries.

## Dataset

The dataset is sourced from Kaggle:

**[Life Expectancy (WHO) – Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)**

- **Original data sources:** World Health Organization (WHO) and United Nations (UN).
- **Period:** 2000–2015.
- **Countries:** 193.
- **Records:** 2,938.
- **Target variable:** `life_expectancy`.

It includes indicators related to mortality, immunization, healthcare expenditure, GDP, population, education, and health.

## Machine Learning Approach

The project follows a machine learning pipeline covering:

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Missing value analysis and imputation
- Outlier detection
- Feature transformation and standardization
- Country-based train/test splitting
- Linear Regression model training
- Model evaluation

## Files

- `LifeExpectancyData.csv` – Dataset.
- `mlr_life_expectancy.ipynb` – Jupyter Notebook containing the analysis and model implementation.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
