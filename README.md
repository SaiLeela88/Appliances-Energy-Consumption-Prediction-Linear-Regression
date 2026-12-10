# Appliances Energy Consumption Prediction Using Linear Regression

## 1. Project Overview

This project focuses on predicting household appliance energy consumption using Linear Regression, a supervised Machine Learning algorithm.

The model uses environmental and weather-related features to estimate appliance energy consumption.

## 2. Problem Statement

Understanding and predicting household energy consumption can help identify energy usage patterns and support better energy management.

This project aims to predict appliance energy consumption based on historical environmental and sensor data.

## 3. Project Objectives

- Load and explore the energy consumption dataset.
- Perform data cleaning and preprocessing.
- Handle missing values and duplicate records.
- Perform date and time feature extraction.
- Separate independent and dependent variables.
- Train a Linear Regression model.
- Evaluate model performance.
- Visualize actual versus predicted energy consumption.

## 4. Dataset Description

Dataset: `energydata_complete.csv`

The dataset contains household appliance energy consumption measurements along with environmental and weather-related variables.

Target variable:
- Appliances – Energy consumption in Wh.

## 5. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 6. Data Preprocessing

The following preprocessing steps were performed:

- Missing value checking and handling.
- Duplicate record detection and removal.
- Date conversion using Pandas.
- Extraction of hour, day, and month features.
- Removal of the original date column.

## 7. Machine Learning Algorithm

**Linear Regression**

Linear Regression is a supervised learning algorithm used to predict continuous numerical values.

The model learns relationships between environmental features and household appliance energy consumption.

## 8. Model Evaluation

The model performance is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

Actual and predicted values are also compared using visualizations.

## 9. Project Structure

- `Appliances Energy Consumption Linear Regression.ipynb` – Project implementation.
- `energydata_complete.csv` – Dataset.
- `requirements.txt` – Required Python libraries.
- `README.md` – Project documentation.

## 10. How to Run the Project

1. Clone this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.
5. Observe model predictions and evaluation metrics.

## 11. Conclusion

This project demonstrates how Linear Regression can be applied to predict household appliance energy consumption using environmental and weather-related data.

It provides practical experience in data exploration, preprocessing, feature engineering, model training, evaluation, and visualization.

---

**Developed as a Machine Learning project.**
