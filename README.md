# KRS Reservoir Level and Inflow Prediction

## Project Overview
This project focuses on predicting reservoir levels and inflow using historical reservoir data and Machine Learning techniques.

It investigates how reliably reservoir behavior can be forecast over multiple time horizons, helping support better water resource management and planning.

## Objectives
- Analyze historical reservoir data.
- Predict reservoir levels and inflow.
- Evaluate prediction reliability across different forecasting horizons.
- Compare machine learning models with a persistence baseline.
- Explore the potential application of forecasting in sustainable water management.

## Dataset
The project uses historical reservoir data containing:

- Date
- Reservoir Level
- Inflow
- Outflow

Two datasets are included:
- `KRS_dataset.csv` – Original dataset.
- `KRS_Cleaned_Data.csv` – Cleaned and preprocessed dataset.

## Methodology
1. Data collection and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature preparation
5. Model development
6. Multi-horizon forecasting
7. Model evaluation and reliability analysis

## Forecasting Horizons
The project investigates four prediction horizons:

- 1 day
- 7 days
- 15 days
- 30 days

## Model Evaluation
Models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
