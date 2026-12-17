# Intermediate Level: Climate Change Analysis

## Project Overview

This project focuses on analysing global temperature changes over time using Python and data analysis techniques. The main aim is to understand historical temperature trends and use machine learning models to predict future temperature patterns.

The project uses historical global temperature data and explores how average global temperatures have changed over the years.

## Objectives

- Analyse historical global temperature data.
- Identify long-term temperature trends.
- Perform data cleaning and preprocessing.
- Create visualisations to understand temperature changes.
- Build and compare machine learning regression models.
- Evaluate model performance using different metrics.

## Dataset

**Dataset Name:** GlobalTemperatures.csv

The dataset contains historical global temperature records from 1850 to 2015.

The dataset was loaded using Pandas from an online GitHub source.

## Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Import the required Python libraries.
2. Load the global temperature dataset.
3. Explore the dataset using information and statistical methods.
4. Check for missing values and duplicate records.
5. Convert the date column into datetime format.
6. Extract the year from the date column.
7. Calculate yearly average global temperature.
8. Visualise historical temperature trends.
9. Split the data into training and testing sets chronologically.
10. Train and evaluate machine learning models.
11. Compare model performance.

## Data Visualisation

The project includes visualisations to understand historical global temperature changes and compare actual and predicted temperature values.

## Machine Learning Models

Two machine learning regression models were implemented and compared:

1. **Linear Regression:** Used to analyse the relationship between year and average global temperature.
2. **Random Forest Regression:** Used to predict temperature values using multiple decision trees.

## Model Evaluation Metrics

The models were evaluated using the following metrics:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **MSE (Mean Squared Error):** Measures the average squared prediction error.
- **RMSE (Root Mean Squared Error):** Represents the square root of the mean squared error.
- **R² Score:** Measures how well the model explains variation in the target values.

## Results

Both models were evaluated using the test dataset.

The Random Forest Regression model achieved lower MAE and RMSE values compared to Linear Regression.

However, both models produced negative R² scores, indicating that their predictions did not explain the test-set temperature variation well.

## Conclusion

This project helped me understand historical global temperature changes through data analysis and visualisation. I also learned how to apply Linear Regression and Random Forest Regression, evaluate their performance, and compare their results.

## Files Included

- `Climate_Change_Analysis.ipynb` – Main Python notebook.
- `GlobalTemperatures.csv` – Dataset used for analysis.
- `Climate_Model_Comparison.csv` – Model evaluation comparison results.
- `Climate_Prediction_Results.csv` – Actual and predicted temperature results.

## Learning Outcomes

- Understanding climate change data.
- Data cleaning and preprocessing.
- Data visualisation using Python.
- Applying regression algorithms.
- Evaluating and comparing machine learning models.
- Working with Google Colab and GitHub.
